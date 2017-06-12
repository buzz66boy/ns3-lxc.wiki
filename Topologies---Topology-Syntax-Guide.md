A Topology is the simulate-able structure in ns3-lxc. Topologies encompass Nodes, Links, Applications, Commands, and sub-topologies (topologies used within the topology).

### Supported Flags (examples below)
- node[s]
- link[s]
- topology (or topologies), referred to as sub topologies
- position[s]
- rotation
- application[s]
- command[s]
- ifacesProvided
- ifacesAccepted
- acceptIface[s]

### Basics
One primary topology can be declared per file. For ease of use (especially for includes), the name of the file should be the name of the topology (caps on first letter optional). Example: the SimpleNetwork topology should be in the simpleNetwork.yaml file.