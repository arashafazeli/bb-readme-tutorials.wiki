2022-08-08

## Intro
This readme will cover how to install and run one Kubernetes Node locally.

## Kubernetes:

K8S is short for Kubernetes. K (+8 other letters) S

- Automatic deployment of the containerized applications across different servers
- Distribution of the load across multiple servers
- Auto-scaling of the deployed applications
- Monitoring and health check of the containers
- Replacement of the failed containers
  


## Technical review
- POD is the smallest component in a K8S cluster. In a pod there is usually a docker container. But there can be multiple containers, shared volumes or shared IP Addresses
- NODE can be seen as a server or computer. There can be multiple pods in a node
    - MASTER Node, manage the worker nodes and distributes the load to them. Pods in master node should not be deleted.
    - WORKER Node, is the actual worker
- SERVICES are present in each nod in the K8S cluster
    - Kubelet: communicate with the API service on the MASTER NODE
    - Kube-proxy: responsible for network communication
    - Container runtime: runs the actual container
    - Scheduler (Master Node)
    - Kube Controller manager (Mater Node)
    - Cloud Controller manager (Master Node)
    - etcd logs (Master Node)
- KUBECTL cli tool to manage K8S clusters

## Requirements
- Minikube: creates cluster with a single node (works as both  MasterNode and WorkerNode)
- Container manager: eg. Virutalbox
- Kubectl
- VS code + installed kuberneters extension

## Installation
- Install Kubectl
###
    curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
    sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
    kubectl version --client

- Install Minicube
###
    curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
    sudo install minikube-linux-amd64 /usr/local/bin/minikube
    minikube version

- Install Kubernetes extension in vs code
- Install Virtualbox

## Starting up
- Minikube
###
    minikube start --driver=virtualbox
    minikube status
    minikube ip
    ssh docker@<IP-Address>   pwd: tcuser
    exit
- Kubectl
###
    kubectl cluster-info
    Kubectl get nodes
    kubectl get namespace
    kubectl get pods --namespace=kube-system

## Create one Pod manually

Create Pods in default namespace only.

When using image command, kubernetes pull the image from dockerhub.

Below shows nginx web server:

###
    kubectl run nginx --image=nginx
    kubectl get pods -o wide
    kubectl describe pod nginx
Log in again to the Node with SSH and use docker command to see the new containers
There are two containers. The one marked "- pause" is a backup (do not use)
###
    ssh docker@<IP-Address>   pwd: tcuser
    docker ps | grep nginx
    docker exec -it <container number> sh
    hostname
    hostname -i (IP-ADRESS)
    curl <IP-ADRESS>
    exit (exits from the nginx container)
    exit (exits from the k8S Node)
    kubectl delete pod nginx

## Deployment
Let K8S create Pods automatically and then scale up/down. That is called deployment.
###
    kubectl create deployment nginx-webserver --image=nginx
    kubectl get deployments 
    kubectl get pods

Check Replicas (desired, updated, total, avaiable)
###
    kubectl describe deployment nginx-webserver



## Scale up/down
Scale up to deployment and check the IP-addresses on each Pod
###
    kubectl scale deployment nginix_webserver --replicas=5
    kubectl get pods -o wide

## Services
To access the deployment nginix_webserver, port 80 must be exposed. That is made via K8S Service

Check ClusterIP for the deployment. ClusterIP is not available outside the K8S cluster.
###
    kubectl expose deployment nginix_webserver --port=8080 --target-port=80
    kubectl get services

Check Targetports and Endpoints. Delete deployment and service.
###
    kubectl get service nginix_webserver

Use Nodeport to access the service nginix_webserver
###
    kubectl expose deployment nginix_webserver --Type=NodePort --port=80
    kubectl get svc
    minikube ip
To access deployment from an external browser:
###
    minicube service nginix_webserver

## Create a load balancer service
###
    kubectl delete  service nginix_webserver
    kubectl expose deployment nginx-deployment --type=LoadBalancer --port=3000 --target-port=80
    minikube service nginx-deployment



## Update version of the docker image







    kubectl delete deployment nginix_webserver
    kubectl delete service nginix_webserver
    
    




      













For more info please visit 

https://kubernetes.io/docs/tasks/tools/ 

https://minikube.sigs.k8s.io/docs/start/

This readme is written from video tutorial https://www.youtube.com/watch?v=d6WC5n9G_sM. 
