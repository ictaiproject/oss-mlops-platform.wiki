# MinIO: Transition from HTTP to HTTPS

This document explains the implementation of HTTPS for MinIO using Kubernetes resources, `cert-manager`, and an Nginx ingress controller.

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

To enhance security, MinIO's communication protocol was transitioned from HTTP to HTTPS. This was achieved by leveraging Kubernetes resources, specifically `cert-manager` for automated certificate management and an Nginx ingress controller for handling TLS termination and traffic routing to the MinIO service.

## Purpose

Securing MinIO with HTTPS ensures that all communication, including data uploads and downloads, between clients and the MinIO server is encrypted. This protects sensitive object data from potential interception or eavesdropping, ensuring secure and private object storage access.

## Prerequisites

Before proceeding with the HTTPS setup, ensure the following requirements are met:

-   A running Kubernetes cluster.
-   `cert-manager` installed and configured in the cluster. (This example uses a `ClusterIssuer` named `self-signature-issuer`, ensure you have a suitable issuer configured).
-   An Nginx ingress controller deployed in the cluster.
-   `kubectl` access to the cluster with permissions to manage resources in the namespace where MinIO is deployed (e.g., `minio`).
-   A running MinIO service within the cluster.

## Implementation Steps

Follow these steps to configure HTTPS for MinIO:

### 1. Certificate Issuance

A Kubernetes `Certificate` resource is used to request a TLS certificate from the configured `cert-manager` issuer. This certificate will be stored in a Kubernetes Secret (e.g., `minio-tls`) and used by the Ingress controller.

Create a `Certificate` resource definition:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: minio-cert
  namespace: minio # Adjust namespace if needed
spec:
  secretName: minio-tls # Secret where the TLS certificate will be stored
  issuerRef:
    name: self-signature-issuer # Replace with your ClusterIssuer or Issuer name
    kind: ClusterIssuer # Or Issuer, depending on your setup
  dnsNames:
    - minio.local # Replace with the actual DNS name for your MinIO instance
```

Apply this configuration using `kubectl apply -f <filename>.yaml`. `cert-manager` will then attempt to issue the certificate and store it in the `minio-tls` secret.

### 2. Ingress Configuration

Configure the Nginx ingress resource to use the TLS certificate and handle HTTPS traffic for MinIO.

Update or create your `Ingress` resource definition:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: minio-ingress
  namespace: minio # Adjust namespace if needed
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: self-signature-issuer # Optional: If cert-manager should manage the cert via ingress annotation
    nginx.ingress.kubernetes.io/ssl-redirect: "true" # Enforces HTTPS
    # Set large body size for object uploads. Adjust value as needed (e.g., "1024m", "5g"). 0 means unlimited.
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
    nginx.ingress.kubernetes.io/proxy-request-buffering: "off" # Recommended for large uploads/downloads
    # Increase timeouts for potentially long object storage operations
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "600"
spec:
  tls:
    - hosts:
        - minio.local # Must match the dnsName in the Certificate
      secretName: minio-tls # Must match the secretName in the Certificate
  rules:
    - host: minio.local # Must match the dnsName in the Certificate
      http:
        paths:
          - path: / # Route all paths to MinIO
            pathType: Prefix # Use Prefix for MinIO routing
            backend:
              service:
                name: minio # Name of your MinIO Kubernetes service
                port:
                  # Port your MinIO service listens on (often 9000 for API/Console)
                  number: 9000
```

Apply this configuration using `kubectl apply -f <filename>.yaml`.

#### Key Nginx Annotations Explained

-   `kubernetes.io/ingress.class: nginx`: Specifies that this Ingress resource should be managed by the Nginx Ingress controller.
-   `cert-manager.io/cluster-issuer`: (Optional) Alternative to manual `Certificate` creation.
-   `nginx.ingress.kubernetes.io/ssl-redirect: "true"`: Automatically redirects any HTTP requests to HTTPS.
-   `nginx.ingress.kubernetes.io/proxy-body-size: "0"`: Crucial for object storage. Sets the maximum allowed size of the client request body. `0` disables the check, allowing uploads of any size. Set a specific limit if preferred (e.g., `5000m`).
-   `nginx.ingress.kubernetes.io/proxy-request-buffering: "off"`: Turning off request buffering is often recommended for services handling large file uploads/downloads like MinIO, as it allows data to stream directly to the backend.
-   `nginx.ingress.kubernetes.io/proxy-*-timeout`: Increased timeouts to prevent interruptions during long-running object storage operations.

## Validation

To validate that the HTTPS setup is working correctly:

1.  **Verify TLS Secret:** Check if the TLS secret has been created successfully.
    ```bash
    kubectl get secret minio-tls -n minio # Adjust namespace if needed
    ```
    You should see the `minio-tls` secret listed.

2.  **Check Ingress Status:** Inspect the Nginx ingress resource.
    ```bash
    kubectl describe ingress minio-ingress -n minio # Adjust namespace if needed
    ```
    Look for events, check the `TLS` section, and ensure an IP address/hostname is assigned.

3.  **Test HTTPS Access:** Use `curl`, a MinIO client (like `mc`), or a web browser to access your MinIO instance via HTTPS using the correct DNS name (`minio.local` in this example).
    ```bash
    # Test Console access (usually on the same port as API unless configured differently)
    # Use -k if using a self-signed certificate
    curl -v -k https://minio.local/minio/login

    # Test with MinIO Client (mc)
    # Configure mc alias first (replace placeholders)
    # mc alias set myminio https://minio.local <MINIO_ACCESS_KEY> <MINIO_SECRET_KEY> --api S3v4 [--insecure]
    # Use --insecure flag if using self-signed certs without adding CA to system trust
    # mc ls myminio [--insecure]
    ```
    Check for successful connection and API responses/Console access without certificate errors (if using a trusted CA).

![image](https://github.com/user-attachments/assets/71d22bf9-910b-46ed-8ed4-529203e18ca7)


## References

-   [MinIO Documentation](https://min.io/docs/minio/kubernetes/upstream/index.html)
-   [MinIO Nginx Proxy Configuration Examples](https://min.io/docs/minio/linux/operations/network-encryption.html#nginx-proxy) (Provides context, adapt for Kubernetes Ingress)
-   [cert-manager Documentation](https://cert-manager.io/docs/)
-   [Nginx Ingress Controller Documentation](https://kubernetes.github.io/ingress-nginx/)
-   [Kubernetes Ingress Documentation](https://kubernetes.io/docs/concepts/services-networking/ingress/)