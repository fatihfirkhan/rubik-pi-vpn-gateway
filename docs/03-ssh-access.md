# 03 - SSH Access

## Goal
Connect to the board remotely over SSH from the Windows PC and replace the initial password, so that the board can be managed without a monitor or keyboard.

## Requirements
- Board flashed and booted and connected to the router by LAN cable
- The board's IP address on the local network
- PowerShell on the Windows PC (includes the OpenSSH client)

## Steps

### 1. Connect
```powershell
ssh ubuntu@<pi-ip>
```

### 2. Replace the initial password
The first two login attempts were rejected. The third was accepted and immediately forced a password change (administrator-enforced). After `passwd: password updated successfully`, the connection closed.

![First login and forced password change](../images/03-ssh-access-and-hardening/ssh_to_rubikpi_change_pass.png)

### 3. Log in again with the new password
The login banner reports Ubuntu 24.04 LTS on a `6.8.0-...-qcom` kernel (aarch64), which matches the image flashed in [02](02-flashing-the-os.md).

## Package updates
`sudo apt update` completed normally. `sudo apt upgrade` aborted before changing anything:

```
The following packages have unmet dependencies:
 qcom-adreno1 : Conflicts: ocl-icd-libopencl1
E: Unable to correct problems, you have held broken packages.
```

`qcom-adreno1` is Qualcomm's GPU driver package and `ocl-icd-libopencl1` is the generic OpenCL library. The two cannot be installed together. A VPN host does not use the GPU stack, so setup continued and the conflict was left unresolved, with about 260 packages still pending.

## Problems encountered
See [troubleshooting](docs/99-troubleshooting.md):
- SSH host key warning after the board's IP address changed

## Result
Remote administration over SSH works from the Windows PC with a personal password in place.
