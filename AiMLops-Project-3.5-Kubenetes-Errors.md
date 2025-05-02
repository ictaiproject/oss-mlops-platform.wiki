# Kubernetes Errors Analysis

## OSS MLOps Platform – Error Diagnosis Report

This document outlines the key issues encountered during the setup of the OSS MLOps Platform and explains the topics you should understand to diagnose and resolve these problems.

---

## 1. Kubernetes Configuration Errors

### ❌ Error 1: `CLUSTER_NAME: unbound variable`

#### 🔍 Description
```bash
./setup.sh: line 33: CLUSTER_NAME: unbound variable
```

#### 🧾 Cause
This happens because the `CLUSTER_NAME` variable is used in the script but is not defined in the sourced `config.env` file.

#### ✅ Resolution
Ensure `CLUSTER_NAME` is defined in `config.env` like so:
```bash
CLUSTER_NAME=my-cluster
```

### ❌ Error 2: Kustomize Path Resolution Failures

#### 🔍 Description
```bash
Error: accumulating resources: accumulation err='accumulating resources from '../../apps/pipeline/upstream/env/platform-agnostic-emissary': must resolve to a file'
```

#### 🧾 Cause
This error arises from broken paths in `kustomize` manifests. The paths referenced do not exist, possibly due to:
- An incomplete Kubeflow manifest repository
- Misplaced `deployment` directory
- Incorrect relative paths in kustomization files

#### ✅ Resolution
Check whether the Kubeflow manifests are cloned completely and placed in:
```bash
deployment/kubeflow/manifests/
```
If not, you can fix it by cloning the manifests from the official repo:
```bash
git clone https://github.com/kubeflow/manifests.git deployment/kubeflow/manifests
```

### ❌ Error 3: Missing `ssl-config` ConfigMap

#### 🔍 Description
```bash
nothing selected by ConfigMap.[noVer].[noGrp]/ssl-config.[noNs]
```

#### 🧾 Cause
The Kubernetes ConfigMap named `ssl-config` is required but is missing. This often means:
- The script `Kubernetes_ssl_configmap_creation.sh` or `User_ssl_details.sh` wasn't run
- The ConfigMap was not applied correctly

#### ✅ Resolution
Manually verify the ConfigMap:
```bash
kubectl get configmap ssl-config --all-namespaces
```

If it's missing, re-run the script:
```bash
bash scripts/Kubernetes_ssl_configmap_creation.sh
```

## 2. Certificate Manager Issues

### ❌ Error 1: Webhook TLS Trust Error

#### 🔍 Description
```
Error from server (InternalError): error when creating "...letsclusterissuer.yaml": Internal error occurred: failed calling webhook "webhook.cert-manager.io": failed to call webhook: Post "https://cert-manager-webhook.cert-manager.svc:443/mutate?timeout=10s": x509: certificate signed by unknown authority
```

#### 🧾 Cause
Cert-manager webhook was re-enabled before the webhook pod became ready and its certificate was trusted by the Kubernetes API server.

#### ✅ Resolution
Add a proper wait condition before applying ClusterIssuer resources:
```bash
echo "Waiting for cert-manager webhook to be ready..."
kubectl wait --for=condition=ready pod -l app=webhook -n cert-manager --timeout=300s
```

### ❌ Error 2: Warnings While Applying SSL Provider Resources

#### 🔍 Description
```
WARNING: Failed to apply letsclusterissuer.yaml, will retry later...
WARNING: Failed to apply letscertificate.yaml, will retry later...
```

#### 🧾 Cause
Same webhook TLS issue as above, causing temporary failures that the script attempts to recover from.

#### ✅ Resolution
Use a more reliable wait mechanism and validate that the webhook is fully operational:
```bash
# Wait for webhook to be ready
kubectl wait --for=condition=ready pod -l app=webhook -n cert-manager --timeout=300s

# Ensure admission webhook is configured
kubectl get validatingwebhookconfiguration cert-manager-webhook -o jsonpath='{.webhooks[0].clientConfig}' | grep caBundle

# Sleep a bit more to ensure any caches are updated
sleep 10
```

## 3. Kustomize Configuration Issues

### ❌ Error 1: Kustomize Directory Resolution Error

#### 🔍 Description
```
Error: accumulating resources: accumulation err='accumulating resources from '../../mlflow/env/local': '/home/ubuntu/oss-mlops-platform/deployment/mlflow/env/local' must resolve to a file'
```

#### 🧾 Cause
Kustomize expected a file (likely `kustomization.yaml`), but found a directory or non-existent path.

