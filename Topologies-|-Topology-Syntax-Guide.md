A Topology is the simulate-able structure in ns3-lxc. Topologies encompass Nodes, Links, Applications, Commands, and sub-topologies (topologies used within the topology). It is highly recommended to look at the [Topology Writing Tutorial](https://github.com/buzz66boy/ns3-lxc/wiki/Topology-Writing) to get a grasp on how Topologies are written. Below are the technical details with a few examples.

## Supported Flags (examples below)
- [include[s]](https://github.com/buzz66boy/ns3-lxc/wiki/Include-%7C-Topology-Syntax-Guide): include other files (omitting .yaml extension)
- [time](https://github.com/buzz66boy/ns3-lxc/wiki/Time-%7C-Topology-Syntax-Guide): specify run time in seconds
- [node[s]](https://github.com/buzz66boy/ns3-lxc/wiki/Nodes-%7C-Topology-Syntax-Guide): list of nodes to create
- [link[s]](https://github.com/buzz66boy/ns3-lxc/wiki/Links-%7C-Topology-Syntax-Guide): list of links to connect interfaces to
- [topology (or topologies), referred to as sub topologies](https://github.com/buzz66boy/ns3-lxc/wiki/Sub-Topologies-%7C-Topology-Syntax-Guide): list of sub topologies to create
- [position[s]](https://github.com/buzz66boy/ns3-lxc/wiki/Positions-%7C-Topology-Syntax-Guide): static position or list of time based positions
- [rotation](https://github.com/buzz66boy/ns3-lxc/wiki/Rotation-%7C-Topology-Syntax-Guide): rotate (in degrees counter-clockwise) the nodes and sub topologies within the topology
- [application[s]](https://github.com/buzz66boy/ns3-lxc/wiki/Applications-%7C-Topology-Syntax-Guide): List of applications to install/run on nodes, can also be declared in node declaration
- [command[s]](https://github.com/buzz66boy/ns3-lxc/wiki/Commands-%7C-Topology-Syntax-Guide): list of commands to run on nodes, mapped to an application if associated with one, can also be declared in node declaration
- [ifacesProvided](https://github.com/buzz66boy/ns3-lxc/wiki/ifacesProvided-%7C-Topology-Syntax-Guide): variable name declaration/association list of interfaces not connected to a link
- [ifacesAccepted](https://github.com/buzz66boy/ns3-lxc/wiki/ifacesAccepted-&-acceptIfaces-%7C-Topology-Syntax-Guide): variable name declaration/association list of links accepting interfaces
- [acceptIface[s]](https://github.com/buzz66boy/ns3-lxc/wiki/ifacesAccepted-&-acceptIfaces-%7C-Topology-Syntax-Guide): list of ifacesAccepted from sub topologies associated with an interface to connect to

## Basics
One primary topology can be declared per file. For ease of use (especially for includes), the name of the file must be the name of the topology (caps on first letter optional). Example: the SimpleNetwork topology should be in the simpleNetwork.yaml file.

## Examples
Note: More examples can be found in the resources folder of the repository, or the [Topology Writing Guide](https://github.com/buzz66boy/ns3-lxc/wiki/Topology-Writing).

A simple example of a topology:

```yaml simpleTop.yaml
nodes:
  - node1:
      iface: eth0
  - node2:
      iface: eth0
link:
  - connectThem:
      ifaces:
        - node1 eth0 10.0.0.1
        - node2 eth0 10.0.0.2
```

This is a topology using many of the flags:

```yaml ### myTopology.yaml
includes:
  - singleLinkTop # fake topology, using it as a single node (with two eths) connected to a csma link with an iface Accepted

time: 30 #seconds

MyTopology:
  position: 100 0 0
  rotation: 90 #rotates node positions within top
  nodes:
    - myNode:
        iface: eth0
    - 4ethNode:
        ifaces:
          - eth0
          - eth1
          - eth2
          - eth3
  topologies:
    - singleTop:
        offset: 0.0.2.0
        template: SingleLinkTop

  links:
    - csmaLink:
        type: csma
        ifaces:
          - myNode eth0 10.0.0.1
          - 4ethNode eth0 10.0.0.2
    - link2:
        type: csma
        ifaces:
          - 4ethNode eth2 10.0.1.1
          - singleTop extraEth

  acceptIface:
    - singleTop acceptor: 4ethNode eth1 10.0.2.1
  ifacesProvided:
    - 4ethIface: 4ethNode eth3

  
```