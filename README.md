# OT Security Lab

Home lab for learning industrial (OT) cybersecurity: a soft PLC, Modbus TCP traffic analysis, an attack and defenses.

## Progress
- [x] Step 1 – Setup and first PLC program
- [x] Step 2 – Modbus traffic analysis in Wireshark
- [ ] Step 3 – Unauthorized write attack
- [ ] Step 4 – Firewall defense
- [ ] Step 5 – Detection with Suricata

## Step 1 – Setup
OpenPLC Runtime v3 running on an Ubuntu VM with a motor start/stop program (latching logic) written in Structured Text.

Issues solved:
- OpenDNP3 build failed with CMake 4 (fixed with `CMAKE_POLICY_VERSION_MINIMUM=3.5`)
- Modbus server could not bind to port 502 as a non-root user (fixed with `net.ipv4.ip_unprivileged_port_start=502`)

Motor stays on after the start signal is released:

![Motor latching](motor.png)
## Step 2 – Modbus traffic analysis

I captured the traffic between a Python client and the PLC in Wireshark (`modbus-only.pcapng`).

- Function code 1 (Read Coils) reads the current state
- Function code 5 (Write Single Coil) writes a value: `ff00` = ON, `0000` = OFF
- Coil addresses: 0 = motor, 1 = start, 2 = stop

Modbus TCP has no authentication or encryption, so any host that can reach port 502 can control the motor.

![Modbus capture](modbus.png)