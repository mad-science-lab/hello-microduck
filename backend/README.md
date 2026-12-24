# Local Hardware Debug Backend

> Unofficial English translation of the original. [中文原文](./README.zh-CN.md)

The local console opens by default in hardware mode, showing the seven-step calibration wizard, with SSH, readouts, and calibration actions. The "Try demo" button in the top right switches to simulated data in the same interface. Python 3.9+; supports macOS, Windows, and Linux. Runtime dependencies are listed in `requirements.txt`. The first installation requires internet access to download Python dependencies.

## Start after download

- macOS / Linux: run `bash start.command` in the project root. On macOS you can also double-click `start.command`.
- Windows: after installing Python and enabling the Python Launcher, double-click `start.cmd` in the root folder.
- Open the `http://127.0.0.1:8098/` address shown by the launcher in your browser, and log in directly with your own robot address.
- SSH supports the current user's key (leave the password blank), an SSH Agent, or a password. The password is kept only in the local backend's memory. It is used for reconnecting after a drop, re-sending relax commands, and sudo when switching modes. It is cleared when you disconnect or quit, and is never written to the browser or to a file.
- On first connection, you must verify and confirm the SSH host public key fingerprint. To check it on the robot's terminal, run `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` to check the Ed25519 public key. If a different type of host public key is negotiated, check the matching `.pub` file. If the host key changes, the console shows both the old and new fingerprints and stops. Only update it after verifying, and only if you have just re-flashed the system card or replaced the mainboard.

Manual start:

```bash
python3 -m venv backend/.venv
backend/.venv/bin/python -m pip install -r backend/requirements.txt
backend/.venv/bin/python backend/server.py --no-browser
```

For a manual run on Windows, replace the interpreter path with `backend\.venv\Scripts\python.exe`.

If the connection fails, first confirm the robot's mainboard is powered on and has finished booting, then check the robot's current IP address shown on your router. If Windows shows `WinError 10013`, run `Test-NetConnection <robot IP> -Port 22` in PowerShell. If SSH works from the command line but the console still fails, check your firewall or security software's outbound rules for `backend\.venv\Scripts\python.exe`.

## Robot-side requirements

The robot needs Python 3, SSH, and a Feetech-edition robotd that supports the JSON-RPC methods below. The default Unix socket is `/run/robotd.sock`:

- `robot.busStatus`: reads real bus feedback.
- `robot.busCommand`, with `action=calibration-status`: reads the saved calibration.
- `robot.busCommand` with `capture`, `verify-imu`, and `move`, and the separate `robot.relax`: these respectively capture calibration, record the IMU mounting confirmation, move a single servo back to center, and relax (torque off). After relaxing, the console repeatedly reads `robot.busStatus` and only shows "confirmed" once it sees torque is off.

The interface was written to match the community Feetech-edition robotd commissioning protocol. This backend does not include robot firmware, and it does not automatically install or upgrade any service. Firmware that does not support these methods will show the raw error, and will not fall back to a simulated success. To switch between `commissioning` (calibration mode) and `motion` (motion mode), you can call the robot's fixed `/opt/robot/feetech-ft5-r5/service.sh disable|enable` through `/api/switch-mode`. The script first requests relax, then restarts `robotd.service`. Switching to calibration mode is refused while a motion policy is running. The sudo password is passed in memory only for the current connection, and is never written to disk, the command line, or logs.

The SSH login user must have permission to access that Unix socket. If you see "Permission denied", configure the correct user and permissions as described in the robot firmware documentation. This tool does not modify sudoers, does not pass passwords on the command line, and does not ask you to turn off SSH host verification.

## Real features and limits

