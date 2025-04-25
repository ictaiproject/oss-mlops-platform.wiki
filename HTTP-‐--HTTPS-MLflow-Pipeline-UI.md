# MLflow Pipeline UI: Transition from HTTP to HTTPS

This document explains the implementation of HTTPS for the MLflow Pipeline UI (typically the main MLflow UI accessed via a specific endpoint for pipeline tracking) using Kubernetes resources, `cert-manager`, and an Nginx ingress controller.

## Table of Contents

- [Overview](#overview)
- [Purpose](#purpose)
- [Prerequisites](#prerequisites)
- [Implementation Steps](#implementation-steps)
  - [1. Certificate Issuance](#1-certificate-issuance)
  - [2. Ingress Configuration](#2-ingress-configuration)
    - [Key Nginx Annotations Explained](#key-nginx-annotations-explained)
- [Validation](#validation)
- [References](#references)

## Overview

To enhance security, the MLflow Pipeline UI's communication protocol was transitioned from HTTP to HTTPS. This was achieved by leveraging Kubernetes resources, specifically `cert-manager` for automated certificate management and an Nginx ingress controller for handling TLS termination and traffic routing to the appropriate MLflow service.

## Purpose

Securing the MLflow Pipeline UI with HTTPS ensures that all communication, including viewing pipeline runs, parameters, metrics, artifacts, and potentially interacting with the MLflow tracking server, is encrypted. This protects sensitive pipeline execution data and credentials from interception.

## Prerequisites

Before proceeding with the HTTPS setup, ensure the following requirements are met:

-   A running Kubernetes cluster.
-   `cert-manager` installed and configured in the cluster. (This example uses a `ClusterIssuer` named `self-signature-issuer`, ensure you have a suitable issuer configured).
-   An Nginx ingress controller deployed in the cluster.
-   `kubectl` access to the cluster with permissions to manage resources in the namespace where the relevant MLflow instance is deployed (e.g., `mlflow-pipelines` or `mlflow`).
-   A running MLflow service within the cluster that serves the UI.

## Implementation Steps

Follow these steps to configure HTTPS for the MLflow Pipeline UI:

### 1. Certificate Issuance

A Kubernetes `Certificate` resource is used to request a TLS certificate. This certificate will be stored in a Kubernetes Secret (e.g., `mlflow-pipeline-ui-tls`) and used by the Ingress controller.

Create a `Certificate` resource definition:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  # Adjust name and namespace according to your setup
  name: mlflow-pipeline-ui-cert
  namespace: mlflow-pipelines # Or 'mlflow' or your specific namespace
spec:
  secretName: mlflow-pipeline-ui-tls # Secret where the TLS certificate will be stored
  issuerRef:
    name: self-signature-issuer # Replace with your ClusterIssuer or Issuer name
    kind: ClusterIssuer # Or Issuer, depending on your setup
  dnsNames:
    # Replace with the actual DNS name for your MLflow Pipeline UI access
    - mlflow-pipeline-ui.local
```

Apply this configuration using `kubectl apply -f <filename>.yaml`. `cert-manager` will attempt to issue the certificate and store it in the `mlflow-pipeline-ui-tls` secret.

### 2. Ingress Configuration

Configure the Nginx ingress resource to use the TLS certificate and handle HTTPS traffic for the MLflow Pipeline UI.

Update or create your `Ingress` resource definition:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  # Adjust name and namespace according to your setup
  name: mlflow-pipeline-ui-ingress
  namespace: mlflow-pipelines # Or 'mlflow' or your specific namespace
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: self-signature-issuer # Optional: If cert-manager should manage the cert via ingress annotation
    nginx.ingress.kubernetes.io/ssl-redirect: "true" # Enforces HTTPS
    nginx.ingress.kubernetes.io/proxy-body-size: "10m" # Allows viewing/uploading larger artifacts via UI
    nginx.ingress.kubernetes.io/proxy-buffering: "on"
spec:
  tls:
    - hosts:
        # Must match the dnsName in the Certificate
        - mlflow-pipeline-ui.local
      secretName: mlflow-pipeline-ui-tls # Must match the secretName in the Certificate
  rules:
    - host: mlflow-pipeline-ui.local # Must match the dnsName in the Certificate
      http:
        paths:
          - path: / # Route all paths to the MLflow service UI
            pathType: Prefix # Use Prefix for standard MLflow UI routing
            backend:
              service:
                # Adjust to the name of the Kubernetes service running MLflow UI
                name: mlflow # Or the specific service name for your pipeline UI
                port:
                  # Default MLflow service port
                  number: 5000
```

Apply this configuration using `kubectl apply -f <filename>.yaml`.

#### Key Nginx Annotations Explained

-   `kubernetes.io/ingress.class: nginx`: Specifies that this Ingress resource should be managed by the Nginx Ingress controller.
-   `cert-manager.io/cluster-issuer`: (Optional) Alternative to manual `Certificate` creation.
-   `nginx.ingress.kubernetes.io/ssl-redirect: "true"`: Automatically redirects any HTTP requests to HTTPS.
-   `nginx.ingress.kubernetes.io/proxy-body-size: "10m"`: Sets the maximum allowed size of the client request body. Useful if artifacts might be uploaded or viewed directly via the UI. Adjust as needed.
-   `nginx.ingress.kubernetes.io/proxy-buffering: "on"`: Enables response buffering.

## Validation

To validate that the HTTPS setup is working correctly:

1.  **Verify TLS Secret:** Check if the TLS secret has been created successfully.
    ```bash
    # Adjust namespace if needed
    kubectl get secret mlflow-pipeline-ui-tls -n mlflow-pipelines
    ```
    You should see the `mlflow-pipeline-ui-tls` secret listed.

2.  **Check Ingress Status:** Inspect the Nginx ingress resource.
    ```bash
    # Adjust namespace if needed
    kubectl describe ingress mlflow-pipeline-ui-ingress -n mlflow-pipelines
    ```
    Look for events, check the `TLS` section, and ensure an IP address/hostname is assigned.

3.  **Test HTTPS Access:** Use `curl` or a web browser to access your MLflow Pipeline UI via HTTPS using the correct DNS name (`mlflow-pipeline-ui.local` in this example).
    ```bash
    # Test MLflow Pipeline UI access
    # Use -k if using a self-signed certificate
    curl -v -k https://mlflow-pipeline-ui.local
    ```
    Check for the MLflow web interface (Experiments, Runs, Artifacts pages) and ensure the connection is secure (check browser padlock or `curl` TLS details) without certificate errors (if using a trusted CA).

## References

-   [MLflow Documentation](https://www.mlflow.org/docs/latest/index.html)
-   [MLflow Pipelines](https://mlflow.org/docs/latest/pipelines.html) (If relevant to your specific setup)
-   [cert-manager Documentation](https://cert-manager.io/docs/)
-   [Nginx Ingress Controller Documentation](https://kubernetes.github.io/ingress-nginx/)
-   [Kubernetes Ingress Documentation](https://kubernetes.io/docs/concepts/services-networking/ingress/)