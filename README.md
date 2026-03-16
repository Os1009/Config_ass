# Kubernetes Assignment 5 - ConfigMap and Secret

## Overview
This lab demonstrates how to use Kubernetes ConfigMaps and Secrets to manage application configuration and sensitive data.

## Objectives
- Create and inspect a ConfigMap
- Inject ConfigMap values into Pods
- Inject selected keys with custom environment variable names
- Create and inspect a Secret
- Inject Secret values into Pods
- Combine ConfigMap and Secret in the same Pod
- Use ConfigMap and Secret with a Deployment

## Files
- `-configmap-as-envvars.yaml`
- `-configmap-selective-env.yaml`
- `-secret-as-envvars.yaml`
- `-combined-cm-and-secret.yaml`
- `-deployment-with-config.yaml`

## Notes
The Secret values used in this repository are for educational/lab purposes only and are not real production credentials.

## Tasks Summary

### Task 1 - Create ConfigMap
Created a ConfigMap named `app-config` with:
- APP_ENV=production
- APP_PORT=8080
- APP_COLOR=blue
- MAX_CONNECTIONS=100

### Task 2 - Inject ConfigMap using envFrom
Created `env-pod` and injected all ConfigMap values as environment variables.

### Task 3 - Inject specific keys
Created `selective-pod` and injected:
- `APP_COLOR` as `COLOR`
- `APP_PORT` as `PORT`

### Task 4 - Create Secret
Created a Secret named `db-secret` with:
- DB_USER=admin
- DB_PASSWORD=p@ssw0rd123
- DB_NAME=myapp

### Task 5 - Inject Secret as environment variables
Created `db-pod` and verified Secret values inside the container.

### Task 6 - Combine ConfigMap and Secret
Created `fullapp-pod` using both `app-config` and `db-secret`.

### Task 7 - Deployment with ConfigMap and Secret
Created a Deployment named `webapp-configured` with 3 replicas using ConfigMap and Secret values.

## Verification Commands
```bash
kubectl get configmap
kubectl describe configmap app-config

kubectl logs env-pod
kubectl logs selective-pod

kubectl describe secret db-secret
kubectl get secret db-secret -o yaml

kubectl logs db-pod
kubectl logs fullapp-pod

kubectl get pods -l app=webapp-configured
