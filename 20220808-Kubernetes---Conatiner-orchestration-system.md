2022-08-08

## Intro
This readme will cover how to install and run one Kubernetes Node locally on the computer.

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
- Minikube: creates K8S cluster with single Node (works as MasterNode and WorkerNode)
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

- Create one Pod manually

At this time create pods in default namespace only.
When using image command, Kubernetes will pull it the image from dockerhub and create a docker container.
Example below shows nginx web server

###
    kubectl run nginx --image=nginx
    kubectl get pods -o wide
    kubectl describe pod nginx
Log in to the Node with SSH again and use command to see the new containers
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
Let K8S create Pods automatically and then scale up/down
###
    kubectl create deployment nginx-webserver --image=nginx
    kubectl get deployments 
    kubectl get pods

Check Replicas (desired, updated, total, avaiable)
###
    kubectl describe deployment nginx-webserver

















For more info please visit 

https://kubernetes.io/docs/tasks/tools/ 

https://minikube.sigs.k8s.io/docs/start/

This readme is written from video tutorial https://www.youtube.com/watch?v=d6WC5n9G_sM. 
