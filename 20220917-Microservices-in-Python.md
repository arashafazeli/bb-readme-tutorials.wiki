2022-09-17

This readme will cover microservices in Python using Flask Framework | Dockerize and Deploy to Kubernetes with Helm

## Prerequisites:
- Python 3.x with PIP
- Docker & Docker-compose
- Kubernetes Cluster Minikube
- Kubectl & Helm CLI
- VS Code
- Cloned copy of the repository


## Background: Web Frameworks 
- A web framework is a code library that makes web development faster and easier by providing common patterns for building reliable, scalablie and maintainable web applications.
- Some popular frameworks include:
    - Django
    - Flask
    - Fast API
- Frameworks provide functionality in their cod or through extensions to perform common operations required to run web applications.
- These common operations include:
    - URL routing
    - Input form handling and validation
    - HTML, XML, JSON and other output formats with a templating engine
    - Database connections through an object relational mapper (ORM)
    - Web security
    - Session storage and retrieval

### Installing Virtual Environments
#
    python3 -m venv env
    . env/bin/activate
    pip install -r requirements.txt

### Check docker containers in minikube cluster
#
    minikube start --driver=virtualbox
    eval $(minikube docker-env)
    docker ps

### Start webapp via docker
#
    docker build -t webapp:1.0 .
    docker run -d -p 80:5000 --name web webapp:1.0
    minikube ip 
- Copy minikube cluster IP and paste into browser
- Check endpoint <cluster ip adress> /details

### Start webapp via docker-compose
#
    docker-compose build
    docker-compose up -d
- Copy minikube cluster IP and paste into browser
- Check endpoint <cluster ip adress> /details

### Start kubernetes
#
    cd kubernetes
    kubectl apply -f deployment.yml
    kubectl apply -f service.yml
    kubctl get po,svc

check pods and services









