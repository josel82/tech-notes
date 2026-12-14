# Helm

[Documentation](https://helm.sh/docs)
## How to install
```bash
brew install helm
```
## Commands
### List charts 
Charts installed in all namespaces
```bash
helm ls -A
```

### List repos
It will list all the repos in your cluster.
```bash
helm repo list
```

### Update repos
```bash
helm repo update
```

### Show values
```bash
helm show values repo/release
```
- `release` - name of the helm release.
- `repo` - name of the repository where the helm release lives.

**Useful Tip**
```bash
helm show values repo/release | vim -
```
If you want to see the values file of a running chart
### Upgrading a chart
```bash
helm upgrade -n mynamespace release repo/release --values=values.yaml
```
- `mynamespace` - the name of the namespace where this helm chart is running on.
- `release` - name of the helm release.
- `repo` - name of the repository where the helm release lives.
- `values.yaml` - file containing custom values for this particular chart. Repositories will normally publish a list of default values for reference.
