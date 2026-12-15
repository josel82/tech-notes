
## SSH tunnel
The following command creates an SSH tunnel through which we will be able to access a service (e.g. web server) in the remote server. The service runs on port TCP 80 in the remote server and it is mapped to port 8080 in the local workstation.
```bash
ssh -N -L localhost:8080:localhost:80 user@remote-server.com
```

Flags:
- `-N` Do not execute a remote command. This will start the SSH connection without a terminal.
- `-L` \[bind_address:\]port:host:hostport.

## SSH proxy
With this command we can ssh a remote server through a jumpbox/basytion host.
```bash
ssh -A -J user@server1.net user@10.10.1.10
```

Flags:
- `-A` Enables forwarding of connections.
- `-J` Connect to the target host by first making an ssh connection to the jump host described by destination and then establishing a TCP forwarding to the ultimate destination from there.

### Proxied tunnel
This a combination of the two previous techniques. With this command we will be able to tunnel a service running on a remote server which can only be accessed via ssh and through a jumpbox.
```bash
ssh -N user@10.10.1.10 -J user@server1.net -L localhost:8080:localhost:80
```