#### ✅ Resolution
Ensure the referenced path contains a valid `kustomization.yaml` file:
```bash
# Check if file exists
ls -la /home/ubuntu/oss-mlops-platform/deployment/mlflow/env/local/kustomization.yaml

# If not, create it with basic structure:
mkdir -p /home/ubuntu/oss-mlops-platform/deployment/mlflow/env/local/
cat > /home/ubuntu/oss-mlops-platform/deployment/mlflow/env/local/kustomization.yaml << EOF
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- ../../base
EOF
```

### ❌ Error 2: Nested Accumulation Resolution Failure

#### 🔍 Description
```
recursed accumulation of path '/home/ubuntu/oss-mlops-platform/deployment/mlflow/base'
```

#### 🧾 Cause
One of the nested `kustomization.yaml` paths was broken, likely due to invalid structure or missing files.

#### ✅ Resolution
Check the entire dependency chain of kustomization files:
```bash
find /home/ubuntu/oss-mlops-platform/deployment -name kustomization.yaml -exec grep -l "mlflow/base" {} \;
```

Then validate each file to ensure it references existing resources.

### ❌ Error 3: Field Missing in Kustomize Replacement

#### 🔍 Description
```
unable to find field "metadata.annotations.cert-manager.io/cluster-issuer" in replacement target
```

#### 🧾 Cause
A `replacements` directive in `kustomization.yaml` tried to update a field that doesn't exist in the resource.

#### ✅ Resolution
Check the replacement configuration and ensure the target field exists or modify the kustomize file:
```bash
# Find where this replacement is defined
grep -r "cert-manager.io/cluster-issuer" --include="kustomization.yaml" /home/ubuntu/oss-mlops-platform/

# Then check if the target resource actually has this annotation
# You might need to modify the kustomization.yaml to create the annotation first:
patches:
- patch: |-
    - op: add
      path: /metadata/annotations
      value:
        cert-manager.io/cluster-issuer: ""
  target:
    kind: Ingress
```

## Topics to Understand for Kubernetes & MLOps Platform Setup

### 1. Kubernetes Resource Application Order
- **Why it matters**: Dependencies between Kubernetes resources require careful ordering
- **Key concepts**: 
  - CRDs must be installed before instances of those custom resources
  - Webhooks need time to be ready before they process requests
  - Namespaces must exist before resources are created in them
- **Best practice**: Use `kubectl wait` to ensure readiness before proceeding

### 2. Cert-Manager and TLS in Kubernetes
- **Components**:
  - Certificate issuers (LetsEncrypt, self-signed)
  - CRDs for Certificate and Issuer resources
  - Admission webhooks for validation
- **Common pitfalls**:
  - Webhook trust issues (x509 errors)
  - DNS-01 vs HTTP-01 challenge differences
  - Certificate renewal and storage

### 3. Kustomize Structure and Organization
- **Concepts**:
  - Base vs overlay structure
  - Resource accumulation and transformation
  - Patching and variable substitution
- **Best practices**:
  - Validate kustomize builds with `--dry-run`
  - Use consistent path structures
  - Understand resource reference resolution

### 4. ConfigMap and Secret Management
- **Approaches**:
  - Direct creation vs. generator-based
  - Secret encryption and security
  - ConfigMap volumes vs environment variables
- **Best practices**:
  - Keep sensitive data out of ConfigMaps
  - Validate ConfigMap existence before referencing
  - Consider using sealed-secrets or external secret stores

### 5. MLOps Platform Architecture
- **Components**:
  - Training infrastructure (Ray)
  - Model registry (MLflow)
  - Pipeline orchestration (Kubeflow)
  - Data versioning
- **Integration points**:
  - Identity and access management
  - Shared storage considerations
  - Cross-component communication

### 6. Kubernetes Debugging Techniques
- **Tools**:
  - `kubectl describe` for detailed resource information
  - `kubectl logs` for container logs
  - `kubectl events` for cluster events
- **Methodologies**:
  - Start with pod status and events
  - Check dependent resources
  - Validate network policies and service connectivity

### 7. Idempotent Installation Scripts
- **Principles**:
  - Scripts should be safely re-runnable
  - Failed partial installations should be cleanly handled
  - Pre-flight checks prevent known issues
- **Techniques**:
  - Use `kubectl apply` instead of `create`
  - Check resource existence before operations
  - Implement proper retry logic with backoff

## Conclusion

Understanding these key topics will help you diagnose and resolve the issues encountered in your MLOps platform setup. The most critical concepts involve proper ordering of resource application, handling webhook-based validation correctly, and ensuring your Kustomize structure is properly organized.
