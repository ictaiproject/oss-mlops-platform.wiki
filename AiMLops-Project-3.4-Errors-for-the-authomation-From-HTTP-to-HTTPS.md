# OSS MLOps Platform – Error Diagnosis Report

This document outlines the key issues encountered during the setup of the OSS MLOps Platform and offers explanations, causes, and possible resolutions.

---

## ❌ Error 1: `CLUSTER_NAME: unbound variable`

### 🔍 Description
```bash
./setup.sh: line 33: CLUSTER_NAME: unbound variable
```

### 🧾 Cause
This happens because the `CLUSTER_NAME` variable is used in the script but is not defined in the sourced `config.env` file. There was one error in the uninstalled script file that everytime , we do the uninsallation of the project , then it will remove all the variable inside the config.env involving the CLUSTER_NAME also.


### ✅ Resolution
I have updated the uninstall.sh file , where we can the name will not get removed. 


---

## ❌ Error 2: Kustomize Path Resolution Failures

### 🔍 Description
```bash
... must resolve to a file': recursed accumulation of path ...
```

### 🧾 Cause
This error arises from broken paths in `kustomize` manifests. The paths referenced (e.g., `../../apps/pipeline/upstream/env/platform-agnostic-emissary`) do not exist, possibly due to:
- An incomplete Kubeflow manifest repository
- Misplaced `deployment` directory

### ✅ Resolution
Check whether the Kubeflow manifests are cloned completely and placed in:
```bash
deployment/kubeflow/manifests/
```
If not, you can fix it by cloning the manifests from the official repo:
```bash
git clone https://github.com/kubeflow/manifests.git deployment/kubeflow/manifests
```

---

## ❌ Error 3: Missing `ssl-config` ConfigMap

### 🔍 Description
```bash
nothing selected by ConfigMap.[noVer].[noGrp]/ssl-config.[noNs]
```

### 🧾 Cause
The Kubernetes ConfigMap named `ssl-config` is required but is missing. This often means:
- Before running the Project , make sure that u have created a configmap in the Kustomization.
- For example , add these lines inside the mlflow base kustomization.yaml 
```bash 
configMapGenerator:
- name: mlflow-configmap
  envs:
  - config.env
```
- The ConfigMap was not applied correctly

### ✅ Resolution
Manually verify the ConfigMap:
```bash
kubectl get configmap ssl-config --all-namespaces
```

If it's missing, re-run the script:
```bash
bash scripts/Kubernetes_ssl_configmap_creation.sh
```

---

## 🧰 Suggested Tool: `diagnose.sh`

We created a diagnostic script to automate checks for all three errors. See [`diagnose.sh`](diagnose.sh) for details.

---

## 📌 Summary

| Error ID | Issue                                 | Resolution Summary                              |
|----------|----------------------------------------|-------------------------------------------------|
| E1       | `CLUSTER_NAME` unbound                | Add `CLUSTER_NAME` in `config.env`              |
| E2       | Kustomize paths unresolved            | Ensure Kubeflow manifests are correctly cloned  |
| E3       | `ssl-config` ConfigMap missing        | Re-run ConfigMap creation script                |
