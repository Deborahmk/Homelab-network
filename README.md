# HomeLab Network

A segmented home-lab network design — VLANs, subnetting, and a firewall policy built
around the principle of least privilege: each segment can only reach what it actually
needs to.

![Network topology diagram](network-diagram.svg)

---

## Why segment a home network at all?

On a typical flat home network, every device — laptops, phones, smart TVs, IoT gadgets,
guests' phones — sits on the same subnet and can talk to every other device. A single
compromised smart plug can see and probe your laptop. This design fixes that by putting
each class of device on its own VLAN, with a firewall enforcing which segments can talk
to which.

---

## Topology

```
Internet → Firewall/Router (pfSense) → Managed Switch (802.1Q trunking)
                                              │
                ┌──────────────┬──────────────┼──────────────┬──────────────┐
            VLAN 10         VLAN 20        VLAN 30        VLAN 40        VLAN 50
           Management        Staff         Servers          Guest           IoT
```

See `network-diagram.svg` for the visual version.

**Equipment assumed:**
- A router/firewall capable of VLANs and stateful filtering (e.g. pfSense or OPNsense on
  a small appliance, or a consumer router with equivalent firmware like OpenWRT)
- A managed switch supporting 802.1Q VLAN tagging
- A wireless access point supporting multiple SSIDs mapped to different VLANs

---

## IP addressing scheme (subnetting plan)

Each VLAN gets its own /24 subnet — simple, plenty of address space for a home lab, and
easy to reason about.

| VLAN ID | Name       | Subnet           | Usable range                  | Purpose                                  |
|---------|------------|------------------|--------------------------------|-------------------------------------------|
| 10      | Management | 10.0.10.0/24     | 10.0.10.1 – 10.0.10.254        | Router/switch/AP admin interfaces only    |
| 20      | Staff      | 10.0.20.0/24     | 10.0.20.1 – 10.0.20.254        | Personal laptops, phones (trusted devices)|
| 30      | Servers    | 10.0.30.0/24     | 10.0.30.1 – 10.0.30.254        | Home lab servers, NAS, self-hosted apps   |
| 40      | Guest      | 10.0.40.0/24     | 10.0.40.1 – 10.0.40.254        | Visitor Wi-Fi — internet only, isolated   |
| 50      | IoT        | 10.0.50.0/24     | 10.0.50.1 – 10.0.50.254        | Smart plugs, cameras, TVs — isolated      |

Each subnet has 254 usable host addresses (`/24` = 256 total, minus network and
broadcast addresses) — far more than a home network needs, but keeping every VLAN the
same size makes the firewall rules easier to read and maintain.

---

## Security policy

**Default posture: deny all inter-VLAN traffic, then explicitly allow what's needed.**
This is the opposite of how most home routers ship (default-allow), and it's the single
biggest thing that makes a segmented network actually secure rather than segmented in
name only.

| From → To            | Allowed?  | Why |
|------------------------|-----------|-----|
| Management → All        | ✅ Allow  | Admins need to reach every segment to manage it |
| All → Management        | ❌ Deny   | No segment should be able to reach admin interfaces |
| Staff → Servers          | ✅ Allow (specific ports) | Staff devices need access to self-hosted apps |
| Staff → Internet         | ✅ Allow  | Normal browsing |
| Servers → Internet       | ✅ Allow (limited) | Updates, but restricted outbound to reduce exfiltration risk |
| Guest → Internet          | ✅ Allow  | That's the whole point of guest Wi-Fi |
| Guest → Any internal VLAN | ❌ Deny   | Guests should never reach your devices |
| IoT → Internet            | ✅ Allow (limited) | Many devices need cloud connectivity to function |
| IoT → Any internal VLAN   | ❌ Deny   | If a smart device is compromised, it can't pivot inward |
| IoT → Staff (specific)    | ✅ Allow (app control ports only) | e.g. a phone app controlling smart lights, on a narrow port range |

See `firewall-rules.md` for the actual rule set in a pfSense-style format.

---

## Files in this project

- **`network-diagram.svg`** — the topology diagram
- **`firewall-rules.md`** — the full firewall rule set (deny-by-default with explicit allows)
- **`vlan-switch-config.txt`** — example managed switch configuration (Cisco-style CLI) to create the VLANs and trunk port
- **`README.md`** — this file

---

## What I'd build next

This is a design document — the natural next step is implementing it on real hardware
(or a home-lab simulation in something like GNS3 or EVE-NG) and documenting the actual
results: firewall logs showing blocked inter-VLAN attempts, a speed/latency comparison
before and after segmentation, and screenshots of the working pfSense rule set.
