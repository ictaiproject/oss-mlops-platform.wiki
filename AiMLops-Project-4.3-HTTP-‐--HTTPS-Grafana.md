# Grafana: Transition from HTTP to HTTPS

This document explains the implementation of HTTPS for Grafana using Kubernetes resources, `cert-manager`, and an Nginx ingress controller.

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

To enhance security, Grafana's communication protocol was transitioned from HTTP to HTTPS. This was achieved by leveraging Kubernetes resources, specifically `cert-manager` for automated certificate management and an Nginx ingress controller for handling TLS termination and traffic routing to the Grafana service.

## Purpose

Securing Grafana with HTTPS ensures that all communication, including login credentials, dashboard data, data source configurations, and query results, between clients and the Grafana server is encrypted. This protects potentially sensitive visualization data and access credentials from interception.

## Prerequisites

Before proceeding with the HTTPS setup, ensure the following requirements are met:

-   A running Kubernetes cluster.
-   `cert-manager` installed and configured in the cluster. (This example uses a `ClusterIssuer` named `self-signature-issuer`, ensure you have a suitable issuer configured).
-   An Nginx ingress controller deployed in the cluster.
-   `kubectl` access to the cluster with permissions to manage resources in the namespace where Grafana is deployed (e.g., `grafana`).
-   A running Grafana service within the cluster.

## Implementation Steps

Follow these steps to configure HTTPS for Grafana:

### 1. Certificate Issuance

A Kubernetes `Certificate` resource is used to request a TLS certificate from the configured `cert-manager` issuer. This certificate will be stored in a Kubernetes Secret (e.g., `grafana-tls`) and used by the Ingress controller.

Create a `Certificate` resource definition:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: grafana-cert
  namespace: grafana # Adjust namespace if needed
spec:
  secretName: grafana-tls # Secret where the TLS certificate will be stored
  issuerRef:
    name: self-signature-issuer # Replace with your ClusterIssuer or Issuer name
    kind: ClusterIssuer # Or Issuer, depending on your setup
  dnsNames:
    - grafana.local # Replace with the actual DNS name for your Grafana instance
```

Apply this configuration using `kubectl apply -f <filename>.yaml`. `cert-manager` will then attempt to issue the certificate and store it in the `grafana-tls` secret.

### 2. Ingress Configuration

Configure the Nginx ingress resource to use the TLS certificate and handle HTTPS traffic for Grafana.

Update or create your `Ingress` resource definition:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: grafana-ingress
  namespace: grafana # Adjust namespace if needed
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: self-signature-issuer # Optional: If cert-manager should manage the cert via ingress annotation
    nginx.ingress.kubernetes.io/ssl-redirect: "true" # Enforces HTTPS
    nginx.ingress.kubernetes.io/proxy-buffering: "on" # Generally safe for Grafana
    # Consider adding backend-protocol annotation if Grafana service expects HTTPS internally
    # nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
spec:
  tls:
    - hosts:
        - grafana.local # Must match the dnsName in the Certificate
      secretName: grafana-tls # Must match the secretName in the Certificate
  rules:
    - host: grafana.local # Must match the dnsName in the Certificate
      http:
        paths:
          - path: / # Route all paths to Grafana
            pathType: Prefix # Use Prefix for standard Grafana routing
            backend:
              service:
                name: grafana # Name of your Grafana Kubernetes service
                port:
                  # Default Grafana service port
                  number: 3000
```

Apply this configuration using `kubectl apply -f <filename>.yaml`.

#### Key Nginx Annotations Explained

-   `kubernetes.io/ingress.class: nginx`: Specifies that this Ingress resource should be managed by the Nginx Ingress controller.
-   `cert-manager.io/cluster-issuer`: (Optional) Alternative to manual `Certificate` creation.
-   `nginx.ingress.kubernetes.io/ssl-redirect: "true"`: Automatically redirects any HTTP requests to HTTPS.
-   `nginx.ingress.kubernetes.io/proxy-buffering: "on"`: Enables response buffering, which can be suitable for dashboard loading.
-   `nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"`: (Optional, Uncomment if needed) Use this if your Grafana *service* itself is configured to listen on HTTPS. If Grafana service listens on HTTP (common behind an ingress), this is not needed.

## Validation

To validate that the HTTPS setup is working correctly:

1.  **Verify TLS Secret:** Check if the TLS secret has been created successfully.
    ```bash
    kubectl get secret grafana-tls -n grafana # Adjust namespace if needed
    ```
    You should see the `grafana-tls` secret listed.

2.  **Check Ingress Status:** Inspect the Nginx ingress resource.
    ```bash
    kubectl describe ingress grafana-ingress -n grafana # Adjust namespace if needed
    ```
    Look for events, check the `TLS` section, and ensure an IP address/hostname is assigned.

3.  **Test HTTPS Access:** Use `curl` or a web browser to access your Grafana instance via HTTPS using the correct DNS name (`grafana.local` in this example).
    ```bash
    # Test Grafana access
    # Use -k if using a self-signed certificate
    curl -v -k https://grafana.local
    ```
    Check for the Grafana login page or dashboard content and ensure the connection is secure (check browser padlock or `curl` TLS details) without certificate errors (if using a trusted CA).


![image](https://github.com/user-attachments/assets/2232f92e-7518-41c4-95c8-565576311e6a)


## References

-   [Grafana Documentation](https://grafana.com/docs/grafana/latest/)
-   [Running Grafana in Kubernetes](https://grafana.com/docs/grafana/latest/setup-grafana/installation/kubernetes/)
-   [cert-manager Documentation](https://cert-manager.io/docs/)
-   [Nginx Ingress Controller Documentation](https://kubernetes.github.io/ingress-nginx/)
-   [Kubernetes Ingress Documentation](https://kubernetes.io/docs/concepts/services-networking/ingress/)