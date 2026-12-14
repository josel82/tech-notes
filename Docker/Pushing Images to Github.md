# Standard Operating Procedure: Multi-Arch Docker Build & Push to GHCR

## 1. Prerequisites & Authentication

### Authenticate with GitHub Container Registry

GHCR requires a GitHub **Personal Access Token (PAT)** with `write:packages` and `read:packages` permissions rather than your account password.

1. Log in to the registry via your terminal:
```bash
docker login ghcr.io
```
2. Enter your GitHub **username** when prompted.
3. Paste your **PAT** when prompted for the password.

## 2. Setting Up the Multi-Architecture Builder

The default Docker engine driver does not support building multi-platform images (e.g., `linux/amd64` and `linux/arm64`) concurrently. You must use a container-backed BuildKit builder instance.

1. Create and start a containerized builder:
```bash
docker buildx create --name multi-builder --driver docker-container --use
```
2. Inspect and bootstrap the builder:
```bash
docker buildx inspect --bootstrap
```

## 3. Building and Pushing the Image

Run the `buildx` command specifying your target architectures, your remote image naming structure (following semantic versioning conventions), and the `--push` flag.
```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  --no-cache \
  -t ghcr.io/YOUR_GITHUB_USERNAME/REPOSITORY_NAME:v1.0.0 \
  --push .
```

## 4. Troubleshooting Guide & Common Pitfalls

### Issue A: Credential Store / GPG Errors (`exit status 2: gpg: decryption failed`)

- **Symptom:** BuildKit throws credential lookup errors when attempting to push because it runs in a background container sandbox without a live TTY to prompt for GPG passphrases.
    
- **Resolution:**
    
    Ensure Docker is not enforcing a headless GPG-backed credential helper (`pass`) for background build daemons. If necessary, allow standard credential tracking or log in cleanly outside of encrypted store automation.
    

### Issue B: Multi-Platform Error on Default Driver (`Multi-platform build is not supported for the docker driver`)

- **Symptom:** Running a multi-arch build results in an error stating the default driver cannot handle multiple platforms.
    
- **Resolution:** Ensure you are using the `docker-container` driver (Step 2) rather than falling back to the local docker daemon context.
    

### Issue C: BuildKit Sandbox Failure (`can't mask dir "/proc/acpi": invalid argument`)

- **Symptom:** The build crashes during early container steps with a `runc run failed` error regarding `/proc/acpi`.
    
- **Root Cause:** A version incompatibility between newer `runc` masking features and older Linux host kernels (such as Ubuntu's default 5.4 kernel running inside virtual machines).
    
- **Resolution:** Upgrade your host kernel to a newer Hardware Enablement (HWE) release:
 ```bash
sudo apt update && sudo apt install --install-recommends linux-generic-hwe-20.04
sudo reboot
```