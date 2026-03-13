# Kubernetes DevOps Learning Lab

This repository documents my hands-on learning journey in Kubernetes and containerized application deployment.

The exercises were originally performed in a VMware-based Ubuntu environment using **k3s**.

## Topics Covered

- Docker containerization
- Multi-stage Docker builds
- Kubernetes Pods
- Deployments and ReplicaSets
- Services and networking
- Persistent Volumes and Persistent Volume Claims
- Ingress controllers
- Helm package management
- Kubernetes monitoring concepts

## Lab Environment

- Ubuntu Linux
- k3s Kubernetes
- containerd runtime
- kubectl CLI
- VMware Workstation

## Application Example

A simple **Flask web application** containerized with Docker and deployed to Kubernetes.

Architecture:

```
User → Ingress → Service → Pod → Flask Container
```

## Kubernetes Resources Practiced

- Pod
- Deployment
- Service
- Ingress
- Helm Charts

## Key Learning Outcomes

- Understanding Kubernetes resource hierarchy
- Packaging applications using Docker
- Deploying scalable applications with Kubernetes
- Using YAML for infrastructure configuration
- Managing services and external access with Ingress
