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
    alias k="kubectl"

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
    k cluster-info
    k get nodes
    k get namespace
    k get pods --namespace=kube-system

## Create one Pod manually

Create Pods in default namespace only.

When using image command, kubernetes pull the image from dockerhub.

Below shows nginx web server:

###
    k run nginx --image=nginx
    k get pods -o wide
    k describe pod nginx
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
    k delete pod nginx

## Deployment
Let K8S create Pods automatically and then scale up/down. That is called deployment.
###
    k create deployment nginx-webserver --image=nginx
    k get deploy 
    k get pods

Check Replicas (desired, updated, total, avaiable)
###
    k describe deploy nginx-webserver



## Scale up/down
Scale up to deployment and check the IP-addresses on each Pod
###
    k scale deploy nginix_webserver --replicas=5
    k get pods -o wide

## Services
To access the deployment nginix_webserver, port 80 must be exposed. That is made via K8S Service

Check ClusterIP for the deployment. ClusterIP is not available outside the K8S cluster.
###
    k expose deploy nginix_webserver --port=8080 --target-port=80
    k get services

Check Targetports and Endpoints. Delete deployment and service.
###
    k get svc nginix_webserver

Use Nodeport to access the service nginix_webserver
###
    k expose deploy nginix_webserver --Type=NodePort --port=80
    k get svc
    minikube ip
To access deployment from an external browser:
###
    minicube service nginix_webserver

## Create a load balancer service
###
    k delete svc nginix_webserver
    k expose deploy nginx-deployment --type=LoadBalancer --port=3000 --target-port=80
    minikube service nginx-deployment



## Update version of the docker image
###
    k set image deploy nginx-deployment nginx=nginx:stable-alpine
    k rollout status deploy nginx-deployment

## Minikube dashboard
###
    minikube dashboard

## Deleting all resources
###
    k delete all --all

## Creating deployments and services with YML files
Copy and save to deployment.yml
###
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: k8s-web-hello
    spec:
      replicas: 5
      selector:
        matchLabels:
          app: k8s-web-hello
      template:
        metadata:
          labels:
            app: k8s-web-hello
        spec:
          containers:
          - name: k8s-web-hello
            image: bstashchuk/k8s-web-hello
            resources:
              limits:
                memory: "128Mi"
                cpu: "250m"
            ports:
            - containerPort: 3000


Copy and save to service.yml
###
    apiVersion: v1
    kind: Service
    metadata:
      name: k8s-web-hello
    spec:
      type: LoadBalancer
      selector:
        app: k8s-web-hello
      ports:
      - port: 3030
        targetPort: 3000

Apply yml files to k8s
###
    k apply -f deployment.yml -f service.yml
    minikube service k8s-web-hello
    k delete -f deployment.yml -f service.yml
    
    




      













For more info please visit 

https://kubernetes.io/docs/tasks/tools/ 

https://minikube.sigs.k8s.io/docs/start/

This readme is written from video tutorial https://www.youtube.com/watch?v=d6WC5n9G_sM. 
