# Rancher
## Installation
### Linux - Debian
https://docs.rancherdesktop.io/getting-started/installation/#linux

#### Additional setup
##### Install K9s
- Install Homebrew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
- Install K9s with homebrew
```bash
brew install k9s
```

#### Give your user permissions to run the kubectl command
1. Create the `.kube` directory in your home folder:
```bash
mkdir -p ~/.kube
```

2. Copy the k3s configuration file to your local `.kube` directory as `config`:
```bash
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
```

3. Change the ownership of the new config file to your current user:
```bash
sudo chown $(id -u):$(id -g) ~/.kube/config
```

4. Set the correct permissions for the config file:
```bash
chmod 600 ~/.kube/config
```

5. Export the `KUBECONFIG` environment variable to point to your new config file. To make this permanent, add the following line to your `~/.bashrc` or `~/.profile`:
```bash
export KUBECONFIG=~/.kube/config
```

Add the line to your `~/.bashrc` or `~/.profile` file:

```bash
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
```

Then, apply the changes to the current session:

```bash
source ~/.bashrc
```

#### .bashrc configuration  
Add the following lines to your .bashrc file
```bash
#kubectl
alias k='kubectl'

#make kubectl autocompletion work with the alias k
source /etc/bash_completion
source <(kubectl completion bash)
complete -o default -F __start_kubectl k

alias kgp='kubectl get pods' 

```

#### Configure vim
Create a .vimrc file in your home directory. Add the following lines:
```bash
"Ensure Vim uses filetype plugins" 
filetype plugin on 

"Enable indentation"
filetype indent on 

"Set the default indentation to 2 spaces for all files" 
set tabstop=2 
set softtabstop=2 
set shiftwidth=2 
set expandtab 

"Highlight trailing whitespace in all files" 
autocmd BufRead,BufNewFile * match Error /\s+$/ 

"Enable auto-indentation" 
set autoindent 

"Turn on syntax highlighting" 
syntax on

"Set backspace so it acts more intuitively"
set backspace=indent,eol,start
```


## Configuration
Configuration manifest can be found at : `/var/lib/rancher/k3s/server/manifests/`

## Enabling Gateway API
[https://docs.k3s.io/networking/networking-services#gateway-api](https://docs.k3s.io/networking/networking-services#gateway-api)
```bash
sudo vim /var/lib/rancher/k3s/server/manifests/k3s-traefik-config.yaml
```

```yaml
# /var/lib/rancher/k3s/server/manifests/k3s-traefik-config.yaml  

---  
apiVersion: helm.cattle.io/v1  
kind: HelmChartConfig  
metadata:  
	name: traefik  
	namespace: kube-system  
spec:  
	valuesContent: |-  
		providers:  
			kubernetesGateway:  
				enabled: true  
				# experimentalChannel: true (read warning below)
```
Creating this file in this specific location, automatically enables Gateway API in the cluster
You can verify this by running:

```bash
kubectl get gatewayclasses
```