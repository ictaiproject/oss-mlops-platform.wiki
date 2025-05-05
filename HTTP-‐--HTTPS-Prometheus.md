# Prometheus: Transition from HTTP to HTTPS

This document explains the implementation of HTTPS for Prometheus using Kubernetes resources, `cert-manager`, and an Nginx ingress controller.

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

To enhance security, Prometheus's communication protocol was transitioned from HTTP to HTTPS. This was achieved by leveraging Kubernetes resources, specifically `cert-manager` for automated certificate management and an Nginx ingress controller for handling TLS termination and traffic routing to the Prometheus service.

## Purpose

Securing Prometheus with HTTPS ensures that all communication, including access to the web UI, API queries (e.g., from Grafana or clients), and potentially sensitive metric data or configuration details, is encrypted. This protects monitoring data and system access from interception.

## Prerequisites

Before proceeding with the HTTPS setup, ensure the following requirements are met:

-   A running Kubernetes cluster.
-   `cert-manager` installed and configured in the cluster. (This example uses a `ClusterIssuer` named `self-signature-issuer`, ensure you have a suitable issuer configured).
-   An Nginx ingress controller deployed in the cluster.
-   `kubectl` access to the cluster with permissions to manage resources in the namespace where Prometheus is deployed (e.g., `monitoring`).
-   A running Prometheus service within the cluster (e.g., `prometheus-server`).

## Implementation Steps

Follow these steps to configure HTTPS for Prometheus:

### 1. Certificate Issuance

A Kubernetes `Certificate` resource is used to request a TLS certificate from the configured `cert-manager` issuer. This certificate will be stored in a Kubernetes Secret (e.g., `prometheus-tls`) and used by the Ingress controller.

Create a `Certificate` resource definition:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: prometheus-cert
  namespace: monitoring # Adjust namespace if needed
spec:
  secretName: prometheus-tls # Secret where the TLS certificate will be stored
  issuerRef:
    name: self-signature-issuer # Replace with your ClusterIssuer or Issuer name
    kind: ClusterIssuer # Or Issuer, depending on your setup
  dnsNames:
    - prometheus.local # Replace with the actual DNS name for your Prometheus instance
```

Apply this configuration using `kubectl apply -f <filename>.yaml`. `cert-manager` will then attempt to issue the certificate and store it in the `prometheus-tls` secret.

### 2. Ingress Configuration

Configure the Nginx ingress resource to use the TLS certificate and handle HTTPS traffic for Prometheus.

Update or create your `Ingress` resource definition:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: prometheus-ingress
  namespace: monitoring # Adjust namespace if needed
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: self-signature-issuer # Optional: If cert-manager should manage the cert via ingress annotation
    nginx.ingress.kubernetes.io/ssl-redirect: "true" # Enforces HTTPS
    nginx.ingress.kubernetes.io/proxy-buffering: "on"
    # Consider adding backend-protocol annotation if Prometheus service expects HTTPS internally
    # nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
spec:
  tls:
    - hosts:
        - prometheus.local # Must match the dnsName in the Certificate
      secretName: prometheus-tls # Must match the secretName in the Certificate
  rules:
    - host: prometheus.local # Must match the dnsName in the Certificate
      http:
        paths:
          - path: / # Route all paths to Prometheus
            pathType: Prefix # Use Prefix for standard Prometheus routing
            backend:
              service:
                # Adjust to your actual Prometheus service name (e.g., prometheus-server, prometheus-operated)
                name: prometheus-server
                port:
                  # Default Prometheus service port
                  number: 9090
```

Apply this configuration using `kubectl apply -f <filename>.yaml`.

#### Key Nginx Annotations Explained

-   `kubernetes.io/ingress.class: nginx`: Specifies that this Ingress resource should be managed by the Nginx Ingress controller.
-   `cert-manager.io/cluster-issuer`: (Optional) Alternative to manual `Certificate` creation.
-   `nginx.ingress.kubernetes.io/ssl-redirect: "true"`: Automatically redirects any HTTP requests to HTTPS.
-   `nginx.ingress.kubernetes.io/proxy-buffering: "on"`: Enables response buffering.
-   `nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"`: (Optional, Uncomment if needed) Use this only if your Prometheus *service* itself is configured to listen on HTTPS. Typically, TLS termination happens at the ingress, so this is not needed.

## Validation

To validate that the HTTPS setup is working correctly:

1.  **Verify TLS Secret:** Check if the TLS secret has been created successfully.
    ```bash
    kubectl get secret prometheus-tls -n monitoring # Adjust namespace if needed
    ```
    You should see the `prometheus-tls` secret listed.

2.  **Check Ingress Status:** Inspect the Nginx ingress resource.
    ```bash
    kubectl describe ingress prometheus-ingress -n monitoring # Adjust namespace if needed
    ```
    Look for events, check the `TLS` section, and ensure an IP address/hostname is assigned.

3.  **Test HTTPS Access:** Use `curl` or a web browser to access your Prometheus instance's UI via HTTPS using the correct DNS name (`prometheus.local` in this example).
    ```bash
    # Test Prometheus UI access
    # Use -k if using a self-signed certificate
    curl -v -k https://prometheus.local/graph
    ```
    Check for the Prometheus web interface and ensure the connection is secure (check browser padlock or `curl` TLS details) without certificate errors (if using a trusted CA). You should also verify that Grafana (if used) can still query this Prometheus instance using the new HTTPS URL.

![image](https://github.com/user-attachments/assets/d48c803d-7c75-49d0-afe1-fba94da4ffc9)


## References

-   [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
-   [Running Prometheus on Kubernetes](https://prometheus.io/docs/prometheus/latest/installation/kubernetes/)
-   [cert-manager Documentation](https://cert-manager.io/docs/)
-   [Nginx Ingress Controller Documentation](https://kubernetes.github.io/ingress-nginx/)
-   [Kubernetes Ingress Documentation](https://kubernetes.io/docs/concepts/services-networking/ingress/)