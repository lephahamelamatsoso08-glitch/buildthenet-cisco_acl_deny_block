[Completion summary and commands](COMPLETION.md)

# Erroneous Deny Rule in Standard ACL Blocks Workstations

_Incident response · LAN · ACL_

**Status: Verified.** Completed on 2026-12-22; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-22. Built in a simulation — no physical or production equipment was involved.

## Scenario

MIA-Dev-PC and the rest of the development LAN reach MIA-Target-Server again · MIA-Quarantine-Laptop stays blocked

## Requirements

| # | Requirement | Status | Checked by |
|---|---|---|---|
| 1 | Access list 20 blocks only the quarantined laptop; the development team reaches MIA-Target-Server. | Passed | Sandbox check |

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| MIA-Dev-PC | Fa0 | 192.168.141.10/24 | 255.255.255.0 | VLAN 1 | 192.168.141.1 |
| MIA-Quarantine-Laptop | Fa0 | 192.168.141.66/24 | 255.255.255.0 | VLAN 1 | 192.168.141.1 |
| MIA-RTR-Filter | Gi0/0 | 192.168.141.1/24 | 255.255.255.0 | routed |  |
| MIA-RTR-Filter | Gi0/1 | 10.50.0.1/30 | 255.255.255.252 | routed |  |
| MIA-Target-Server | Fa0 | 10.50.0.2/30 | 255.255.255.252 | routed | 10.50.0.1 |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. <removed>

- [MIA-SW-Dev](configs/MIA-SW-Dev.txt)
- [MIA-RTR-Filter](configs/MIA-RTR-Filter.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/live)
