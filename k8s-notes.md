### K8S Notes


###### Alias setup

```sh
alias k=kubectl
source <(kubectl completion bash | sed s/kubectl/k/g)
alias h=helm
source <(helm completion bash | sed s/helm/h/g)
```

###### Quick pod termination

```sh
kubectl get pods --all-namespaces| grep Terminating |\
$(awk '{print "kubectl -n " $1 " delete pod "$2 " --grace-period=0 --force"}')

```
###### File copy from/to pod
```sh
kubectl cp namespace/podName:filePath localPath -c containerName
```

###### Status
```sh
kubectl config view 
kubectl get componentstatus
```
###### List of containers running in a pod
```sh
kubectl get pods podName -o jsonpath='{.spec.containers[*].name}'
```
###### View Labels
```sh
 kubectl get pods --show-labels
```
###### Cheat sheet
https://github.com/dennyzhang/cheatsheet-kubernetes-A4

https://codefresh.io/kubernetes-tutorial/kubernetes-cheat-sheet/

https://kubernetes.io/docs/reference/kubectl/cheatsheet/
