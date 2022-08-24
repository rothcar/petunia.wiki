# Introduction

This document should serve as an introduction to TC (tc-flower,
tc-police) features on dentOS and switchdev devices. The document also
proposes how to use TC to augment and/or replace IPTABLES features
currently in use in infrastructure devices. The should address
transitioning from using IPTABLES to TC, while calling out caveats in
the initial release. 

# Background

Network infrastructure devices (switches and servers) currently use
IPTABLES for firewall and policer configuration. The firewall and
policer mechanism that switchdev uses is based on TC rather than
IPTABLES, so some amount of education/tooling is required to onboard
these devices. Both IPTABLES and TC have CLI interfaces to
incrementally build rule sets, and both them can be scripted so that
rules can be updated en masse. By default, though, TC lacks a
persistency mechanism (the ability to save a rule set and load it
later) which hinders interactive work flows. It also lacks an atomic
update mechanism like `iptables-restore`, meaning that loading a saved
rule set potentially leaks traffic during the update. Both of these
shortfalls need to be addressed before TC is a viable replacement here
for IPTABLES.

# Goals

- Provide a translation layer to enable use of existing IPTABLES rules
  with dentOS/switchdev devices 
- Provide a workflow and tooling to achieve rule persistence (rule
  sets can be saved and updated as a whole) 
- Provide a workflow and tooling to support interactive rule
  maintenance (add or a delete a single rule, but do not leak traffic
  while the change is being propagated) 
- Where there are gaps, provide guidance to engineers on how to manage
  the transition from IPTABLES to TC 
- Lower the barrier to entry for using dentOS/switchdev devices

# Glossary

- dent and dentOS - A network operating system derived from ONL (Open
  Network Linux).
- switchdev - A Linux networking driver for switching ASICs. The
  switchdev driver does not depend on a proprietary vendor API. All of
  the networking features of the ASIC are exposed directly to the
  kernel. 
- IPTABLES - An implementation of network firewall and policers in the
  Linux kernel. The main subsystems of IPTABLES are the `filter` table
  (firewall and policers) and the `mangle` table (network address
  translation).
- Firewall - A firewall matches a packet based on its headers (and
  other criteria) and makes a decision to DROP/ALLOW/TRAP a packet. 
- Policer - A policer matches a packet based on all of the above, plus
  live statistics on packet rates, to decide to DROP packets that are
  over the specified limit.
- TC - "Traffic Control", a Linux subsystem (kernel modules and the
  `iproute2` userland tools) to implement traffic shaping, queueing,
  policing and ACLS. The main interfaces to TC are the `tc` CLI tool
  and an API that uses kernel netlink sockets.
- TC qdisc - Queueing Discipline, the algorithm chosen by the user to
  implement shaping and policing.
- TC class - one band of traffic in a queueing discipline; different
  bands can be scheduled with different priorities.
- TC filter - TC rule that matches on packet headers to assign traffic
  to different classes/bands.
- TC action - special case of a filter that can DROP/ALLOW/TRAP
  traffic instead of reclassifying; these serve double duty as
  firewall rules.
- tc-flower - There are many TC filter modules. The `flower` filter is
  one that operates on symbolic packet headers, and bears the most
  resemblance to IPTABLES filter rules.
- tc-police - A TC filter action that can be configured to drop
  traffic that are over the specified limit.

# References

