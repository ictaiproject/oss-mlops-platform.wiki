```markdown
# MLflow: Transition from HTTP to HTTPS

This document explains the implementation of HTTPS for MLflow using Kubernetes resources.

---

## Table of Contents
- [Overview](#overview)
- [Key Changes](#key-changes)
  - [Certificate Issuance](#certificate-issuance)
  - [Ingress Updates](#ingress-updates)
    - [Nginx Annotations](#nginx-annotations)
- [Purpose](#purpose)
- [Prerequisites](#prerequisites)
- [Validation](#validation)
- [References](#references)

---

## Overview
MLflow was secured with HTTPS by leveraging `cert-manager`, `ClusterIssuer`, and an Nginx ingress controller.

---

## Key Changes

### Certificate Issuance
- A `ClusterIssuer` was created to issue TLS certificates:
  ```yaml
  apiVersion: cert-manager.io/v1
  kind: Certificate
  metadata:
    name: mlflow-cert
    namespace: mlflow
  spec:
    secretName: mlflow-tls
    issuerRef:
      name: self-signature-issuer
      kind: ClusterIssuer
    dnsNames:
      - mlflow.local
  ```

### Ingress Updates
- Configured Nginx ingress for TLS termination:
  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: Ingress
  metadata:
    name: mlflow-ingress
    namespace: mlflow
    annotations:
      kubernetes.io/ingress.class: nginx
      nginx.ingress.kubernetes.io/ssl-redirect: "true"
      nginx.ingress.kubernetes.io/proxy-body-size: "10m"
      nginx.ingress.kubernetes.io/proxy-buffering: "on"
  spec:
    tls:
      - hosts:
          - mlflow.local
        secretName: mlflow-tls
    rules:
      - host: mlflow.local
        http:
          paths:
            - path: /
              pathType: ImplementationSpecific
              backend:
                service:
                  name: mlflow
                  port:
                    number: 5000
  ```

#### Nginx Annotations
- **`nginx.ingress.kubernetes.io/ssl-redirect`**: Ensures that all HTTP requests are redirected to HTTPS.
- **`nginx.ingress.kubernetes.io/proxy-body-size`**: Sets the maximum body size for file uploads.
- **`nginx.ingress.kubernetes.io/proxy-buffering`**: Enables buffering for better performance.

---

## Purpose
Securing MLflow ensures encrypted communication for safe data access and management, protecting sensitive information from interception.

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
  kubectl describe ingress mlflow-ingress -n mlflow
  ```
- Test HTTPS access to MLflow:
  ```bash
  curl -v https://mlflow.local
  ```

---

## References
- [MLflow HTTPS Guide](https://github.com/ictaiproject/oss-mlops-platform/blob/cd9e29e9fb000cb8213576bbd36f92f22f0618bd/https/Working_nginx-mlflow.md): Detailed guide for HTTPS setup in MLflow.
- [MLflow Ingress YAML](https://github.com/ictaiproject/oss-mlops-platform/blob/cd9e29e9fb000cb8213576bbd36f92f22f0618bd/deployment/mlflow/base/mlflow-ingress.yaml): Ingress configuration for MLflow.
```
