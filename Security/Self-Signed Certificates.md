
### What You Will Need

- **OpenSSL**: Installed on the machine where you will generate the certificates (e.g., your master node or a Linux workstation).
- **A domain or hostname**: You should decide on the fully qualified domain name (FQDN) you'll use to access Pi-hole (e.g., `pihole.yourdomain.com`). This is critical for the certificate to be trusted without warnings
### Step 1: Generate a Local Certificate Authority (CA)

1. Create a private key for your CA:

```bash
openssl genrsa -out myCA.key 2048
```

2. Generate the root CA certificate. You will be prompted for details. The "Common Name" is important; you can use something like "My Home CA".

```bash
openssl req -x509 -new -nodes -key myCA.key -sha256 -days 3650 -out myCA.crt
```

### Step 2: Generate a Certificate

1. Create a private key for the Pi-hole certificate:

```bash
openssl genrsa -out pihole.key 2048
```

2. Create a Certificate Signing Request (CSR). When prompted for "Common Name", enter the **exact FQDN** you will use to access the Pi-hole WebUI (e.g., `pihole.yourdomain.com`)[](https://docs.pi-hole.net/api/tls/?h=cert#firefox-tested-with-firefox-1210#1)[](https://discourse.pi-hole.net/t/use-own-mkcert-certificate/79655#main-container).
```bash
openssl req -new -key pihole.key -out pihole.csr
```

3. Create a configuration file (e.g. `pihole.ext`) to add the Subject Alternative Name (SAN). This is **essential** for modern browsers to trust the certificate, especially if you access it via IP address or a non-primary domain Replace the `DNS.1` and `IP.1` values with your own.

```plaintext
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names
[alt_names]
DNS.1 = pihole.yourdomain.com
DNS.2 = pi.hole
IP.1 = 192.168.0.130
```

4. Sign the certificate with your CA:
```bash
openssl x509 -req -in pihole.csr -CA myCA.crt -CAkey myCA.key -CAcreateserial -out pihole.crt -days 365 -sha256 -extfile pihole.ext
```

### Step 3: Combine Certificates 

Some apps require a single PEM file containing the **private key, the server certificate, and the CA certificate** in that specific order.

Create this combined file:
```bash
cat pihole.key pihole.crt myCA.crt > tls.pem
```
### Step 5: Trust Your CA on Client Devices

For the certificate to be seen as valid, you must install your root CA certificate (`myCA.crt`) on every device that will access the WebUI. This is a one-time setup.

- **Firefox**: Go to Settings > Privacy & Security > View Certificates > Authorities > Import[](https://docs.pi-hole.net/api/tls/?h=cert#firefox-tested-with-firefox-1210#1).
- **Chrome/Edge**: Go to Settings > Privacy and Security > Security > Manage Certificates > Authorities > Import.
- **macOS**: Open Keychain Access, drag the `myCA.crt` into the "System" keychain, and set its trust to "Always Trust". or from the terminal:
```bash
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain /path/to/myCA.crt
```

- **Windows**: Double-click the `.crt` file and install it to the "Trusted Root Certification Authorities" store.
- **Linux**: Copy the `.crt` file to `/usr/local/share/ca-certificates/` and run `sudo update-ca-certificates`.

### Install your CA certificate on Android

You want to install **`CA.crt`**, not `hass.crt` and not `fullchain.pem`.

On the Android device, transfer `CA.crt` to the phone. You can use USB, email/file transfer, cloud storage, etc.

Then, depending on your Android manufacturer/version, go roughly to:

**Settings → Security & privacy → More security settings → Encryption & credentials → Install a certificate → CA certificate**

The exact menu names vary by Android version/manufacturer.

Select `CA.crt` and confirm the warning about trusting certificates.

Home Assistant's Android documentation specifically recommends importing the certificate into Android's **Trusted Certificates** when using a self-signed certificate.