- [Dent TC tool man page](ManPage.md)
- [tc-flower man-page](url:https://man7.org/linux/man-pages/man8/tc-flower.8.html)
- atomic ACL update in IPTABLES using
  [iptables-restore](url:https://github.com/wertarbyte/iptables/blob/master/iptables-restore.c)
  There, note that there is a specific API call into _libipt_ to load a set of ACLs atomically.
- Notes from Mellanox on
  [tc-flower](url:https://github.com/Mellanox/mlxsw/wiki/ACLs). Includes
  useful discussion of filter blocks and filter chains.
- Gentoo Linux has a useful
  [README](url:https://wiki.gentoo.org/wiki/Traffic_shaping) that
  explains shaping in layman’s terms.
- Documentation for the
  [libnl interface to tc](url:http://www.infradead.org/~tgr/libnl/doc/api/group__tc.html)
  (not complete).
- Home page for
  [iproute2](url:https://wiki.linuxfoundation.org/networking/iproute2)
  (parent package for TC)
- [Source code](url:https://git.kernel.org/pub/scm/network/iproute2/iproute2.git)
  for iproute2. Marvel in the g(l)ory of the
  [TC sources](url:https://git.kernel.org/pub/scm/network/iproute2/iproute2.git/tree/tc).

# Out of Scope and Non-Goals

- **Traffic shaping** - Not implemented in switchdev yet. We will
  iterate process followed to implement firewall in September to
  deliver TC shaping goals.
- **Egress Firewall/shaping** - First release of dent does not support
  egress port related firewall/shaping. This is equivalent of OUTPUT
  chains and FORWARD chains that are dependent on output ports in
  IPTABLES.
- **"True" TC persistence** via some sort of 'tc-save' mechanism -  We
  will iterate back to deliver this, scheduling is not finalized.
- **NAT** - TC _does_ implement a restricted form of network address
  translation. NAT is also not available in first release of Dent.
- **CPU traffic filtering** - The TC infrastructure is applied to all
  traffic, whether or not it is routed or going to/from the CPU. If we
  already have a working set of IPTABLES rules for CPU traffic, it's
  not necessary to replace them with TC. TC and IPTABLES can coexist
  on the same system.
- **Support for non-switchdev devices** -  For a non-switchdev device
  that has no hardware offload, the prior art (IPTABLES rules) is
  fine. It _is_ a goal to support both types of devices, just not
  both of them with TC.
- **Support for everything that IPTABLES supports** - We are limiting
  the scope of this work to the subset of (existing) IPTABLES features
  that can be implemented in TC/switchdev, that means the
  configuration that is currently used in IHM store deployments. What
  is supported and what is not is not part of this document, there
  will be a separate review for this.
- **Upstreaming this work** - This is something that we should do
  eventually (it touches dentOS but not Amazon-specific IP) but this
  is not a gating factor for this work to proceed.

# Architecture

In the absence of a "true" TC persistence mechanism, our approach will
be to intercept the IPTABLES rules already in use (either the scripted
rules in a ZTP config, or the interactive rules an engineer types in)
and translate them on-the-fly into an appropriate TC config.

To do this, we need to sanitize the existing IPTABLES interfaces
(since not all IPTABLES rules have TC equivalents) and interject TC
translation steps at each point in the workflow where the IPTABLES
config may change:

1. at boot time, when a default/empty set of rules is constructed
2. at recovery time, if an on-disk set of rules is to be restored from
   local storage
3. at ZTP time, when a complete set of rules is spelled out for the
   device
4. at the CLI, when an engineer is hand-editing firewall entries.

## Information Extraction from IPTABLES

### IPTABLES unrolling

IPTABLES arranges rules into 'chains', which can referenced by name
and invoked like subroutines. The kernel maintains a call stack of
chain calls, leading to a (reasonably) elegant refactoring mechanism:

```
iptables -A INPUT -p tcp ... -j DROP    # terminal rule
iptables -A INPUT -p tcp ... -j OTHER   # invoke 'OTHER' as a subroutine
iptables -A INPUT -p tcp ... -j DROP    # continue processing after 'OTHER' is finished

iptables -A OTHER -p tcp ... -j DROP    # process traffic in a subroutine
iptables -A OTHER -p tcp ... -j RETURN  # early-return from OTHER back up to INPUT
iptables -A OTHER -p tcp ... -j DROP
# after falling off the end of OTHER, an implicit RETURN back to INPUT
```

IPTABLES also has a 'goto', which does has the effect of collapsing the RETURN frames:

```
iptables -A INPUT -p tcp ... -j DROP   # terminal rule
iptables -A INPUT -p tcp ... -j OTHER  # invoke 'OTHER' as a subroutine
iptables -A INPUT -p tcp ... -j DROP   # continue processing after 'OTHER' is finished

iptables -A OTHER -p tcp ... -j DROP   # process traffic in a subroutine
iptables -A OTHER -p tcp ... -g OTHER2 # continue processing in OTHER2
iptables -A OTHER -p tcp ... -j DROP
# after falling off the end of OTHER, an implicit RETURN back to INPUT

iptables -A OTHER2 -p tcp ... -j DROP # continue processing in grand-child chain
iptables -A OTHER2 -p tcp ... -j DROP
# after falling off the end of OTHER2, an implicit RETURN back to
# INPUT (*two* call frames)
```

TC filters also have a 'goto', but no 'jump', and no maintenance of
call frames. To represent the call graph of a set of IPTABLES chains
in TC, we need to first unroll all of the chain references. This
results in a flattened set of rules (all residing in a single
chain). Some examples are shown in an appendix.

Luckily, TC filters implement a 'skip' action that allows for relative
jumps within a chain, making this unrolling action (relatively)
concise. The drawback of unrolling is that the unrolled set of rules
is longer than the original, and this may exhaust the hardware
resources of the device.

### Interface slicing

IPTABLES rules include an interface discriminator, so that rules can
be applied to specific input or output interfaces (or groups of
interfaces).

```
iptables -A INPUT -i eth0 -p tcp ... -j DROP    # match on eth0 only
iptables -A INPUT -i eth+ -p tcp ... -j DROP    # match on eth0 or eth1
iptables -A INPUT -p tcp ... -j DROP            # match on any interface
```

This does not line up with the way TC works. TC filters are explicitly
attached to a qdisc instance, which is attached to a specific
interface (or group of interfaces via a "filter block"). To address
this we need to perform an interface-by-interface slicing of the
candidate rules, so that each ingress switch interface contains only
the rules associated with that interface (or interface group).

### Interface Scoreboarding

A sliced IPTABLES rule set wastes too many hardware resources on a
switchdev system, since each interface may contain a copy of the same
rules as applied to an adjacent interface. Scoreboarding, attempts to
find commonality horizontally, by identifying individual rules that
have common sets of interfaces. This only enhances compression of the
common sets of interfaces end up spanning _all interfaces_ in a
shared block, in which case a single rule can be substituted that does
not specify an interface. For instance, let’s say we have a a 48-port
switch (swp1..48) with a single management interface, eth0. If we have
a set of rules like this:

```
iptables -A FORWARD -i swp1 -p tcp -s 10.0.0.1 -j ACCEPT
iptables -A FORWARD -i swp2 -p tcp -s 10.0.0.1 -j ACCEPT
... repeat for all front-panel ports ...
iptables -A FORWARD -i swp48 -p tcp -s 10.0.0.1 -j ACCEPT
```

If we have a single shared block of rules that covers swp1..swp48 (but
not eth0) then we can express this as

```
iptables -A FORWARD -p tcp -s 10.0.0.1 -j ACCEPT
```

Any rule specified as -i swp+ falls into this category also. TC does
not support interface wildcarding, so specifiers like swp+ are
internally expanded to cover each constituent interface as above.
Scoreboarding works in practice only if the _majority_ of rules
cover _all_ of the interfaces in the shared block. In the example
above, if we included eth0 in the shared block we would not be able
compress the rules at all. In general, the algorithm behaves
pathologically badly if there are even a few rules in the shared block
that cover _almost all_ of the interfaces. In TC, ports cannot
belong to more than one shared block, so this is an all-or-none
decision.  If we assume that the interfaces on a device are
partitioned by functionality (downstream ports, upstream ports,
management ports) there should exist a partition of shared blocks that
achieves good results via scoreboarding. The drawback is that this
partitioning is hard to determine _a priori//. This is equivalent to
a bin-packing type problem, and is likely NP-hard.

## Rule Generation In TC

Once the IPTABLES rules have been unrolled and score-boarded, the
translation is relatively straightforward. In the appendix we give a
table that has most of TC equivalents for IPTABLES packet matching
fields. For ACL rules that are applied on a vlan interface the rules
will have ether type 802.1q match in it along with the IP packet
match.

**NOTE** that it's important to point out that this section is titled,
"Ingress rule generation", and not simply "rule generation". TC itself
has architectural limitations with regards to how interfaces are
matched. The short answer is

1. ACLs must be mapped to an ingress interface
1. TC ingress rules serve triple-duty for input and forwarding
   decisions
1. Egress interface matching is not supported (though destination
   packet headers in general are supported)

These limitations are spelled out further in the appendix.

## Hardware Offloading IPTABLES Entries - Atomic rule update

Orderly migration from one set of IPTABLES rules to another is fairly
simple. The existing rule set can be saved off with 'iptables-save',
and a new rule set can be loaded with 'iptables-restore'. Internally,
the IPTABLES API ensures that the new rules loaded with
iptables-restore are applied atomically, so that no traffic is leaked
(as would happen if an operator manually deleted/inserted the two rule
sets).

We need to backfill this feature for TC, since there is no 'tc-save'
or 'tc-load'/'tc-restore'.

We have two competing solutions for this, choosing between them
requires some experimentation on our part:

1. replace the rules using an overlay algorithm
   both the 'new' and 'old' rule sets are added end-to-end, then the
   'old' rule set is decommissioned in a specific way to avoid traffic
   leakage
1. replace the rules using TC filter blocks
   The same mechanism that allows multiple interfaces to share the
   same set of rules can be used to define a "hot spare" set of rules
   that can be swapped in a with a single command

We are leaning towards option (2) because it is simpler, but we need
to verify in practice.

(% style="background-color:#f1c40f" %)[update] we are using option 2 with filter blocks.

## Integration with boot scripts/ZTP

Assuming that the ZTP script is just a script (a sequence of
less-specific to more-specific ACL rules) we need to insert the TC
translation/phandover at the appropriate point.

1. At boot time, the device has some sort of default behavior ("allow
   all" or "drop all")
1. When the ZTP script runs and builds up an IPTABLES rule set, the
   switchdev device is still implementing the policy in (1), since the
   device is forwarding in hardware while the IPTABLES rules are only
   implemented in the kernel -- effectively, just for the CPU-bound
   traffic
1. When the IPTABLES configuration is complete, we need to translate
   the TC actions and export them to hardware offload, as a sort of
   'commit' action. This would be invoked automatically as part of the
   ZTP lifecycle.

If we are concerned about traffic leakage during the time between (2)
and (3) we may want to adjust the default policy in (1) to drop
traffic.

(% style="background-color:#f1c40f" %)[update] A new service named IhmNetProdTcPersist.service is created in the ztp process that will be running before network online target to install all the acl rules in both iptables and tc flower. refer the [man](https://w.amazon.com/bin/view/IHM/NetworkEngineering/projects/DENT/TcPersistence/ManPage/) page for the usage of the tools and service 

## Support for interactive rule maintenance

The IPTABLES CLI has rich support for editing rule sets in place,
allowing for rules to be inserted or deleted at specific spots in a
chain.

**This does not carry over to TC**, so we will provide tooling to enable this use case.

- On a switchdev system, manipulating a single IPTABLES rule is for
  the most part a no-op, since the majority of the firewall behavior
  is being implemented in hardware via TC. That is, the
  kernel-resident IPTABLES rule is successfully updated, but will not
  touch any traffic.
- The operator will need to be provided with a 'commit' tool (as in
  the previous section) to re-export the IPTABLES rules out to
  hardware. This will basically (1) save the existing IPTABLES rules
  as the stand, (2) translate them to TC filters, (3) import them
  atomically to the switchdev driver. 

## Dropped packet logging

This is a big red flag for TC. By default, TC does send dropped
packets to the CPU, since that is not really hardware offload. The
default TC feature set does not have any good alternatives ('mirred'
etc. are not ideal) but we are working with our vendors to make sure
this IPTABLES feature not forgotten. The proposed solution (in
progress) is to have a custom DROP action that also punts the packet
to the CPU so that IPTABLES can properly DROP and log it.

(% style="background-color:#f1c40f" %)[update]  The
IhmNetProdTcPersist service uses the option in tc-flower-load program
to create default mirror and copy to cpu at 1Kbps for all the rules
that have drop action. The packet that gets dropped in the ASIC (tc
subsytem) shows up in the INPUT chain of the iptables in the
kernel. Hence we need to replicate the LOG ACL rule in the iptables
INPUT config.

# Appendix A: IPTABLES chains vs TC chains

The translation tools (and the observant operator) should be aware of
the semantic differences between IPTABLES chains and TC qdisc and
chains.

IPTABLES filter chains are

- INPUT (CPU-bound traffic)
- OUTPUT (CPU-generated traffic)
- FORWARD (routed traffic that does not touch the CPU)

The IPTABLES mangle chains are mapped similarly.

TC has two packet paths: ingress and egress.

The ingress path corresponds to the superset of the IPTABLES INPUT and
FORWARD chains. The ingress path (and its default 'clsact' qdisc) sees
all routed traffic, as well as all CPU-bound traffic.

The egress path corresponds to the superset of the IPTABLES OUTPUT and
FORWARD chains, meaning it sees CPU-generated as well as routed
traffic. Due to architectural limitations, though, we cannot use the
egress path with hardware offload.

When our tool is translating IPTABLES rules, it needs to keep these
differences in mind. This is spelled out in more detail in the "Design
Rules" appendix. More specifically:

- (% style="background-color:#f1c40f" %)we will translate just the FORWARD chain
- DROP rules in the INPUT and OUTPUT chains will function as normal,
  since CPU traffic is still handled by the existing iPTABLES rules
- (% style="background-color:#f1c40f" %)overly-restrictive FORWARD
  rules will need to be relaxed so that TC does not drop CPU
  traffic. Unfortunately this is not something we can do
  algorithmically.

Let's present some examples to show how this can be managed.

### Example 1: Traffic that is exclusive to the CPU

Let’s say we have a management protocol on port 4242 that is destined
for the CPU. In our network, we expect local devices to communicate
with the switch on this port, but we do not want it to be routed to
the internet.  Using IPTABLES, we would express this by (1) allowing
port 4242 in the INPUT chain, and (2) dropping port 4242 on the
FORWARD chain

```
iptables -t filter -A INPUT -i swp1 -p tcp -m tcp --dport 4242 -j ACCEPT
iptables -t filter -A FORWARD -i swp1 -p tcp -m tcp --dport 4242 -j DROP
```

If we translate just the FORWARD chain for TC and ignore the INPUT
chain, we will drop this protocol and it will never reach the CPU. To
make this work correctly with TC, we need to relax the FORWARD rule to
allow that protocol on local subnets. We do not need to adjust the
INPUT rule, since when TC allows the packet and sends it to the CPU,
the INPUT chain is still in place and it will do no harm. The fix
would look something like

```
iptables -t filter -A INPUT -i swp1 -p tcp -m tcp --dport 4242 -j ACCEPT
iptables -t filter -A FORWARD -i swp1 -p tcp -m tcp --dport 4242 --destination 10.0.0.0/8 -j ACCEPT
iptables -t filter -A FORWARD -i swp1 -p tcp -m tcp --dport 4242 -j DROP
```

In the above example, we assume that the local subnet is
10.0.0.0/8. We could also use a /32 route to specify just the switch
in question.

### Example 2: CPU generated traffic

Let’s say our switch is generating syslog traffic to a remote server,
but we want to disallow other hosts on the network from remote
logging. In a normal IPTABLES setup, we would specify something like

```
iptables -t filter -A OUTPUT -p udp -m udp --destination-port 514 -j ACCEPT
iptables -t filter -A FORWARD -p udp -m udp --destination-port 514 -j DROP
```

If we translate this to TC and ignore the OUTPUT chain, we will be
blocking syslog traffic. For TC translation to work, we would need to
adjust the FORWARD rule (again, the OUTPUT rule is unchanged):

```
iptables -t filter -A OUTPUT -p udp -m udp --destination-port 514 -j ACCEPT
iptables -t filter -A FORWARD -p udp -m udp --destination-port 514 --source 10.0.0.0/8 -j ACCEPT
iptables -t filter -A FORWARD -p udp -m udp --destination-port 514 -j DROP
```

Here we would need to have an explicit ACCEPT for local syslog sources
(possibly just a /32 for the switch itself).

### Example 3: Default policy mismatch

Special care should also be taken if the INPUT or OUTPUT chains have a
different policy (default-action) from the FORWARD chain.

- **INPUT chain ACCEPTs but FORWARD chain DROPs**
  Here, the FORWARD rules (and by extension, the TC rules) are likely
  more restrictive than the INPUT rules for CPU-bound traffic. There
  is a risk of TC dropping local packets before IPTABLES sees them.
  Each ACCEPT rule in the INPUT chain would need to have an
  overlapping ACCEPT rule in the FORWARD chain (with an appropriate
  local network specifier) prior to the default DROP.
- **INPUT chain DROPs but FORWARD chain ACCEPTs**
  Here, we likely have a less restrictive FORWARD policy than what is
  allowed up to the CPU. We won't drop CPU traffic by mistake, but we
  may route it accidentally.
  Each DROP rule in the INPUT chain would need to have an overlapping
  DROP rule in the FORWARD chain (with an appropriate local network
  specifier).
- **OUTPUT chain ACCEPTs but FORWARD chain DROPs**
  Here we are likely less restrictive with CPU-generated traffic than
  we are with routed traffic. This should not be a problem, since the
  TC ingress filters (based on the FORWARD rules) never see the
  CPU-generated traffic on the OUTPUT chain.
- **OUTPUT chain DROPs?**
  This is nonsensical, since it assumes that CPU-generated traffic is
  untrusted. As per above, the OUPUT traffic is non-overlapping with
  the FORWARD traffic.

# Appendix B: IPTABLES unrolling example

Here we show some examples of what IPTABLES chain unrolling looks
like. To implement this, we rely on a TC feature that allows us to
skip foward a fixed number of rules, so we can implement a relative
'goto' within the unrolled chain. Therefore these examples are in a
sort of pseudo-IPTABLES syntax (we are using iptables-save format for
brevity).

This is a simple 'jump' example. There are two chains (INPUT and
OTHER). Halfway into the INPUT chain, we jump to the OTHER chain. At
the end of the OTHER chain, there is an implicit RETURN to the saved
location in the INPUT chain.

```
# original input

*filter
:INPUT ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OTHER - [0:0]

-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #1' -j ACCEPT
-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #2' -j ACCEPT

-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #3' -j OTHER   # halfway through, invoke OTHER as a subroutine

-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #4' -j ACCEPT
-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #5' -j ACCEPT

-A OTHER -i dummy0 -p tcp -m comment --comment 'OTHER #1' -j ACCEPT
-A OTHER -i dummy0 -p tcp -m comment --comment 'OTHER #2' -j ACCEPT
# after falling off the end of OTHER, we do an implicit RETURN to our saved location in INPUT

COMMIT

# unrolled version

*filter
:INPUT ACCEPT [0:0]

-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #1' -j ACCEPT
-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #2' -j ACCEPT

-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #3' -j SKIP --skip-rules 1
# original jump test skips ahead one rule to the start of the unrolled OTHER chain

-A INPUT -i dummy0 -m comment --comment 'INPUT #3 (INPUT --> OTHER false branch)' -j SKIP --skip-rules 2
# insert a new 'false' branch that skips past OTHER
# to continue processing within INPUT

# OTHER chain is unrolled in place
-A INPUT -i dummy0 -p tcp -m comment --comment 'OTHER #1' -j ACCEPT
-A INPUT -i dummy0 -p tcp -m comment --comment 'OTHER #2' -j ACCEPT

# INPUT chain continues here
-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #4' -j ACCEPT
-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #5' -j ACCEPT

COMMIT
```

If we use a 'goto' instead of a 'jump', IPTABLES does not save the
return point. This means that if there eventually is a RETURN, it pops
up one more frame above the 'goto'. At the top-level (INPUT, OUTPUT,
FORWARD) this means, jump to the end of the rules, or invoke the
default chain policy.

```
# original input

*filter
:INPUT ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OTHER - [0:0]

-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #1' -j ACCEPT
-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #2' -j ACCEPT

-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #3' -g OTHER
# mid-way through INPUT, jump to GOTO but do not save our return position

-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #4' -j ACCEPT
-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #5' -j ACCEPT

-A OTHER -i dummy0 -p tcp -m comment --comment 'OTHER #1' -j ACCEPT
-A OTHER -i dummy0 -p tcp -m comment --comment 'OTHER #2' -j ACCEPT
# implicit RETURN from goto pops back up to the 'parent' of INPUT,
# which is effectively, the default policy for INPUT

COMMIT

# unrolled input

*filter
:INPUT ACCEPT [0:0]

-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #1' -j ACCEPT
-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #2' -j ACCEPT

-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #3' -g SKIP --skip-rules 1
# original (true) branch skips ahead one step to the unrolled copy of OTHER

-A INPUT -i dummy0 -m comment --comment 'INPUT #3 (INPUT --> OTHER false branch)' -g SKIP --skip-rules 3
# inserted (false) branch skips ahead to the next rule in INPUT

# OUTPUT chain is unrolled in place
-A INPUT -i dummy0 -p tcp -m comment --comment 'OTHER #1' -j ACCEPT
-A INPUT -i dummy0 -p tcp -m comment --comment 'OTHER #2' -j ACCEPT

-A INPUT -m comment --comment 'INPUT --> OTHER tail rule -- return 1 frame(s)' -j SKIP --skip-rules 2
# at the end if OUTPUT, we don't return to INPUT, but rather,
# the parent of INPUT (or whatever lies beyond it, which triggers the default DROP/ACCEPT policy)

-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #4' -j ACCEPT
-A INPUT -i dummy0 -p tcp -m comment --comment 'INPUT #5' -j ACCEPT

COMMIT
```

# Appendix C: IPTABLES and TC flower filter correspondence

Here is a partial mapping of IPTABLES packet match fields, and their
correspondence to TC filters ('flower' or 'u32').

| IPTABLES module | IPTABLES parameter | TC filter | TC filter parameter | Notes |
|                 | --protocol         | flower    | ip\_proto           |       |
|                 | --source           | flower    | src\_ip             |       |
|                 | --destination      | flower    | dst\_ip             | 
|                 | --in-interface     | flower    | indev               | Forwarding in general is not supported |
|                 | --out-interface    |           | N/A                 | |
|                 | --fragment         | flower    | ip\_flags           | |
| conntrack       | --ctstate          |           | N/A                 | TC can set conntrack state but not query it |
| icmp            | --icmp-type        | flower    | type                | |
| mac             | --mac-source       | flower    | src\_mac            | |
| state           | --state            |           | N/A                 | TC can set conntrack state but not query it |
| tcp             | --source-port      | flower    | src\_port           | |
| tcp             | --destination-port | flower    | dst\_port           | |
| tcp             | --tcp-flags        | flower    | tcp\_flags          | |
| u32             |                    | u32       |                     | |
| udp             | --source-port      | flower    | src\_port           | |
| udp             | --destination-port | flower    | dst\_port           | |

# Appendix E: Design rules

We will spell this out to network engineers, and where possible,
enforce them in our translation layer between IPTABLES and TC:

- **No egress ACLs.**
  In IPTABLES this corresponds to the OUTPUT chain, and filters
  CPU-generated traffic. TC has poor support for filtering on egress
  interfaces. We will leave IPTABLES OUTPUT rules in place, and they
  will still work as expected.
- **No interface-based forward ACLs.**
  Forwarding rules are supported, as long as they filter solely on
  packet headers. Filtering based on egress interfaces is not
  supported, as specified above.
  The TC translation tool wlll identify ACLs that specify an ingress
  interface and slice them appropriately so that each ingress
  interface gets its appropriate subset of the ACLs. Any space savings
  from using interface name patterns will be lost.
- **VLAN filters.**
  TC can identify packets that are VLAN-tagged, and can filter based
  on VLAN ID, but the filters still need to be attached to specific
  ingress ports.
  This means, VLAN rules need to be additionally broken down by member
  port.
- **Overly-restrictive FORWARD rules.**
  The switchdev hardware will apply TC rules equivalent to the
  IPTABLES FORWARD chain to _all_ traffic, including traffic that
  would otherwise be handled by the INPUT or OUTPUT chains. The
  general guidance is to relax the FORWARD rules to allow all of the
  INPUT and OUTPUT traffic, assuming that the CPU itself will
  separately apply those IPTABLES rules.
- **User-defined TC ingress filters.**
  While translating IPTABLES rules to TC filters, we will delete any
  existing ingress filters.

# Appendix F: More Background

Linux network infrastructure devices (switches and servers) generally
use IPTABLES for firewall and policer configuration. There are several
projects ongoing in the Linux community to replace IPTABLES with a
more modern and/or maintainable alternative, including nftables and
TC. IPTABLES itself is fairly well understood by the network
engineering community, and most alternatives are expressed in terms of
how they relate to IPTABLES.

In parallel, there are a series of industry efforts ongoing to expose
features of commodity switching ASICs seamlessly to the Linux kernel,
so that a white box/ODM switch can run a vanilla Linux kernel without
the need for an NDA or proprietary driver (and associated
license). This is achieved using the Linux switchdev driver.

Switchdev itself exposes the front-panel ports of a top-of-rack switch
as normal Linux network devices, so ideally, standard Linux network
implementations work out of the box. Routing and firewalls/policers
are implemented in hardware without CPU involvement. The firewall and
policer mechanism that switchdev uses is based on TC rather than
IPTABLES, so some amount of education/tooling is required to onboard
these devices.

Both IPTABLES and TC have CLI interfaces to incrementally build rule
sets, and both them can be scripted so that rules can be updated en
masse. By default, though, TC lacks a persistency mechanism (the
ability to save a rule set and load it later) which hinders
interactive work flows. It also lacks an atomic update mechanism like
`iptables-restore`, meaning that loading a saved rule set potentially
leaks traffic during the update. Both of these shortfalls need to be
addressed before TC is a viable replacement here for IPTABLES.

<!-- Local variables: -->
<!-- End: -->
