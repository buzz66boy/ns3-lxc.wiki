Sub Topologies are topologies created/instantiated within a [Topology](https://github.com/buzz66boy/ns3-lxc/wiki/Topologies-%7C-Topology-Syntax-Guide). They appear under the 'topology' or 'topologies' flag in a topology. Sub Topologies can have IP Offsets applied, are positionable, and rotatable. 

## Templating
Usually, sub topologies will inherit attributes from a template topology (declared within another file) via the 'template' tag. If a topology template is used, sub topologies MAY NOT declare nodes, links, ifacesAccepted/Provided, or any of the other typical topology tags. A sub topology inheriting from a template only supports:

### Templated Sub Topology Flags Supported
- position[s]
- rotation
- offset

### Non-Templated Sub Topology Flags Supported
- Same as [normal topology](https://github.com/buzz66boy/ns3-lxc/wiki/Topologies-%7C-Topology-Syntax-Guide)