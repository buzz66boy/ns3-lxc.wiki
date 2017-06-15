The time flag can be used to specify the run-time of a simulation. It is supported only in a topology file at the base level (not after the topology name if one is specified, same as an includes).

## Example

```yaml ### simpleTop.yaml
time: 60

SimpleTop:
  node:
    - node1:
        iface: eth0
```