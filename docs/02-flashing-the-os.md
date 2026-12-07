# 02 - Flashing the OS

## Goal
Install Ubuntu Server 24.04 on the RUBIK Pi 3 so that the board can be managed over SSH.

## OS choice
The board uses a Qualcomm chip with a vendor-specific kernel, so generic ARM images (such as Ubuntu MATE builds made for other boards) cannot be assumed to boot. The official Ubuntu Server image offered by Qualcomm Launcher for this board was selected because:

- It is built and published specifically for the RUBIK Pi 3.
- Ubuntu 24.04 is an LTS release with long-term security updates, which matters for a server that will eventually be reachable from the internet.
- A server image has no desktop environment, which suits a headless VPN host.

Selected image: **Ubuntu Server 24.04, build x03**

## Tool
**Qualcomm Launcher** on the Windows PC. The board is flashed directly (onboard UFS storage), so SD-card tools such as Etcher do not apply.

## Steps

1. Open Qualcomm Launcher and set the development kit to **RUBIK Pi 3 Development Board**.
2. Under **Ubuntu**, choose the **Server** variant and version **24.04 (x03)**.
4. Put the board into **EDL mode** and connect it to the PC with the USB Type-C cable. Launcher's **Steps to Enter EDL Mode** link describes the procedure.
   <!-- TODO: add the exact button and port steps used on the board, ideally with a photo -->
5. Keep the board powered from its dedicated power adapter.
6. Wait until Launcher detects the device, then click **Flash**.
7. Leave the PC undisturbed while flashing runs.
8. Wait for the status **OS image Flash completed successfully**.

![Qualcomm Launcher flashing](../images/02-flashing-the-os/Qualcomm-Launcher-OS-flashing.png)

## Launcher's "Configure Login" step
After flashing, Launcher offers a login setup that requires a UART serial connection. A data-capable micro USB cable was not available, so the step stayed on "Disconnected" and was skipped. It is not required: the password was changed on the first SSH login instead (see [03](03-ssh-access-and-hardening.md)).

## Verification
- Launcher reported the flash as successful.
- Downloaded files passed Launcher's SHA-256 checksum verification (visible in the log).
- After the first SSH login, the login banner showed Ubuntu 24.04 LTS on a `6.8.0-...-qcom` kernel (aarch64), confirming the correct image booted.

## Problems encountered
See [troubleshooting](99-troubleshooting.md):
- **"OS image Unzip failed"** during flashing. The Launcher log showed it calling `7z.exe` from a folder on the D: drive, with the error "The system cannot find the path specified". The folder had been renamed after the download location was changed. Restoring the original folder name and retrying completed the flash.

## Notes
- Power the board only from its own adapter. Powering it from a computer can damage both.
- Keep the board in normal boot mode, not EDL, during Launcher's login setup.

## Result
The board boots Ubuntu Server 24.04 and is ready for network setup and SSH access.
