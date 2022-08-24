# Introduction

This is `petunia`, a set of Python scripts to aid in programming TC-flower rules on a Linux networking device. TC (and TC-flower in particular) are the preferred traffic filter/police tools used with switchdev devices.

TC itself is not designed with usability in mind, and its rigid use of numeric filter priorities and handle IDs makes maintenance of large sets of filters unwieldy. TC does not support VLAN interfaces as filter specifiers, meaning filters for VLAN-tagged traffic are especially cumbersome.

In contrast, IPTABLES rulesets are implicitly ordered, and support interactive rule edits and atomic load/save operations. VLAN interfaces are natively supported.

For the subset of TC-flower filters that are supported by hardware switchdev implementations, `petunia` translates equivalent IPTABLES rules (in the well-known `iptables-save` syntax) into a live set of TC filter statements. Logic is included to handle non-physical port specifiers (bridges, VLANs, bonds), and the translator attempts to optimize the resulting TC filter statements for size (filter width/key size as well as as rule count).

To learn more:

- Design and architecture of the
  [toolchain](ToolChain)
- [Man-page](ManPage)
  for the tools that make up `petunia`
