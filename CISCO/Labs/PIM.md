## Enable Multicast
In configuration mode, run in every router
```
ip multicast-routing
```

## Enable PIM
Run it in every interface connected to the multicast network
```
interface range g0/2-3
ip pim sparse-mode
```

## Configure the Rendezvous Point
Run thee following command in every router
```
ip pim rp-address <loopback-ip-address-of-rp-router>
```
e.g.
```
ip pim rp-address 2.2.2.2
```

## Show commands
```
show ip mroute
```

```
show ip pim rp mapping
```

```
show ip igmp groups
```

```
mtrace
```

### Multicast routing table
```
show ip mroute
```
