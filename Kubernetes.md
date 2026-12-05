# Devops-commands

## 1. Install KIND on Windows

Download KIND:

```powershell
curl.exe -Lo kind-windows-amd64.exe https://kind.sigs.k8s.io/dl/v0.33.0/kind-windows-amd64
```

Move the executable:

```powershell
Move-Item .\kind-windows-amd64.exe C:\some-dir-in-your-PATH\kind.exe
```

Verify installation:

```powershell
kind version
```

## 2. Create a KIND cluster

```powershell
kind create cluster --config kind-example-config.yaml
```

## 3. Install kubectl

```powershell
winget install Kubernetes.kubectl
```

## 4. Get cluster information

```powershell
kubectl cluster-info --context kind-dev-cluster
```

## 5. List KIND clusters

```powershell
kind get clusters
```

## 6. Get nodes

```powershell
kubectl get nodes --context kind-dev-cluster
```

## 7. Describe nodes

```powershell
kubectl describe nodes --context kind-dev-cluster
```

## 8. Create pod

```powershell
kubectl apply -f .\pod.yml
```

## 9. Get pods

```powershell
kubectl get pods
```

## 10. Delete pod

```powershell
kubectl delete pod nginx-pod
```

## 11. Port forwarding
## Linux
```powershell

Pods - kubectl port-forward pod/nginx-pod 8081:80 &
K8s Service - kubectl port-forward service/bankapp-service 8080:8080 -n bankapp &
&-> Command will run in banckground
```
## Windows
```powershell

Start-Process kubectl -ArgumentList "port-forward service/bankapp-service 8080:8080 -n bankapp"
OR
Start-Job -ScriptBlock {
    kubectl port-forward service/bankapp-service 8080:8080 -n bankapp
}

Get-Job
Stop-Job -Id 1
Remove-Job -Id 1
Verify port forward - Get-NetTCPConnection -LocalPort 8080
```

## 12. Create namespace

```powershell
kubectl apply -f .\Namespace.yml
```

## 13. Get namespaces

```powershell
kubectl get ns
```

## 14. Get pods from namespace

```powershell
kubectl get pods -n <namespace-name>
```

## 15. Port forwarding from namespace

```powershell
kubectl port-forward pod/<pod-name> 8081:80 -n <namespace-name>
```

## 16. Create deployment

```powershell
kubectl apply -f deployment.yml
```

## 17. Get deployment details

```powershell
kubectl get deployment
```
## 18. check replicas

```powershell
kubectl get pods -n <namespace name>
OR
kubectl get pods -n nginx-pod -o wide
OR
 kubectl describe pods -n nginx-pod
```


## 19. Replica scale up

```powershell
kubectl get deployment
```
## 20. scale up/down command

```powershell
kubectl scale deployment nginx-pod-deployment -n nginx-pod --replicas=2
```

## 21. persistent volume

```powershell
kubectl apply -f <menifest file name>
and
kubectl get pv
```

## 22. persistent volume claim

```powershell
kubectl apply -f <claim menifest file name>
and
kubectl get pv -> status Bound
```

## 23. describe pod
```powershell
 kubectl describe pod <pod name - mysql-d64b76db5-pkf7v> -n <namespacce>bankapp
```

## 24. Create service
```powershell
 kubectl apply -f .\service.yml

 kubectl get svc -n <namespace> bankapp
```

## 25. Base64 convert
```powershell
Windows - [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes("Test@123"))
Linux & MAC - echo -n "Test@123" | base64 
```

## 26. Watch Kubernetes deployments
```powershell
Windows -
while ($true) {
    Clear-Host
    kubectl get deployments -n bankapp
    Start-Sleep -Seconds 2
}
OR kubectl get deployments -n bankapp --watch

Linux - watch kubectl get deployments -n bankapp                
```

## 27. Watch Kubernetes pods
```powershell
Windows -
while ($true) {
    Clear-Host
    kubectl get pods -n bankapp
    Start-Sleep -Seconds 2
}

Linux - watch kubectl get pods -n bankapp  OR kubectl get pods -n bankapp --watch          
```

## 28. Watch all Kubernetes resources
```powershell
while ($true) {
    Clear-Host
    kubectl get all -n bankapp
    Start-Sleep -Seconds 2
}        
```
## 28. Load Docker image in kind cluster
```powershell
build image - docker build -t trainwithsubham/bankapp:k8s .
After creating the image load it to kind cluster

kind load docker-image trainwithsubham/bankapp:k8s --name demo-cluster
```






