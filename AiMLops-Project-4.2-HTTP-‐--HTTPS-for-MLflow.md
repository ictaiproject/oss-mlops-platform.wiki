# MLflow: Transition from HTTP to HTTPS

This document explains the implementation of HTTPS for MLflow using Kubernetes resources, `cert-manager`, and an Nginx ingress controller.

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

To enhance security, MLflow's communication protocol was transitioned from HTTP to HTTPS. This was achieved by leveraging Kubernetes resources, specifically `cert-manager` for automated certificate management and an Nginx ingress controller for handling TLS termination and traffic routing.

## Purpose

Securing MLflow with HTTPS ensures that all communication between clients and the MLflow server is encrypted. This protects sensitive data, such as model parameters, metrics, and artifacts, from potential interception or eavesdropping, ensuring secure data access and management.

## Prerequisites

Before proceeding with the HTTPS setup, ensure the following requirements are met:

-   A running Kubernetes cluster.
-   `cert-manager` installed and configured in the cluster. (This example uses a `ClusterIssuer` named `self-signature-issuer`, ensure you have a suitable issuer configured).
-   An Nginx ingress controller deployed in the cluster.
-   `kubectl` access to the cluster with permissions to manage resources in the `mlflow` namespace (or the namespace where MLflow is deployed).

## Implementation Steps

Follow these steps to configure HTTPS for MLflow:

### 1. Certificate Issuance

A Kubernetes `Certificate` resource is used to request a TLS certificate from the configured `cert-manager` issuer. This certificate will be stored in a Kubernetes Secret (`mlflow-tls` in this example) and used by the Ingress controller.

Create a `Certificate` resource definition:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: mlflow-cert
  namespace: mlflow # Ensure this is the correct namespace
spec:
  secretName: mlflow-tls # Secret where the TLS certificate will be stored
  issuerRef:
    name: self-signature-issuer # Replace with your ClusterIssuer or Issuer name
    kind: ClusterIssuer # Or Issuer, depending on your setup
  dnsNames:
    - mlflow.local # Replace with the actual DNS name for your MLflow instance
```

Apply this configuration using `kubectl apply -f <filename>.yaml`. `cert-manager` will then attempt to issue the certificate and store it in the `mlflow-tls` secret.

### 2. Ingress Configuration

Configure the Nginx ingress resource to use the TLS certificate and handle HTTPS traffic. The Ingress resource routes external traffic to the MLflow service within the cluster.

Update or create your `Ingress` resource definition:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: mlflow-ingress
  namespace: mlflow # Ensure this is the correct namespace
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: self-signature-issuer # Optional: If cert-manager should manage the cert via ingress annotation
    nginx.ingress.kubernetes.io/ssl-redirect: "true" # Enforces HTTPS
    nginx.ingress.kubernetes.io/proxy-body-size: "10m" # Allows larger file uploads (e.g., models)
    nginx.ingress.kubernetes.io/proxy-buffering: "on" # Can improve performance for large responses
spec:
  tls:
    - hosts:
        - mlflow.local # Must match the dnsName in the Certificate
      secretName: mlflow-tls # Must match the secretName in the Certificate
  rules:
    - host: mlflow.local # Must match the dnsName in the Certificate
      http:
        paths:
          - path: /
            pathType: ImplementationSpecific # Or Prefix if appropriate
            backend:
              service:
                name: mlflow # Name of your MLflow Kubernetes service
                port:
                  number: 5000 # Port your MLflow service listens on
```

Apply this configuration using `kubectl apply -f <filename>.yaml`.

#### Key Nginx Annotations Explained

-   `kubernetes.io/ingress.class: nginx`: Specifies that this Ingress resource should be managed by the Nginx Ingress controller.
-   `cert-manager.io/cluster-issuer`: (Optional) If you prefer `cert-manager` to automatically create the `Certificate` resource based on the Ingress definition, use this annotation instead of creating the `Certificate` manually. Remove the manual `Certificate` if using this.
-   `nginx.ingress.kubernetes.io/ssl-redirect: "true"`: Automatically redirects any HTTP requests to HTTPS.
-   `nginx.ingress.kubernetes.io/proxy-body-size: "10m"`: Sets the maximum allowed size of the client request body. Important for uploading potentially large ML models or datasets. Adjust the size as needed.
-   `nginx.ingress.kubernetes.io/proxy-buffering: "on"`: Enables response buffering, which can improve performance by holding the response from the backend service (MLflow) until it's fully received before sending it to the client.

## Validation

To validate that the HTTPS setup is working correctly:

1.  **Verify TLS Secret:** Check if the TLS secret has been created successfully by `cert-manager`.
    ```bash
    kubectl get secret mlflow-tls -n mlflow
    ```
    You should see the `mlflow-tls` secret listed. You can also describe it (`kubectl describe secret mlflow-tls -n mlflow`) to see details like the associated certificate data (though encoded).

2.  **Check Ingress Status:** Inspect the Nginx ingress resource to ensure it's configured correctly and has an assigned IP address.
    ```bash
    kubectl describe ingress mlflow-ingress -n mlflow
    ```
    Look for events related to certificate configuration and backend service status. Check the `TLS` section to confirm it's using the `mlflow-tls` secret.

3.  **Test HTTPS Access:** Use `curl` or a web browser to access your MLflow instance via HTTPS. Ensure you use the correct DNS name (`mlflow.local` in this example).
    ```bash
    # Use -k if using a self-signed certificate as in the example issuer
    curl -v -k https://mlflow.local
    ```
    Check the output for TLS handshake details and ensure you receive a response from MLflow (e.g., HTML content or a redirect). A successful connection without certificate errors (if using a trusted CA) indicates the setup is working.

## References

-   [MLflow Documentation](https://www.mlflow.org/docs/latest/index.html)
-   [cert-manager Documentation](https://cert-manager.io/docs/)
-   [Nginx Ingress Controller Documentation](https://kubernetes.github.io/ingress-nginx/)
-   [Kubernetes Ingress Documentation](https://kubernetes.io/docs/concepts/services-networking/ingress/)
-   [Kubernetes Certificate Resources](https://cert-manager.io/docs/usage/certificate/)
