# Flask-MongoDB Kubernetes Deployment Assignment

This project demonstrates deploying a Flask application with MongoDB on a Minikube Kubernetes cluster, using Docker and Kubernetes resources.

---

## ⭐ Project Overview

- **Frontend/Backend:** Flask (Python)
- **Database:** MongoDB
- **Containerization:** Docker
- **Orchestration:** Kubernetes (Minikube)
- **Service Type:** ClusterIP (internal), exposed via `minikube service` for testing

---

## 📦 Setup Instructions

1. **Clone the project:**
   ```bash
   git clone <repository-url>
   cd flask-mongodb-app

2. **Start Minikube:**
   minikube start --driver=docker

3. **Optional: Point Docker CLI to Minikube Docker daemon**
   minikube -p minikube docker-env | Invoke-Expression  # PowerShell

4. **Verify cluster:**
   kubectl get nodes

---

## 🐳 Build + Docker Push Steps

1. **Build Docker image locally:**
   docker build -t himanshu0k/flask-mongo-app:v1 .

2. **Push to Docker Hub:**
   docker login
   docker push himanshu0k/flask-mongo-app:v1

3. **Deploy to Kubernetes:**
   kubectl apply -f deployment.yaml
   kubectl apply -f service.yaml

4. **Verify pods & services:**
   kubectl get pods
   kubectl get svc

5. **Access Flask app:**
   minikube service flask-service

---
   
## 📄 YAML Files
   
1. **deployment.yaml**

apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: flask-app
  template:
    metadata:
      labels:
        app: flask-app
    spec:
      containers:
      - name: flask-app
        image: himanshu0k/flask-mongo-app:v1
        ports:
        - containerPort: 5000
        env:
        - name: MONGODB_URI
          value: "mongodb://mongouser:password@mongodb-service:27017/flask_db?authSource=admin"
        resources:
          requests:
            cpu: "0.2"
            memory: "250Mi"
          limits:
            cpu: "0.5"
            memory: "500Mi"

2. **service.yaml**

apiVersion: v1
kind: Service
metadata:
  name: flask-service
spec:
  selector:
    app: flask-app
  ports:
    - protocol: TCP
      port: 5000
      targetPort: 5000
  type: ClusterIP

---

## 🌐 DNS Resolution
Kubernetes automatically provides internal DNS.
For example, the Flask service can be accessed inside the cluster at:

arduino
Copy code
http://flask-service:5000
BusyBox pod testing confirmed proper DNS resolution.

---

## ⚡ Resource Requests & Limits
Requests: Minimum resources the container is guaranteed

cpu: 0.2, memory: 250Mi

Limits: Maximum resources the container can use

cpu: 0.5, memory: 500Mi

This ensures pods are scheduled efficiently and prevents overloading nodes.

---

## 💡 Design Choices
Used ClusterIP service for internal communication

Set replicas=2 for basic high availability

MongoDB deployed as a StatefulSet for persistent storage

Flask container built and pushed to Docker Hub for reproducibility

---

## 🧪 Testing

1. **Pod Access**
Used BusyBox pod to test DNS resolution:

bash
Copy code
wget -qO- http://flask-service:5000

2. **Autoscaling (Optional)**
Can scale Flask deployment manually:

bash
Copy code
kubectl scale deployment flask-app --replicas=3
kubectl get pods

3. **Database Verification**
Flask app connects successfully to MongoDB

MongoDB pod is running:

bash
Copy code
kubectl get pods
mongodb-0   1/1   Running