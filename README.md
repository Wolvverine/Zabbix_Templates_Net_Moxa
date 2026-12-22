# Zabbix templates for Moxa industrial Ethernet switches

Zabbix has no official templates for Moxa switches and this repository has two Moxa-specific SNMP templates. Each one includes everything from the generic network SNMP template and adds Moxa private MIB objects and SNMP traps.

| File | Template name | Devices | MIB source |
|---|---|---|---|
| `template_net_moxa_rks_g4000_snmp.yaml` | `Moxa RKS-G4000 by SNMP` | RKS-G4000 series (firmware 5.x) | Moxa MIB package for RKS-G4000 v5.0 (`1.3.6.1.4.1.8691.600/602/603/608`) + `IEC-62439-2-MIB` |
| `template_net_moxa_sds3000_snmp.yaml` | `Moxa SDS-3000 SDS-G3000 by SNMP` | SDS-3000 / SDS-G3000 series (firmware 3.x) | `MOXA-SDSSERIES-MIB` v3.3 (`1.3.6.1.4.1.8691.23`) |

The two families use different, non-overlapping private MIB trees.

## Requirements

- Zabbix 8.0.
- SNMP v2c or v3 enabled on the switch, with an SNMP interface on the host in Zabbix.
- To use the trap items: Zabbix SNMP trapper with snmptrapd and a trap receiver (the Bash script `zabbix_trap_handler.sh`, the Perl script `zabbix_trap_receiver.pl` or SNMPTT), and traps configured on the switch to point at the Zabbix server or proxy. See [SNMP trap setup](#snmp-trap-setup-bash-receiver).

The templates use numeric OIDs, so you do **not** need to load the Moxa MIB files on the Zabbix server.

## Installation

1. In Zabbix go to *Data collection → Templates → Import* and import the YAML file.
2. Link the template to the host. Do not link *Network Generic Device by SNMP* as well, because its content is already included.
3. Review the macros (see below). Set per-port or per-input overrides with context macros where needed.

## SNMP trap setup (Bash receiver)

Zabbix does not receive traps itself. snmptrapd receives them, passes each trap to a receiver script, and the script appends it to a file. The Zabbix SNMP trapper process reads that file. In Zabbix 8.0 the simplest receiver is the Bash script `zabbix_trap_handler.sh`, which needs only snmptrapd (no Perl or SNMPTT).

1. **Zabbix server or proxy:** in `zabbix_server.conf` (or `zabbix_proxy.conf` if a proxy monitors the switches), then restart the service:

   ```
   StartSNMPTrapper=1
   SNMPTrapperFile=/var/lib/zabbix/snmptraps/snmptraps.log
   ```

   Do not put the file in `/tmp` when systemd `PrivateTmp` is enabled.

2. **Receiver script:**

   ```bash
   mkdir -p /var/lib/zabbix/snmptraps
   curl -o /usr/sbin/zabbix_trap_handler.sh \
     https://raw.githubusercontent.com/zabbix/zabbix-docker/trunk/templates/scripts/snmptraps/zabbix_trap_handler.sh
   chmod +x /usr/sbin/zabbix_trap_handler.sh
   ```

   Check that `ZABBIX_TRAPS_FILE` in the script points to the same file as `SNMPTrapperFile`.

3. **snmptrapd** (`/etc/snmp/snmptrapd.conf`):

   ```
   traphandle default /bin/bash /usr/sbin/zabbix_trap_handler.sh

   # SNMPv2c
   authCommunity log,execute,net <community>

   # SNMPv3 - one createUser line per switch, using the value of the "SNMP engine ID" item
   createUser -e 0x<engineID> <user> SHA <authPassword> AES <privPassword>
   authUser log,execute <user>
   ```

   Enable and restart snmptrapd, and open UDP port 162 in the firewall. On RHEL-based systems also check that SELinux allows snmptrapd to run the script and write to the trap directory.

4. **Test** (the engine ID must match a `createUser` line):

   ```bash
   snmptrap -v 3 -n "" -a SHA -A <authPassword> -x AES -X <privPassword> -l authPriv \
     -u <user> -e 0x<engineID> localhost 0 linkUp.0
   tail -f /var/lib/zabbix/snmptraps/snmptraps.log
   ```

5. **Host matching:** Zabbix assigns a trap to the host whose SNMP interface IP or DNS matches the trap source address. If the switch sends traps from another address, they end up as unmatched traps instead of on the host.

6. **Log rotation:** Zabbix does not rotate the trap file. Rotate it with logrotate: rename the file first and delete it later (`delaycompress`), so no traps are lost.

If snmptrapd logs `unknown engine ID` or `authentication failure` (`journalctl -u snmptrapd`), the engine ID, user, passwords or algorithms do not match the switch.

## What is monitored

### Inherited from Network Generic Device by SNMP

- ICMP availability, packet loss and response time.
- SNMP agent availability.
- System name, description, contact, location, object ID and uptime, plus a "host has been restarted" trigger.
- Interface discovery (IF-MIB): traffic, errors, discards, speed, operational status, link down, high bandwidth and high error rate triggers.
- Duplex discovery (EtherLike-MIB) with a half-duplex trigger.
- Fallback SNMP trap item.

### Added in SDS-3000/G3000 and RKS-4000 templates

- **Inventory:** model, serial number, firmware version and number of ports, filled into host inventory. Triggers fire on firmware change and on device replacement (serial number change).
- **Power inputs:** status of each power input, with a trigger when an input is off or not present.
- **SFP / fiber DDM:** temperature, voltage, Tx and Rx optical power, and device-reported warning limits. Triggers fire for high temperature, low or high Rx power and low Tx power. A graph prototype shows Rx/Tx power, and a dashboard is included.
- **PoE:** system power and budget, with a trigger when consumption gets close to the budget. Per-port status, output, consumption, voltage, current and PD failure check, with triggers for faults and PDs that do not respond.
- **SNMP traps:** traps are grouped into items, most of them with a trigger. Trap regexes match both the numeric OID and the MIB object name.
- **Standard traps:** linkUp / linkDown (IF-MIB) and LLDP neighbor change (`lldpRemTablesChange`) are recorded in their own items without triggers. Link down is already alarmed by interface polling, and the trap item also records short link flaps between polls.
- **SNMP engine ID:** the switch engine ID (`SNMP-FRAMEWORK-MIB::snmpEngineID.0`), formatted as `0x…` so it can be pasted straight into `createUser -e` in `snmptrapd.conf`. An informational trigger fires when the engine ID changes, for example after a factory reset or device replacement, as a reminder to update snmptrapd.

### RKS-G4000 only

- CPU utilization (current and 5-minute average), memory utilization and size, and power consumption, with CPU and memory triggers and a graph.
- Digital inputs and relay outputs. The DI alarm state is configurable.
- Moxa port forwarding state and media type.
- Loop protection, with a trigger when a loop is detected.
- RSTP port role and BPDU / root / loop guard inconsistencies.
- Turbo Ring V2: ring status, master, master change, ring port status, and coupling port status.
- Turbo Chain primary and secondary port status.
- MRP (IEC 62439-2): operational role, ring port states, ring-open detection and ring-open counter.
- Event log entry count.
- Traps:
  - power lost or dying gasp, and power restored
  - DI change
  - configuration change
  - account, password or certificate change
  - login lockout
  - redundancy topology change (Turbo Ring, Turbo Chain, RSTP, MSTP, MRP, Dual Homing, coupling), including RSTP port role change and the standard IEEE 802.1 / BRIDGE-MIB spanning tree topology change and new root traps
  - fiber check warning
  - PoE warnings, and PoE port power on/off
  - port security or link health events (port security, 802.1X, rate limit, link health check, MACsec, DHCP snooping)
  - IEC 61850 GOOSE check
  - event log capacity

### SDS-3000 / SDS-G3000 only

- PROFINET IO, Modbus TCP and EtherNet/IP service status.
- Spanning tree: whether this switch is root (with a trigger on root role change), the active redundancy protocol, and per-port STP status.
- Traps:
  - configuration change or import
  - power input change
  - LLDP change (Moxa `lldpChgTrap` and standard `lldpRemTablesChange`)
  - ABC-02 events
  - authentication failure
  - account change
  - event log capacity
  - fiber warning
  - MRP multiple managers and MRP ring open
  - PoE warning

Optional features are created by low-level discovery rules: PoE, Turbo Ring, coupling, Turbo Chain and MRP on RKS, and PoE and STP on SDS. Models or configurations without these features do not get unsupported items.

## Macros

Macros from the generic template (`{$ICMP_LOSS_WARN}`, `{$IF.UTIL.MAX}`, `{$NET.IF.*}`, `{$SNMP.TIMEOUT}`, etc.) keep their original meaning. The table lists the macros these templates add:

| Macro | Default | Description |
|---|---|---|
| `{$MOXA.PWR.MONITOR}` | `1` | Set it to `0` with the power input number as context for an input that is intentionally not connected, e.g. `{$MOXA.PWR.MONITOR:"2"}=0`. |
| `{$MOXA.FIBER.TEMP.MAX}` | `75` | SFP temperature threshold, °C. Context: port index. |
| `{$MOXA.FIBER.RX.MIN}` | `-25` | Minimum Rx optical power, dBm. Context: port index. |
| `{$MOXA.FIBER.RX.MAX}` | `0` | Maximum Rx optical power (receiver overload), dBm. Context: port index. |
| `{$MOXA.FIBER.TX.MIN}` | `-12` | Minimum Tx optical power, dBm. Context: port index. |
| `{$MOXA.FIBER.MODEL.MATCHES}` | `\S` | Discover SFP ports whose model name matches this regex. |
| `{$MOXA.FIBER.MODEL.NOT_MATCHES}` | `^(N/?A\|-+\|None\|none)$` | Skip SFP ports whose model name matches this regex (empty slots). |
| `{$MOXA.POE.UTIL.MAX}` | `90` | PoE consumption threshold, as % of the PoE budget. |
| `{$MOXA.TRAP.WINDOW}` | `1h` | How long a trap-based problem stays open after the last matching trap. Also used for the MRP ring-open event window. |
| `{$CPU.UTIL.CRIT}` | `90` | *(RKS only)* CPU utilization threshold, %. |
| `{$MEMORY.UTIL.MAX}` | `90` | *(RKS only)* Memory utilization threshold, %. |
| `{$MOXA.DI.ALARM.STATE}` | `-1` | *(RKS only)* DI state treated as an alarm: `0` = open, `1` = short, `-1` = disabled. Context: DI index. |

The default fiber thresholds are generic. Adjust them to the datasheet of the SFP modules you use, especially for long-haul links.

## Known limitations and notes

- **Text values:** fiber DDM values and some PoE values are returned as text (`DisplayString`). The templates take the first number from the string with a regex. Rx/Tx are assumed to be in dBm.
- **Units:** the MIBs do not define units for power consumption and PoE power. Watts are assumed. On SDS, the per-port PoE consumption, voltage and current are stored as raw integers.
- **SNMPv1 traps:** use v2c or v3 traps. SNMPv1 traps use a different text format, and the trap regexes may not match it.
- **SNMPv3 traps:** snmptrapd accepts SNMPv3 traps only from a user defined with the sending switch's engine ID (`createUser -e <engineID> …`), so each switch needs its own entry. Use the *SNMP engine ID* item to get the value. If the switch can send SNMPv3 informs, a single `createUser` without `-e` covers all switches.
- **Trap timestamp format:** the trap items use the log time format `hh:mm:sszyyyy/MM/dd` from the generic template, which matches the Perl receiver. The Bash receiver writes timestamps as `yyyy-MM-ddThh:mm:ss`. Traps are received either way. To have the log timestamp parsed with the Bash receiver, change *Log time format* on the trap items.

## Credits

Based on the official Zabbix template *Network Generic Device by SNMP* (Zabbix SIA). The Moxa MIB files are © Moxa Inc.
