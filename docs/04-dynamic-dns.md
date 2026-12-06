# 04 - Dynamic DNS

## Goal
Give the Pi a stable hostname that always points to the home network's
public IP address, so the VPN can be reached without knowing the
current IP.

## Why it is needed
Home internet connections usually receive a public IP address that can
change. A DDNS service maps a fixed hostname to the current address, and
a small client on the Pi updates the mapping whenever the address
changes.

## Components
| Component | Role |
|---|---|
| FreeDNS (freedns.afraid.org) | Hosts the hostname and A record |
| ddclient | Runs on the Pi and sends the current public IP to FreeDNS |

## Steps
1. Create a FreeDNS account and add an A record under a chosen
   subdomain. Set destination to 0.0.0.0 to be able to test if the dynamic IP assignment software works.

   ![Freedns subdomain](../images/04-dynamic-dns/ddclient_subdomain_register.png)

3. Install ddclient on the Pi: `sudo apt install ddclient`
4. Edit `/etc/ddclient.conf` (sanitized example in
   `configs/ddclient.conf.example`):
```
daemon=5m
timeout=10
syslog=no # log update msgs to syslog
#mail=root # mail all msgs to root
#mail-failure=root # mail failed update msgs to root
pid=/var/run/ddclient.pid # record PID in file.
ssl=yes # use ssl-support. Works with
# ssl-library

use=web
server=freedns.afraid.org
protocol=freedns
login=YOUR FREEDNS LOGIN
password=YOUR FREEDNS PASSWORD
your.freedns.domain
```
* commands obtained from https://notthebe.ee/blog/set-up-your-own-vpn-on-raspberry-pi/#template with some modifications made 

4. Edit `/etc/default/ddclient`

```
run_dhclient="false"
run_ipup="false"
run_daemon="true"
daemon_interval="300"
```

This file only controls whether the service runs and how often updates
are checked. The credentials and hostname are set in `/etc/ddclient.conf`.
The interval here (`300` seconds) matches `daemon=5m` in the main config.

 ![ddclient default](../images/04-dynamic-dns/ddclient_default.png)
 
5. Run a one-off update to do quick testing by reading the result: `sudo ddclient -daemon=0 -verbose -noquiet`

6. Enable and start the service:
   `sudo systemctl restart ddclient` 
   `sudo systemctl enable ddclient`
   
## Verification
- The one-off run ends with a `SUCCESS` line.
- The FreeDNS record changes from `0.0.0.0` to the public IP.
- `systemctl status ddclient` shows `active (running)` and the process
  sleeping between checks (see `images/04-dynamic-dns/`).

## Security notes
- The config file holds the account password in plain text, hence the
  restricted permissions. The real file is never committed.
- Debug mode (`-debug`) prints the update token and credential hash.
  Avoid sharing that output.


## Result
The hostname follows the public IP automatically. This is the
prerequisite for reaching the VPN from outside the home network.
