# Kubernetes Top 1 Examples

This repository contains core Kubernetes workload examples:

## Components
- DaemonSet – runs on every node
- HPA – auto scales pods based on CPU
- Ingress – external access routing
- StatefulSet – stateful workloads with storage

## Usage
kubectl apply -f <folder-name>/

## Prerequisites
- Kubernetes cluster
- Metrics server (for HPA)
- Ingress controller

