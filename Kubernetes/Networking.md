# Networking

## Handy commands for troubleshooting cluster networking
- `iplink`
- `ip addr add 192.168.1.10/24 dev eth0`
- `ip route add 192.168.1.0/24 via 192.168.2.1`
- `netstat -plnt`
- `ip addr`
- `ip route`
- `arp`
- `route`
- `cat /proc/sys/net/ipv4/ip_forward`

Check the IP range for services
```bash
ps aux | grep kube-apiserver
```

Check IPTables rules created by Kube-Proxy
```bash
ip tables -L -t NAT | grep <service-name>
```

Check Kube-Proxy logs at:
```
cat /var/log/kube-proxy-log
```

## DNS
CoreDNS Corefile
```bash
cat /etc/coredns/Corefile
```


## Ingress
Now, in k8s version **1.20+** we can create an Ingress resource from the imperative way like this:-

**Format** - `kubectl create ingress <ingress-name> --rule="host/path=service:port"`

**Example**:
```bash
kubectl create ingress ingress-test --rule="wear.my-online-store.com/wear*=wear-service:80"
```

Ingress resource definition example:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-app-ingress
  namespace: webapp
  annotations:
    nginx.org/redirect-to-https: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - app.kodekloud.local
    secretName: app-tls
  rules:
  - host: app.kodekloud.local
    http:
      paths:
      - backend:
          service:
            name: web-app
            port:
              number: 80
        path: /
        pathType: Prefix
```