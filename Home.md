Alias setup

alias k=kubectl
source <(kubectl completion bash | sed s/kubectl/k/g)

alias h=helm
source <(helm completion bash | sed s/helm/h/g)


****Cheat Sheet****

https://github.com/dennyzhang/cheatsheet-kubernetes-A4
https://codefresh.io/kubernetes-tutorial/kubernetes-cheat-sheet/
https://kubernetes.io/docs/reference/kubectl/cheatsheet/

**Quick pod termination**



kubectl get pods --all-namespaces| grep Terminating |\
$(awk '{print "kubectl -n " $1 " delete pod "$2 " --grace-period=0 --force"}')


**File copy from/to pod**



kubectl cp namespace/podName:filePath localPath -c containerName

**Display node with labels**


kubectl get nodes --show-labels

**Status**

kubectl config view 

kubectl get componentstatus

**List of containers running in a pod**

kubectl get pods podName -o jsonpath='{.spec.containers[*].name}'

**View Labels**

 kubectl get pods --show-labels


**Create a deployment login**


**Create a service account**

kubectl create sa jenkins-deployer
**Create a binding role**

kubectl create clusterrolebinding jenkins-deployer-role \
--clusterrole=cluster-admin \
--serviceaccount=default:jenkins-deployer

**Get and describe the secrets**

kubectl get secrets
kubectl describe secret jenkins-deployer-token-xxxxx
  Token and ID to be used for creating secret text in Jenkins

**Unable to connect to the server: x509: certificate signed by unknown authority**

     kubectl config set-cluster clusterName --insecure-skip-tls-verify=true


**Liveness prob check by command output**


livenessProbe:
  exec:
    command:
    - /bin/bash
    - -c
    - ps -ef | pgrep java
  initialDelaySeconds: 60
  periodSeconds: 60


**Name of the pod only from the label**


kubectl get pods  --no-headers -l name=value -o custom-columns=:metadata.name 



**Scale down/up**

kubectl scale deployment <<deployment>> --replicas=<<count>>-n  <<namespace>>



**Create Vs apply difference**

kubectl apply -f 

Recreate a pod with new definition even if it  exists and update annotation 

kubectl create -f 

Does not recreate if the object already exists



**Get deployment without any cluster specific info and apply**

kubectl get deployment <<name>> -n <<ns>> -o yaml --export=false >> deployment.yaml
Edit deployment.yaml

kubectl apply -f deployment.yaml -n <<ns>>








