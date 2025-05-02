
# Kubernetes and Kustomize Setup - Error Reference Guide

This document summarizes common errors encountered during the Kubernetes SSL and deployment setup process, with explanations and troubleshooting guidance.

---

## ❌ Error: `The connection to the server localhost:8080 was refused`

**Cause:**
Kubernetes is trying to connect to a default kubeconfig pointing at `localhost:8080`, but no cluster is running at that address.

**Fix:**
1. **Check current context**:
   ```bash
   kubectl config get-contexts
   ```

2. **Switch to a valid cluster context**:
   ```bash
   kubectl config use-context <your-context-name>
   ```

3. **If you're using Kind (local)**:
   - Make sure the cluster is running:
     ```bash
     kind get clusters
     ```
   - If not, create it:
     ```bash
     kind create cluster --name oss-mlops
     ```

4. **If deploying to a cloud cluster**, ensure:
   - It's running and accessible.
   - Your kubeconfig is properly configured (e.g., via `aws eks update-kubeconfig` or GKE/GCP tools).

---

## ❌ Error: `HEAD detached from <commit>` during `git commit`

**Cause:**
You are in a detached HEAD state (not on any branch), so `git commit` will not persist to a meaningful branch.

**Fix:**
1. Create or switch to a branch:
   ```bash
   git checkout -b your-branch-name
   ```
2. Then commit:
   ```bash
   git commit -m "Script file created for the HTTPS"
   ```

---

## ❌ Issue: Kustomize dynamic overlay selection not working

**Cause:**
Kustomize does not support direct dynamic conditional logic (e.g., from `config.env`) to include one overlay (`letsencrypt` or `zerossl`) automatically.

**Fix/Workaround:**
Use a Bash script to:
1. Read the value from `config.env`.
2. Use `kubectl kustomize overlays/<selected>` to build and apply the correct overlay.

---

## ❌ Question: Can a single ConfigMap work across multiple namespaces?

**Answer:**
No — ConfigMaps are namespace-scoped. You need one per namespace unless you're patching only in one namespace or referencing it indirectly (e.g., duplicating its values during templating).

---

## ❌ Common Mistake: Misunderstanding `patchesStrategicMerge` behavior

**Clarification:**
- `patchesStrategicMerge` is **static** — it includes patch files listed *at the time of Kustomization build*.
- It cannot dynamically load based on `config.env`. You must structure overlays accordingly and select the correct one before applying.

**Solution:**
Use folder structure like:
```
overlays/
├── letsencrypt/
└── zerossl/
```
Then select with:
```bash
kubectl kustomize overlays/letsencrypt | kubectl apply -f -
```

---

## ❌ Helm and Kustomize integration confusion

**Clarification:**
You can render Helm charts using:
```bash
helm template <chart> > rendered.yaml
```

Then include that YAML in your Kustomize `resources:` list or treat it as part of a base.

---

## 🧩 Related Notes

- Always check `kubectl cluster-info` to confirm your Kubernetes client is connected.
- Avoid referencing resources from another namespace without explicitly configuring them.
- Kustomize is declarative — scripting is the only clean way to introduce conditional behavior.

---

**Last Updated:** 2025-05-02  
**Author:** Ayush Ghimire (generated with help from ChatGPT)
