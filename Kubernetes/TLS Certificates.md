# TLS Certificates


## Generating a TLS key
```bash
openssl genrsa -out bob.key 2048
```

## Generation a certificate signing request CSR
```bash
openssl req -new -key bob.key -subj "/CN=bob" -out bob.csr
```


## Decoding a TLS certificate
Example (kubeadmin)
```bash
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout
```

## Encoding certificate signing request in base64
```bash
cat test.csr | base64 -w 0
```
This command will encode the certificate in base64 and output it in one line

## Kubernetes commands
### List certificate request
```bash
kubectl get csr
```

### Create a CertificateSigningRequest
```bash
kubectl create -f mycsr.yaml
```

### Approve requests
```bash
kubectl certificate approve bob
```

### Read the signed certificate
```bash
kubectl get csr bob -o yaml | less
```


## Manifests
### CertificateSigningRequest
```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: bob
spec:
  request: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURSBSRVFVRVNULS0tLS0KTUlJQ1ZEQ0NBVHdDQVFBd0R6RU5NQXNHQTFVRUF3d0VkR1Z6ZERDQ0FTSXdEUVlKS29aSWh2Y05BUUVCQlFBRApnZ0VQQURDQ0FRb0NnZ0VCQUo2N0lGMG9zVlBHVFcwNENDK0w5cUdiWERadjdkTXpHTyt1TjkvOWdBcWJHaDdlCmEyNGVocTRqUGZqZG1PeTU3U1k3OEVMRFF5KzlDNytvZlc2WDJRaU92cFZpWXVRL3NDemF1NmkxY2gyYTNSak0KVTIrSlRSdjNyUFNPT0NrS3hsK1NWWkJJbjQ2Um1XckVBVklUSG01WlJwb0VpZ1o3alc2WVF6RzNXcUkwZk9xNQp2Smo3czN3ZzMvSHlrNkFnTytQTzJuR0t4UTZnYjV5ME82Q0VLVEdYKysvbmFDb0xZTmdFMG1TQityKzJIMEJxCmwrK2hEUis5cmw2czIyNTFyYUsyK1dhSG5Pc01VdjdJWldURlFaOTFCdCtDVENla0p1a3o5bk55b0FEUS9JVmEKT2RWOVl1R3BNaUhJYjNWZEpGZ2xWeGd6a0hqN1VVYWpMRGxtbG04Q0F3RUFBYUFBTUEwR0NTcUdTSWIzRFFFQgpDd1VBQTRJQkFRQkZIazB0NWFSb010YzFKVEFITDlwN3I5NVdzZndKeXhrTFJqM0pIa0RHNWVIaFdKQmpSQUxECmo3emR3b255V3VjNWFZSTdTME1JYUlVeC9NdjhEK1I5b0NPR3dxYjhZcnVmM0JlbEhnWE1JYTNoUnhNSXh0bVQKSFVtQmdXTWxSaVc5MzRqVzl5ZGU2T2o5OEI5T2QyaEFKRTZnS2o4eXJCbFdKNUl2dDlLaFlQSTVYeFZrRXhtNwpNd3Q0NEtwT1RPQmV2SDJNOHVQWmF5TzRYbkFzODhOWDV6MXBoSXR6Y3BsQXlVVlEyamZUc0ZDdDNTSURGd3RPCkprMUt5U2t4YXFvaDM3WVF1cm1FUUxwWGlYbG9IczR3Qzk4NFV6ZC9iRWFVTWlzRS9RM3I0eFVuaW84WTQ0ZXMKSGxPSUZVd3c2VWxqc2t0SllYald4Sk9zSDBjVFFOVDIKLS0tLS1FTkQgQ0VSVElGSUNBVEUgUkVRVUVTVC0tLS0tCg==
  signerName: kubernetes.io/kube-apiserver-client
  usages:
  - client auth
```


## Accessing the KubeAPI with curl
### Print the API version
```bash
curl https://127.0.0.1:6443/version --key homelab/client-admin.key --cert homelab/client-admin.crt --cacert homelab/server--ca.crt
```
### List all API groups available
```bash
curl https://127.0.0.1:6443 -k --key client-admin.key --cert client-admin.crt --cacert server--ca.crt
```

### List pods
```bash
curl https://127.0.0.1:6443/api/v1/pods --key homelab/client-admin.key --cert homelab/client-admin.crt --cacert homelab/server--ca.crt
```

### Kubectl proxy
You can run the following command if you don't to pass the certificates and keys everytime
```bash
kubectl proxy
```

you can then  run the curl command and kubectl proxy will use the default credential in the ~/.kube/config file
```bash
http://localhost:8001 -k
```