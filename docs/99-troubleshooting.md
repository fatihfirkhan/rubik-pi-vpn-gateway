## SSH: "REMOTE HOST IDENTIFICATION HAS CHANGED"

### Problem
Connecting to the Pi with `ssh ubuntu@<pi-ip>` failed with a full-screen
warning and `Host key verification failed`, even though SSH had worked
days earlier.

### Why it happens
On first connection to a host, SSH saves the server's public key (a
fingerprint of the server's identity) in `~/.ssh/known_hosts`. On every
later connection, the key presented by the server is compared against
the saved one. A mismatch makes SSH refuse the connection, because a
changed key can indicate a man-in-the-middle attack.

In practice, the cause is usually harmless:
- The Pi was reflashed or reinstalled, generating new SSH host keys.
- The router assigned the IP address to a different device.
- (Rare) Another party is intercepting the connection.

**Cause in this case:** The Pi was originally reachable at 192.168.0.20.
After the LAN cable was unplugged and reconnected, the router assigned
192.168.0.23. The `known_hosts` file on the PC already held an older key
for that address, so SSH detected a mismatch and refused the connection.
The router's device list confirmed 192.168.0.23 was the Pi before the
stale entry was removed.

### Fix
1. Verify the device at the IP address. Check the router's
   connected-devices list and confirm the device is the Pi.
2. Only if the device is the expected one, remove the old key:
   `ssh-keygen -R <pi-ip>`
3. Reconnect and accept the new fingerprint when prompted.

### Prevention
- Set a DHCP reservation in the router so the Pi always receives the
  same IP address.
- Avoid blindly deleting `known_hosts` or disabling strict host key
  checking. Doing so removes the protection the warning provides.

### Lesson learned
Host key checking protects against impersonation. Investigate the
warning before bypassing it.
