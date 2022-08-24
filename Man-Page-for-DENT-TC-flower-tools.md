# Commands

- **iptables-unroll** - Compile JUMP/GOTO statements in an
  `iptables-save` ruleset file into a compatible format. The output
  format is “mostly” compatible with IPTABLES, but uses chain targets
  that are not directly supported by IPTABLES. 
- **iptables-scoreboard** - Consume the output of `iptables-unroll`,
  attempting to compress the rules by grouping them by ingress
  interface. Adjacent rules that transitively span all interfaces
  (e.g. swp+) or span all trunk ports for a given VLAN id can be
  simplified/merged 
- **tc-flower-load** - do the actual conversion from IPTABLES rules to
  TC rules refer appendix for the exact field conversion. 
- **tc-flower-show** - display the TC rules in a tabular format

# Synopsis

- **iptables-unroll** iptables-unroll [OPTIONS] SRC DST [CHAIN]

```
OPTIONS :=
--multi-chain Allow multiple chain specifiers (separated by commas)
--multi-interface Allow multiple interface specifiers (separated by commas)
--override-interface Allow interface overrides in chain targets
  (default is to raise an error)
--extended Support IPTABLES target extensions
```

- **iptables-scoreboard** [OPTIONS] SRC DST [CHAIN] [INTERFACE ... ]

```
OPTIONS :=
 -v|--verbose Verbose logging
 -q|--quiet Quiet logging
 --strict Do not generate rules for unspecified (wildcard) interfaces
 -h|--help|-? Print this help
CHAIN := defaults to FORWARD
INTERFACE := list corresponds to all (front-panel) interfaces
   Without --strict, we can generate rules that affect un-specified interfaces
   With --strict, we specify verbose rules to not affect un-specified interfaces,
    at the cost of rule length.
```

- **tc-flower-load** [OPTIONS] SRC [CHAIN] [INTERFACE ...]

```
OPTIONS :=
  -4|-6 Select IPv4 or IPv6
  -q|--quiet Suppress warning messages
  -v|--verbose Show debug messages (including command traces)
  --non-atomic Quick-load rule sets with non-atomic updates
  --drop Quick-load rule sets with a default-drop policy (atomic but
      otherwise destructive)
  --offload
  --no-offload Force/disallow hardware offload
  --shared-block
  --no-shared-block Choose a filter load strategy (one chain per interface
      vs one shared block for all interfaces)
  --scoreboard Output is from 'iptables-scoreboard' instead of 'iptables-unslice'
  --log-ignore Ignore LOG targets
  --police-accept Accept traffic for POLICE targets (WARNING!)
  --addrtype-pass
  --addrtype-fail Treat addrtype matches as pass (always match) or fail (never match)
  --addrtype-extended Accept extended addrtype matches (IPROUTER)
  --setclass-ignore Ignore the SETCLASS target
  --multi-match Support comma-separated matches for port, IP address
  --port-unroll N Unroll statements of the form --sport M:M+N into individual
       port matches
  --hack-vlan-arp Always allow vlan-encapsulated ARPs (needed if the existing rules
       drop all TCP/UDP, which TC inadvertently interprets as "all IP, including ARP")
  --drop-mode trap
  --drop-mode trap,RATE
  --drop-mode trap,RATE,BURST
       Configure handling for dropped packets
         - 'trap' --> trap dropped packets to the CPU for logging
         - 'trap,RATE,BURST' --> trap/log packets below a given RATE,
                                 allow for bursts, drop the rest
       Specifying 'trap' without RATE,BURST is NOT RECOMMENDED!
  --profile Enable call profiling
  --no-batch     Do not batch TC commands
  --reject-drop  Drop packets with a REJECT target(otherwise report an error)
  --continue-suppress Suppress no-op rules (TC 'continue' actions)
       Enable this if your switchdev implementation does not offload the 'continue' action.
  -h|--help|-? Print this help
SRC := should be the output of 'iptables-slice' (for —no-shared-block) or
       'iptables-unslice' (for —shared-block)
CHAIN := defaults to FORWARD
INTERFACE := list corresponds to all (front-panel) interfaces
```

- **tc-flower-show** [OPTIONS] [-b BLOCK] [-i INTERVAL] [INTERFACE ...]

```
OPTIONS :=
 -v|--verbose Verbose logging
 -i|--interval display the TC rules every INTERVAL seconds
 -b|--block block to display
 -n|--non-zero Display only TC rules that are hit
BLOCK := block to display
INTERVAL := display every INTERVAL seconds
INTERFACE := list corresponds to all (front-panel) interfaces
```

# Prerequisites

- The `petunia.service` unit should be enabled and started after any
  ZTP/initial configuration is completed. 

```
sudo systemctl status petunia.service

```

# Scenarios

## Bootup or change in firewall config

The `petunia` service that is launched at startup will load the
IPTABLES rules and TC filters at bootup time. If a new config is generated
then the service should be restarted.

```
#1. delete old rules if any
iptables -F
#2. load the IPTABLES rules
iptables-restore /tmp/dent.iptables
#3. save the filter table for TC filter load
iptables-save -t filter  > /tmp/iptables.rules
#4 straigthen out the jumps, returns and loops
iptables-unroll --multi-interface --extended /tmp/iptables.rules /tmp/iptables-unrolled.rules FORWARD
#5 expand the rules so that 
iptables-scoreboard /tmp/iptables-unrolled.rules /tmp/iptables-scoreboarded.rules FORWARD swp+
#6 perform the iptables to TC flower load
tc-flower-load -v --scoreboard --offload --port-unroll 5 --shared-block --hack-vlan-arp --log-ignore --drop-mode trap,1Kbps,100 --continue-suppress /tmp/iptables-scoreboarded.rules FORWARD swp+
```

## Port Enable/Disable sequence

The `petunia` service should be restarted when there is any
change in creation/deletion/association of ports (swp, vlan, bridge,
bond etc). The service would essentially perform the below steps.

```
#1 expand the rules so that 
iptables-scoreboard /tmp/iptables-unrolled.rules /tmp/iptables-scoreboarded.rules FORWARD swp+
#2 perform the iptables to TC flower load
tc-flower-load --scoreboard  --shared-block /tmp/iptables-scoreboarded.rules FORWARD swp+
```
