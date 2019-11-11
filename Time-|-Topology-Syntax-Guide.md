The time flag can be used to specify the run-time of a simulation. It is supported only in a topology file at the base level (not after the topology name if one is specified, same as an includes).

Times are not inherited, the time of the simulation to be used will be found in the highest-level topology.

## Example

```yaml ### simpleTop.yaml
SimpleTop:
  time: 60
  node:
    - node1:
        iface: eth0
```