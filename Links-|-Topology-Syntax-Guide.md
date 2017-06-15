Links connect interfaces to eachother, and are the element simulated by ns-3.

## Flags Supported
- iface[s]/interface[s]: list of interfaces being connected with IPs
- ifacesAccepted: list of names to advertise to a higher-level topology that link is accepting an interface (loose end)
- bandwidth: bandwidth of link, used by LinkType (may or may not be supported depending on LinkType)
- latency: latency of link, used by LinkType (may or may not be supported depending on LinkType)
- subnetMask: IPv4 subnet mask (like '255.255.255.0')
- cidr: alternative to subnetMask, specify the subnet mask via a [cidr](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing#CIDR_notation) (just an integer between 0 and 32)
- template: link to inherit attributes from
- type: type of link, used for instantiation via LinkTypeMap
- **User-specified Flags**: any flag not listed above is saved and passed to the NodeType to handle (if it so chooses)


Link types can be added using the LinkTypeMap.