1. On connection, the app first reads the robotd bus status and only shows "connected" on success. Motion mode reads the firmware's native servo snapshot; calibration mode reads calibration samples. The model on the left receives feedback at about 10 Hz through a separate read-only SSH channel. When feedback is stale, or when robotd keeps returning the same snapshot for more than 500 ms, the app keeps the last pose and prompts you to wait for fresh feedback. The calibration configuration is read back separately. To view the IMU gravity direction, use calibration mode.
2. Single-joint calibration: support the body, enter `commissioning` and relax, then swing the joint to a known angle. A joint that has never been calibrated must first use "Test direction": push the arrow on the model by more than 10°, and the encoder increase or decrease determines +1 or −1. The placeholder direction given by the firmware is never accepted. A calibrated joint keeps its saved direction and limits. You can also adjust the direction, known angle, and limits under "Advanced parameters". Before writing, the app checks the single-turn boundaries (0–4095) and runs a `HOME` inclusion pre-check.
3. Batch calibration: the whole group is checked first, and writing starts only if all checks pass. If an error occurs midway, or if you press relax, the process stops before the next servo. It then lists the IDs that were written, those with unknown results, and those not written.
4. Backup and restore: before every write, the robot's existing calibration is automatically saved on this computer. The 50 most recent backups are kept for each robot. To restore, the firmware's `capture` writes back the zero position, direction, and limits, then checks each servo one by one. It does not change the IMU mounting confirmation.
5. Single-servo centering: only operates on configured IDs. You must confirm that the horn has been removed and that the servo is detached from the frame, then it moves to 2048 over 2 seconds. A calibrated joint also requires you to type its number and confirm again. This action really moves the servo. Handle assembly offsets as described for that joint. 2048 is not the calibrated zero position for every joint.
6. IMU: shows real raw feedback, and allows saving a mounting confirmation that a person has verified. It does not automatically estimate the mounting quaternion.
7. "Stop and relax" is fixed in the bottom-left corner of the page (at the bottom on phones). One click sends it right away, and it is also in the dialog. Shortcut: `Alt+X`. It does not wait for other actions or a stuck feedback loop. If the connection drops, it opens a new connection to re-send, for up to about 25 seconds. A `robot.relax` response of `accepted` only means the request was received. It shows "confirmed" only after torque-off is read back; otherwise the console tells you to keep holding the body. Apart from relax, timeouts and connection drops never automatically re-send commands.
8. The backend currently does not provide policy enabling, walking, camera video, ToF services, or gamepad pairing. In hardware mode these steps are clearly marked as unavailable and can be skipped. Fine-tune angle testing and automatic station trials are also not yet connected.
9. This program does not take over the Lingying USB serial port. Before assembly, set the ID of each single servo using the official FD software in `tools/feetech/` and a Lingying TTL Adapter(A). See the README in that directory for details.

Closing the web page does not close the local backend. Press `Ctrl+C` in the terminal to quit. Quitting or an SSH disconnect does not guarantee that the robot relaxes. Before quitting, explicitly relax the robot and verify the result.

## Local interface protection

It only listens on `127.0.0.1`. It checks the Host and Origin headers and a random session token. The API accepts only fixed operations and provides no arbitrary shell command entry point. The local wizard only loads the bundled scripts and Three.js 0.170.0 (MIT). Entering "Try demo" disconnects any hardware connection first. The SSH host public key records and calibration backups are stored in the current user's config directory: on macOS it is `~/Library/Application Support/hello-microduck`, on Windows `%APPDATA%\hello-microduck`, and on Linux `~/.config/hello-microduck`. You can change the location with the `HELLO_MICRODUCK_STATE` environment variable.

## Testing

```bash
python3 -m unittest discover -s backend/tests -v
node --test tests/*.cjs
node tests/browser-smoke.mjs   # requires Chrome and Node 22+
```

If you want to view the interface without a robot, run `python3 tests/fake_console.py`. It starts the same page with a simulated robot in memory.

The automated tests cover HTTP origin/session protection, the real IPC forwarding format, firmware errors, relax confirmation and reconnect re-sending, batch calibration interruption, backup and restore, host fingerprint checks, and page checks at desktop and phone widths. After a push, the `Console tests` workflow runs them automatically. They do not replace acceptance testing on your real robot. During this development, no motion or calibration write commands were sent to a real robot.
