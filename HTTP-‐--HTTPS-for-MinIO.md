```markdown
# MinIO: Transition from HTTP to HTTPS

This document outlines the steps and configuration changes performed to secure MinIO communication using HTTPS.

---

## Table of Contents
- [Overview](#overview)
- [Key Changes](#key-changes)
  - [Deployment Configuration](#deployment-configuration)
  - [Ingress Configuration](#ingress-configuration)
    - [Nginx Annotations](#nginx-annotations)
- [Purpose](#purpose)
- [Prerequisites](#prerequisites)
- [Validation](#validation)
- [References](#references)

---

## Overview
MinIO was transitioned from HTTP to HTTPS to ensure secure data transmission. The configuration was updated to use SSL with a TLS certificate.

---

## Key Changes

### Deployment Configuration
- The MinIO deployment was updated to include secure environment variables for authentication:
  ```yaml
  env:
    - name: MINIO_ROOT_USER
      valueFrom:
        configMapKeyRef:
          name: mlflow-configmap
          key: MINIO_ROOT_USER
    - name: MINIO_ROOT_PASSWORD
      valueFrom:
        secretKeyRef:
          name: mlflow-secrets
          key: MINIO_ROOT_PASSWORD
  ```

### Ingress Configuration
- An Nginx ingress was added to handle HTTPS traffic:
  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: Ingress
  metadata:
    name: mlflow-minio-ingress
    annotations:
      kubernetes.io/ingress.class: nginx
      nginx.ingress.kubernetes.io/ssl-redirect: "true"
      nginx.ingress.kubernetes.io/proxy-body-size: "10m"
      nginx.ingress.kubernetes.io/proxy-buffering: "on"
  spec:
    tls:
      - hosts:
          - mlops.local
        secretName: mlflow-tls
    rules:
      - host: mlops.local
        http:
          paths:
            - path: /minio(/|$)(.*)
              pathType: ImplementationSpecific
              backend:
                service:
                  name: mlflow
                  port:
                    number: 9001
  ```

#### Nginx Annotations
- **`nginx.ingress.kubernetes.io/ssl-redirect`**: Ensures that all HTTP requests are redirected to HTTPS.
- **`nginx.ingress.kubernetes.io/proxy-body-size`**: Sets the maximum body size for file uploads.
- **`nginx.ingress.kubernetes.io/proxy-buffering`**: Enables buffering for better performance.

---

## Purpose
Securing MinIO ensures that data-in-transit is encrypted, protecting sensitive information from interception.

---

## Prerequisites
- Kubernetes cluster with `cert-manager` installed.
- Access to the `mlflow` namespace.
- A valid TLS certificate issued and stored in the `mlflow-tls` secret.

---

## Validation
- Check the TLS secret:
  ```bash
  kubectl get secret mlflow-tls -n mlflow
  ```
- Verify the Nginx ingress configuration:
  ```bash
  kubectl describe ingress mlflow-minio-ingress -n mlflow
  ```
- Test HTTPS access to MinIO:
  ```bash
  curl -v https://mlops.local/minio
  ```

---

## References
- [MinIO Deployment YAML](https://github.com/ictaiproject/oss-mlops-platform/blob/cd9e29e9fb000cb8213576bbd36f92f22f0618bd/deployment/mlflow/minio/minio-deployment.yaml): Contains the deployment configuration for MinIO.
- [MinIO Ingress YAML](https://github.com/ictaiproject/oss-mlops-platform/blob/cd9e29e9fb000cb8213576bbd36f92f22f0618bd/deployment/mlflow/minio/minio-ingress.yaml): Specifies the ingress configuration for HTTPS.
```