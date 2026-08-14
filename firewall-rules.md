# Firewall Rules

Rule sets for each VLAN interface, written in a pfSense-style format (Action / Protocol /
Source / Destination / Port / Description). Rules are evaluated top to bottom, first
match wins — so more specific "allow" rules must come before the catch-all "deny" rule
on each interface.

**Global default:** every interface ends with a `Deny * → *` rule. Nothing is allowed
unless a rule above it explicitly permits it.

---

## VLAN 10 — Management interface rules

| # | Action | Protocol | Source        | Destination | Port     | Description                          |
|---|--------|----------|----------------|--------------|----------|----------------------------------------|
| 1 | Allow  | TCP      | VLAN10 net     | Firewall     | 443, 22  | Admin access to firewall itself        |
| 2 | Allow  | *        | VLAN10 net     | *            | *        | Management can reach every segment     |
| 3 | Deny   | *        | *              | VLAN10 net   | *        | Nothing else may initiate to Management|

---

## VLAN 20 — Staff interface rules

| # | Action | Protocol | Source      | Destination     | Port        | Description                        |
|---|--------|----------|--------------|------------------|-------------|---------------------------------------|
| 1 | Allow  | TCP      | VLAN20 net   | VLAN30 net       | 80, 443     | Access to self-hosted web apps        |
| 2 | Allow  | TCP      | VLAN20 net   | VLAN30 net       | 445, 2049   | File sharing (SMB / NFS) to NAS       |
| 3 | Allow  | *        | VLAN20 net   | WAN (Internet)   | *           | Normal internet access                |
| 4 | Deny   | *        | VLAN20 net   | VLAN10 net       | *           | No access to management interfaces    |
| 5 | Deny   | *        | *            | *                | *           | Default deny                          |

---

## VLAN 30 — Servers interface rules

| # | Action | Protocol | Source      | Destination     | Port     | Description                              |
|---|--------|----------|--------------|------------------|----------|--------------------------------------------|
| 1 | Allow  | TCP      | VLAN30 net   | WAN (Internet)   | 443, 80  | OS/package updates only                    |
| 2 | Allow  | TCP      | VLAN30 net   | VLAN30 net       | *        | Servers can talk to each other             |
| 3 | Deny   | *        | VLAN30 net   | VLAN10/20/40/50  | *        | Servers cannot initiate to other segments  |
| 4 | Deny   | *        | *            | *                | *        | Default deny                               |

---

## VLAN 40 — Guest interface rules

| # | Action | Protocol | Source      | Destination      | Port | Description                     |
|---|--------|----------|--------------|--------------------|------|-------------------------------------|
| 1 | Allow  | *        | VLAN40 net   | WAN (Internet)     | *    | Guests get internet access only     |
| 2 | Deny   | *        | VLAN40 net   | VLAN10/20/30/50    | *    | No access to anything internal      |
| 3 | Deny   | *        | *            | *                  | *    | Default deny                        |

---

## VLAN 50 — IoT interface rules

| # | Action | Protocol | Source      | Destination     | Port          | Description                              |
|---|--------|----------|--------------|------------------|----------------|---------------------------------------------|
| 1 | Allow  | TCP/UDP  | VLAN50 net   | WAN (Internet)   | 443, 8883      | Cloud connectivity (HTTPS, MQTT over TLS)  |
| 2 | Allow  | TCP      | VLAN20 net   | VLAN50 net       | 8080 (example) | Staff phone app control of IoT devices     |
| 3 | Deny   | *        | VLAN50 net   | VLAN10/20/30/40  | *              | IoT cannot initiate to anything internal   |
| 4 | Deny   | *        | *            | *                | *              | Default deny                               |

---

## Design notes

- Rule #2 on the IoT interface is intentionally narrow — it's the one deliberate hole in
  an otherwise fully isolated segment, and it only allows Staff devices *in*, never lets
  IoT devices initiate outbound to Staff. This is the kind of asymmetric rule that
  matters: a smart bulb should never be able to reach your laptop, but your phone should
  be able to reach the smart bulb to turn it on.
- Real deployments should replace the example port (8080) with whatever the actual smart
  home platform requires, and scope it to specific device IPs rather than the whole
  Staff subnet where possible.
- Logging should be enabled on all `Deny` rules that face outward-in (Guest, IoT) so
  blocked access attempts are visible for review — this is what actually lets you catch
  a compromised device trying to pivot.
