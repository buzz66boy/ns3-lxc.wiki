The time flag can be used to specify the run-time of a simulation. It is supported as an additional flag under the topology name.

Times are not inherited, the time of the simulation to be used will be only in the highest-level topology.

## Example

```yaml ### simpleTop.yaml
SimpleTop:
  time: 60
  node:
    - node1:
        iface: eth0
```