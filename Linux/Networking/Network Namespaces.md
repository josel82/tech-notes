# Network Namespaces


## Creating a new network namespace
```bash
ip netns add red
```

## Listing network namespaces
```bash
ip netns
```

**List network interfaces in the host**
```bash
ip link
```

## Running commands inside a particular namespace

```bash
ip netns exec red ip link
```
or 
```bash
ip -n red link
```

```bash
ip netns exec red arp
```

```bash
ip netns exec red route
```

## Connecting two network namespaces with a virtual ethernet pair
1. Create the virtual ethernet pair
```bash
ip link add veth-red type veth peer name veth blue
```

2. Attach each interface to the appropriate namespace
```bash
ip link set veth-red netns red
```

```bash
ip link set veth-blue netns blue
```

3. Assign IP addresses to each interface
```bash
ip -n red addr add 192.168.15.1/24 dev veth-red
```

```bash
ip -n blue addr add 192.168.15.2/24 dev veth-blue
```

4. Bring the interfaces up
```bash
ip -n red link set veth-red up
```

```bash
ip -n blue link set veth-blue up
```

5. Check the connection 
```bash
ip netns exec red ping 192.168.15.2
```

```bash
ip netns exec red arp
```

```bash
ip netns exec blue arp
```

6. Clean up
```bash
ip -n red link delete veth-red
```

## Creating a virtual network
1. Create a virtual switch (Linux Bridge) in the host namespace
```bash
ip link add v-net-0 type bridge
```

2. Bring the interface up
```bash
ip link set dev v-net-0 up
```
From the perspective of the host namespace, this is an interface, but from the perspective of the namespaces, this is a switch they can connect to.

3. Create virtual ethernet pairs to connect namespaces to the virtual switch
```bash
ip link add veth-red type veth peer name veth-red-br
```

```bash
ip link add veth-blue type veth peer name veth-blue-br
```

4. Attach these interfaces to the appropriate namespaces.
```bash
ip link set veth-red netns red
ip link set veth-red-br master v-net-0
```

```bash
ip link set veth-blue netns red
ip link set veth-blue-br master v-net-0
```

5. Assign IP addresses to the interfaces
```bash
ip -n red addr add 192.168.15.1/24 dev veth-red
```

```bash
ip -n blue addr add 192.168.15.2/24 dev veth-blue
```

6. Bring the interfaces up
```bash
ip -n red link set veth-red up
```

```bash
ip -n blue link set veth-blue up
```
These two namespaces can now communicate with each other via the virtual switch.

7. Connect the host to the other namespaces
```bash
ip addr add 192.168.15.5/24 dev v-net-0 
```

You should now be able to ping interfaces in other namespaces
```bash
ping 192.168.15.1
```

## Connecting namespaces to other networks

Lets assume we want to ping PC2, with is in the host's network from the `red` namespace:
- Host IP: 192.168.0.10
- PC2: 192.168.0.11
Currently that won't be possible because that device in unreachable from v-net-0. Since the host has a physical interface in the same network as PC2, red could use the host as a gateway for this destination.
```bash
ip netns exec red ip route add 192.168.0.0/24 via 192.168.15.5
```

Now, remember that PC2 is not aware of `v-net-0` and it doesn't know how to send the ICMP reply messages back. For pings to work, we would need to set up a NAT in the host interface with `iptables`
```bash
iptables -t nat -A POSTTROUTING -s 192.168.15.0/24 -j MASCARADE
```

### Default gateway

Lets assume now we want to connect the blue namespace to the internet. We can do so by using the host as the default gateway for the blue namespace.
```bash
ip netns exec blue ip route add default via 192.168.15.5
```

### Port forwarding

In the case we want to expose a service from a namespace to an outside network, we can achieve this setting up a port forwarding rule in the host with `iptables`

```bash
iptables -t nat -A PREROUTING --dport 80 --to-destitantion 192.168.15.2:80 -j DNAT
```
The rule above will forward packets received in the host at port 80 to the blue namespace

List `iptables` NAT rules
```bash
iptables -nvL -t nat
```