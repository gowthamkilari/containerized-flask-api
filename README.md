# Gowtham's Containerized REST API

A simple Flask REST API, containerized with Docker and deployed locally using Kubernetes (Minikube).

## Project Overview
This project demonstrates:
- Building a lightweight REST API with Flask
- Containerizing an application with Docker
- Deploying and scaling the container using Kubernetes (Minikube)

## Endpoints
- `GET /` — returns a welcome message
- `GET /health` — returns service health status

## Run Locally (without Docker)
```bash
pip install -r requirements.txt
python app.py
# visit http://localhost:5000
```

## Build and Run with Docker
```bash
docker build -t gowtham-api .
docker run -p 5000:5000 gowtham-api
# test: curl http://localhost:5000
```

## Push to Docker Hub
```bash
docker login
docker tag gowtham-api yourusername/gowtham-api
docker push yourusername/gowtham-api
```
Replace `yourusername` with your actual Docker Hub username (also update it in `deployment.yaml`).

## Deploy to Kubernetes (Minikube)
```bash
minikube start
kubectl apply -f deployment.yaml
kubectl get pods
minikube service gowtham-api-service
```

## Tech Stack
- Python 3.11 / Flask
- Docker
- Kubernetes (Minikube)

## Author
Kilari Gowtham
