cat << 'EOF' > ~/portfolio/README.md
# TKH Innovation Fellowship - Session 04: Network Troubleshooting Lab

## Objective

Restore network connectivity on a Linux server after a script intentionally disabled the primary network interface, then capture evidence of the restored configuration.

## What Happened

1. Verified network health with `ip link` and `ip route`
2. Ran an instructor-provided audit script via `curl | sudo bash`
3. Script brought down `enp0s3`, killing the SSH session
4. Recovered via VirtualBox console using `sudo ip link set enp0s3 up` and `sudo dhcpcd enp0s3`
5. Captured restored routing table to `network_audit.txt`

## Key Commands Used

- `ip link` - Check interface status (UP/DOWN)
- `ip addr show enp0s3` - Verify IP address assignment
- `ip route` - View routing table and default gateway
- `sudo ip link set enp0s3 up` - Bring interface back online
- `sudo dhcpcd enp0s3` - Request IP and routes from DHCP

## Files

- `session_04/briefing.txt` - Mission intel with target gateway and interface
- `session_04/network_audit.txt` - Captured routing table after recovery

## Tools and Concepts

Networking fundamentals (OSI Layers 1-3), Linux interface management, DHCP, routing tables, VirtualBox NAT networking
EOF
