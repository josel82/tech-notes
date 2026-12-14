# Kubernetes commands


## Proxy access to pods.
Open another terminal and run:
```bash
kubectl proxy
```

## Useful commands
This is a BASH command which will run any command we pass every n number of seconds
```bash
watch -n 1 "kubectl get pods"
```

Often used for testing deployments. 
```bash
/bin/sh -c sleep 1000
```
You will add this command to a busybox container so it runs for 1000 seconds. the `-c` flags means "non interactive shell"
Example:
```yaml
	- image: busybox
	  name: busybox
	  command: ["/bin/sh","-c"]
	  args: ["sleep 1000"]		
```
## See the output of an Application

`curl <http://localhost:8001/api/v1/namespaces/default/pods/$POD_NAME:8080/proxy/`>

## Kubectl subcommands

- `kubectl get` - list resources
- `kubectl describe` - show detailed information about a resource
- `kubectl logs` - print the logs from a container in a pod
- `kubectl exec` - execute a command on a container in a pod



## List services by label
```bash
kubectl get services -l key=value
```

## Get detailed information from a resource
```
kubectl describe <resource> <pod-name>
```

## Delete a resource by label
```bash
kubectl delete <resource> -l key=value
```



## Read the yaml form of a pod
```bash
kubectl get pods <pode-name> -o yaml | less
```

## Apply a YAML file to a cluster
creates a new pod from a YAML declaration
```bash
kubectl create -f nginx.yaml
```

can be run to modify an existing pod
```bash
kubectl apply -f nginx.yaml
```

## List all resources available in a particular namespace
```bash
kubectl get all -n mynamespace
```

## Pods
### List pods by label
```bash
kubectl get pods -l key=value
```
### Get a YAML definition of a pod
```bash
kubectl run nginx-test --image=nginx --dry-run=client -o yaml
```
you can also get a yaml definition of a running pod as follows:
```bash
kubectl get pod webapp -o yaml > my-new-pod.yaml
```
you can edit this file, 
```
vim my-new-pod.yaml
```
kill the running pod
```bash
kubectl delete pod webapp
```
and redeploy
```bash
kubectl apply -f my-new-pod.yaml
```
### Executing commands inside a container
```bash
kubectl exec -it mypod -- /bin/sh
```
### Executing a command inside a particular container
```bash
kubectl exec -it mypod -c <container-name> -- /bin/sh
```
### Start a shell session inside a container
```bash
kubectl exec -ti mypod -- bash
```

### Access distroless pods
```bash
kubectl debug -n kube-system -it coredns-6f6c7df987-m2xss \
  --target=coredns --image=busybox
```
## Deployments
### Create a deployment
```bash
kubectl create deployment test --image=httpd --replicas=3

```

### List deployments
```bash
kubectl get deployments
```

### Describe a deployment
```bash
kubectl describe deployment test
```

### Edit a deployment
```bash
kubectl edit deployment test
```

### Delete a deployment
```bash
kubectl delete deployment test
```

### Generate a deployment declaration (YAML file)
```bash

```
### Apply a deployment declaration
```bash
kubectl apply -f test
```

### Rollout commands
Checking the status of a rollout
```bash
kubectl rollout status deployment/test
```

Checking the rollout history of a deployment
```bash
kubectl rollout history deployment/test
```

### Rollback to a previous revision
You may want to do this if after a version update you find there is a problem with your application
```bash
kubectl rollback undo deployment test
```
## Namespaces

### List namespaces
```bash
k get namespaces
```

### List pods in all namespaces
```bash
k get pods --all-namespaces
```
### Create a new namespace
```bash
kubectl create namespace nstest
```
### Generate a yaml file
```bash
kubectl create namespace nstest --dry-run=client -o yaml > namespace.yaml
```

### Run pods on a specific namespace
```bash
k run testPod --image=nginx --namespace mynamespace
```
or
```bash
k run testPod --image=nginx -n mynamespace
```
the --namespace | -n flags indicate the namespace the pod will be deployed onto. Running this command without the --namespace flag will result in the pod being deployed in the **default** namespace

### Setting namespace
```bash
k config set-context --current --namespace mynamespace
```
or
```bash
k config set-context $(k config current-context) --namespace mynewnamespace
```

### Resource Quota
You can control what amount of resouces should be allocated to a particular namespace by defining a "ResourceQuota" object.
```bash
apiVersion: v1
kind: ResourceQuota
metadata:
	name: compute-quota
	namespace: dev
spec:
	hard:
	pods: "10"
	resquests.cpu: "4"
	requests.memory: 5Gi
	limits.cpu: "10"
	limits.memory: 10Gi
```
## Networking
### Port Forwarding 

Only use for testing purposes
```bash
kubectl port-foward pods/mypod 9000 8080
```

### Exposing resources as a Kubernetes Service

From the terminal (Only for testing purposes. It is recommended to do this in code)
```bash
kubectl expose deployment mydeployment --port=9000
```
This will create a IPCluster Service which exposes the application within the cluster at the specified port . IPCluster is the default service type.
If you wanted to access an application sitting behind this service, you would need to forward the port the service is exposing to the host. e.g.
```bash
kubectl port-forward services/mydeployment 9000:9000
```

## Services
### Get a YAML definition of a service
```bash
kubectl get service myservice -o yaml > service.yaml
```


## Taints
These are applied to nodes. To taint a node, run the following command:
```bash
kubectl taint node <nodename> key=value:taint-effect
```
Taint effects
- NoSchedule
- PreferNoSchedule
- NoExecute
e.g.
```bash
kubectl taint node node1 app=myapp:NoSchedule
```

## Tolerations

You apply these to the pods. You apply it onto the definition file as follows:
```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: nginx
    app: webserver
  name: nginx
spec:
  containers:
  - image: nginx
    name: nginx
    ports:
    - containerPort: 8
  tolerations:
  - key: "app"
    operator: "Equal"
    value: "myapp"
    effect: "NoSchedule"
```


## Priority Class
### List Priority Classes
```bash
kubectl get priorityclass
```

### Comparing two priority classes of pods
```bash
kubectl get pods -o custom-columns="NAME:.metadata.name,PRIORI
TY:.spec.priorityClassName"
```

## Viewing events
```bash
kubectl get events -o wide
```
## Finding information
### Autocompletion
`[TAB] + [TAB]` 
It will also show a list of options.

### Help 
```
kubectl create -h
```
or 
```
kubectl create --help
```

### Tip - Pipe the contents of the help command to VIM
```
kubectl create -h | vim -
```
The you can use useful vim commands such as `/` for searching a particular word

### kubectl api-resourses
This command will lists all of the resources that can be created with the kubernetes API
```bash
kubectl api-resources
```

### kubectl explain
To find more information about a particular resource, run:
```bash
kubectl explain <resource>
```

If you want to get information of a sub-field, you can do so with the following notation:
```bash
kubectl explain pods.spec
```

or you can list all of the sub-fields of a resource as follows:
```bash
kubectl explain pods --recursive
```