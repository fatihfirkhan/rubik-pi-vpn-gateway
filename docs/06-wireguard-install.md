# 06 - WireGuard Installation

## Goal
Install a WireGuard server on the board, create a client profile for the Windows PC, and confirm that traffic flows through the tunnel on the home network.

## Requirements
- SSH access to the board ([03](03-ssh-access.md))
- The board's LAN IP address (fixed address recommended)
- WireGuard app installed on the Windows PC

## 1. Kernel check
WireGuard needs kernel support. The board's vendor kernel was checked before installing:

```bash
modinfo wireguard
```

Relevant lines of the output:

```
filename:       /lib/modules/6.8.0-1064-qcom/kernel/drivers/net/wireguard/wireguard.ko.zst
description:    WireGuard secure network tunnel
intree:         Y
vermagic:       6.8.0-1064-qcom SMP preempt mod_unload modversions aarch64
```

`intree: Y` means the module ships with the kernel, and `vermagic` matches the running kernel.

## 2. Server installation
The server is installed with the road warrior script from [Nyr/wireguard-install](https://github.com/Nyr/wireguard-install):

```bash
wget https://git.io/wireguard -O wireguard-install.sh && bash wireguard-install.sh
```

The first run stops because root privileges are required, so the script is run again with `sudo`:

```bash
sudo bash wireguard-install.sh
```

### Installer prompts

| Prompt | Answer |
|---|---|
| Public IPv4 address or hostname | The board's LAN IP address |
| IPv6 address to use | Option 2 |
| Port | Default, `51820` (UDP) |
| Name of the first client | `AORUS` |
| DNS server for the client | Option 3, `1.1.1.1` |

<!-- TODO: state whether IPv6 option 2 was the stable address (mngtmpaddr) rather than the temporary one -->

The first prompt should be filled with the previously created dynamic DNS hostname. Because the ISP uses CGNAT ([05](docs/05-cgnat-and-remote-access.md)), the hostname does not reach the board, so the LAN address is used for testing on the home network.

![Installer prompts](../images/06-wireguard-install/wg_installer_prompts.png)

When the script finishes, it prints the location of the client profile (`/home/ubuntu/AORUS.conf`) and a QR code containing the profile. New clients can be added by running the script again.

![Installer finished](../images/06-wireguard-install/wg_installer_finished.png)

## 3. Client setup on the PC
Open PowerShell in a folder outside the Git repository and copy the profile from the board:

```powershell
sftp ubuntu@<pi-ip>
get AORUS.conf
bye
```

Then:
1. Open `AORUS.conf` in Notepad and check that the `Endpoint =` line holds the board's LAN address and port `51820`.
2. In the WireGuard app, choose **Import tunnel(s) from file** and select `AORUS.conf`.
3. Activate the tunnel.

## 4. Verification

**Server side.** `sudo wg show` lists the client as a peer with a recent latest handshake, and the transfer counters increase while traffic flows.

**Ping to the server's tunnel address** (this address exists only inside the tunnel):

```
ping 10.7.0.1
```

Result: replies with 0% loss and round-trip times of 1 to 3 ms.

![Ping through the tunnel](../images/06-wireguard-install/wg_ping_tunnel_on.png)

**Route check.** With the tunnel active, the first hop towards the internet is the server's tunnel address, so traffic passes through the board:

```
tracert -d 8.8.8.8
```

Result: first hop `10.7.0.1`.

![Traceroute with tunnel on](../images/06-wireguard-install/wg_tracert_tunnel_on.png)

<!-- TODO: add ping and tracert results with the tunnel switched off (first hop should be the router) -->

**Public IP.** The public IP shown by "what is my IP" sites does not change on the home network. The exit point is the same home connection used without the tunnel, so no change is expected. A changed address would only appear when connecting from outside the home network.

## Phone client over mobile data
A phone client tested over mobile data loaded pages extremely slowly and made no progress. The cause is CGNAT, which stops incoming connections before they reach the router (see [05](05-cgnat-and-remote-access.md)).

## Problems encountered
- Mobile-data test stalled because of CGNAT.

## Security notes
- The QR code and the `.conf` file contain the client's private key and are never committed to the repository.

## Result
The WireGuard server runs on the board, the PC connects through the tunnel on the home network, and traffic is routed through the board. Reaching the server from outside the home network remains blocked by CGNAT.
