
Overlay filesystem


## Commands

Set up an overlay filesystem. In the host, run:
```bash
mkdir -p raw-container
```
Then create some required directories
```bash
mkdir -p raw-container/{base,upper,work,merged}
```

Download a filesystem. For this example I will download the Alpine minirootfs.
```bash
cd raw-container
wget https://dl-cdn.alpinelinux.org/alpine/latest-stable/releases/aarch64/alpine-minirootfs-3.24.4-aarch64.tar.gz
```
Uncompress and place into the `base` directory
```bash
tar -xvf alpine-minirootfs-3.24.4-aarch64.tar.gz -C base
```
Verify
```bash
tree -L 1 base/
```

Mount the Alpine filesystem as an overlay filesystem you can then use to build a container
(OverlayFS)
```bash
sudo mount -t overlay overlay -o lowerdir=base,upperdir=upper,workdir=work merged
```


Now we are going to create a new process `/bin/sh` and we are going to set the its filesystem to be the overlay filesystem we created and then we are going to isolate it within its own namespaces
```bash
sudo unshare --pid \
  --uts \
  --ipc \
  --net \
  --mount \
  --fork \
  chroot merged /bin/sh
```

```bash
mount -t proc proc /proc
```


Setup memory limit
For this we are going to need the process ID form the perspective of the host. Open up another terminal window and run the following commands:
```bash
export CPID=$(pidof sh | head -n 1)
```
Verify
```bash
echo $CPID
```
Create a `cgroup`
```bash
sudo mkdir -p /sys/fs/cgroup/my-raw-container
sudo bash -c 'echo "100" > /sys/fs/cgroup/my-raw-container/memory.max'
```
Attach the cgroup to the process
```bash
sudo bash -c "echo $CPID > /sys/fs/cgroup/my-raw-container/cgroup.procs"
cat /sys/fs/cgroup/my-raw-container/memory.max
```

Set the network interfaces for the newly created namespace
Create a veth pair
```bash
sudo ip link add veth-host type veth peer name veth-guest
```
Assign `veth-guest` to the newly create network namespace
```bash
sudo ip link set veth-guest netns $CPID
```
Assign an IP address to the host facing interface
```bash
sudo ip addr add 10.0.0.1/24 dev veth-host
sudo ip link set veth-host up
```
Then do the same for the peer interface
```bash
sudo nsenter -t $CPID -n ip addr add 10.0.0.2/24 dev veth-guest
sudo nsenter -t $CPID -n ip link set veth-guest up
```
Bring up the loopback interface
```bash
sudo nsenter -t $CPID -n ip link set lo up
```
Create a default route
```bash
sudo nsenter -t $CPID -n ip route default via 10.0.0.1 
```

Set up NAT for the container
```bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -j MASCARADE
```

Now from inside the container, run:
```bash
echo "nameserver 8.8.8.8 > /etc/resolv.conf"
```