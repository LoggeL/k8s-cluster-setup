# Migration Guide: Docker to Kubernetes

This guide covers migrating Gitea and Vault from Docker containers to Kubernetes-native deployments.

## Overview

The Docker-based services are designed as a bootstrap mechanism. Once your cluster is stable, you can migrate to Kubernetes-native deployments for better integration, scalability, and management.

## Prerequisites

- [ ] Kubernetes cluster is stable and healthy
- [ ] ArgoCD is functioning correctly
- [ ] All TLS certificates are issued
- [ ] Backup solution is in place (recommended)

---

## Phase 4a: Migrate Vault to Kubernetes

### Step 1: Backup Docker Vault

```bash
# SSH to your server
ssh fedora@your-server

# Export Vault data
export VAULT_ADDR=http://127.0.0.1:8200
export VAULT_TOKEN=$(cat /opt/bootstrap/credentials/vault-keys.json | jq -r '.root_token')

# Create snapshot (if using Raft storage)
# Note: File storage doesn't support snapshots, so we'll export secrets
vault secrets list -format=json > /opt/bootstrap/vault-secrets-list.json

# Export all KV secrets
vault kv list -format=json secret/ > /opt/bootstrap/vault-kv-list.json
for key in $(vault kv list -format=json secret/ | jq -r '.[]'); do
    vault kv get -format=json secret/$key > /opt/bootstrap/vault-export-$key.json
done
```

### Step 2: Enable K8s Vault Application

Edit `gitops/apps/vault-k8s.yml`:

```yaml
# Change from:
global:
  enabled: false
server:
  enabled: false

# To:
global:
  enabled: true
server:
  enabled: true
```

Commit and push to Gitea:

```bash
cd /path/to/gitops
git add apps/vault-k8s.yml
git commit -m "Enable Kubernetes Vault deployment"
git push origin main
```

### Step 3: Wait for K8s Vault to Deploy

```bash
# Watch ArgoCD sync
kubectl get applications -n argocd -w

# Wait for Vault pod
kubectl get pods -n vault -w
```

### Step 4: Initialize K8s Vault

```bash
# Initialize the new Vault
kubectl exec -it vault-0 -n vault -- vault operator init

# Save the new keys securely!
# Unseal the new Vault
kubectl exec -it vault-0 -n vault -- vault operator unseal <key1>
kubectl exec -it vault-0 -n vault -- vault operator unseal <key2>
kubectl exec -it vault-0 -n vault -- vault operator unseal <key3>
```

### Step 5: Restore Secrets

```bash
# Port-forward to new Vault
kubectl port-forward svc/vault -n vault 8201:8200 &

# Set environment
export VAULT_ADDR=http://127.0.0.1:8201
export VAULT_TOKEN=<new-root-token>

# Enable KV engine
vault secrets enable -path=secret kv-v2

# Restore secrets
for file in /opt/bootstrap/vault-export-*.json; do
    key=$(basename $file .json | sed 's/vault-export-//')
    data=$(cat $file | jq -r '.data.data')
    echo "$data" | vault kv put secret/$key -
done
```

### Step 6: Update External Secrets

Update the ClusterSecretStore to point to K8s Vault:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: vault-backend
spec:
  provider:
    vault:
      server: "http://vault.vault.svc.cluster.local:8200"
      path: secret
      version: v2
      auth:
        kubernetes:
          mountPath: kubernetes
          role: external-secrets
```

### Step 7: Cutover

```bash
# Verify K8s Vault is working
kubectl exec -it vault-0 -n vault -- vault status

# Stop Docker Vault
ssh fedora@your-server
docker stop vault

# Update the Ingress to point to K8s Vault
# (This should happen automatically via ArgoCD)
```

### Step 8: Cleanup

```bash
# After verifying everything works (wait 24-48 hours)
docker rm vault
# Keep the volume for backup: docker volume rm vault-data
```

---

## Phase 4b: Migrate Gitea to Kubernetes

### Step 1: Backup Docker Gitea

```bash
# SSH to your server
ssh fedora@your-server

# Create Gitea backup
docker exec -it gitea bash -c 'gitea dump -c /etc/gitea/app.ini'

# The dump will be in /data/gitea-dump-*.zip
docker cp gitea:/data/gitea-dump-*.zip /opt/bootstrap/
```

### Step 2: Create Gitea Admin Secret

Before enabling K8s Gitea, create the admin secret:

```bash
# Create the secret from Vault
kubectl create namespace gitea

kubectl create secret generic gitea-admin-secret \
  --namespace gitea \
  --from-literal=username=gitea_admin \
  --from-literal=password='YOUR_PASSWORD'
```

Or use External Secrets:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: gitea-admin-secret
  namespace: gitea
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: vault-backend
  target:
    name: gitea-admin-secret
    creationPolicy: Owner
  data:
    - secretKey: username
      remoteRef:
        key: secret/data/gitea/admin
        property: username
    - secretKey: password
      remoteRef:
        key: secret/data/gitea/admin
        property: password
```

### Step 3: Enable K8s Gitea Application

Edit `gitops/apps/gitea-k8s.yml`:

```yaml
# Change from:
replicaCount: 0

# To:
replicaCount: 1
```

Commit and push:

```bash
git add apps/gitea-k8s.yml
git commit -m "Enable Kubernetes Gitea deployment"
git push origin main
```

### Step 4: Wait for K8s Gitea to Deploy

```bash
kubectl get pods -n gitea -w
```

### Step 5: Restore Gitea Data

```bash
# Copy backup to pod
kubectl cp /opt/bootstrap/gitea-dump-*.zip gitea-0:/tmp/ -n gitea

# Restore
kubectl exec -it gitea-0 -n gitea -- bash
cd /tmp
unzip gitea-dump-*.zip
# Follow Gitea restore documentation
```

### Step 6: Update ArgoCD Repository

Update ArgoCD to use the K8s Gitea:

```bash
# Get current repo config
kubectl get secret gitea-repo-creds -n argocd -o yaml

# Update the URL
kubectl patch secret gitea-repo-creds -n argocd --type='json' -p='[
  {"op": "replace", "path": "/stringData/url", "value": "http://gitea-http.gitea.svc.cluster.local:3000/gitea_admin/gitops.git"}
]'
```

### Step 7: Cutover

```bash
# Verify K8s Gitea is working
kubectl port-forward svc/gitea-http -n gitea 3001:3000 &
curl http://localhost:3001/api/v1/version

# Stop Docker Gitea
ssh fedora@your-server
docker stop gitea
```

### Step 8: Cleanup

```bash
# After verifying everything works (wait 24-48 hours)
docker rm gitea
# Keep the volume for backup
```

---

## Rollback Procedure

If migration fails:

### Rollback Vault

```bash
# Start Docker Vault
docker start vault

# Unseal
/opt/bootstrap/vault-unseal.sh

# Disable K8s Vault in GitOps
# Edit gitops/apps/vault-k8s.yml: set enabled: false

# Update ClusterSecretStore back to Docker Vault
```

### Rollback Gitea

```bash
# Start Docker Gitea
docker start gitea

# Update ArgoCD repo URL back to Docker Gitea

# Disable K8s Gitea in GitOps
# Edit gitops/apps/gitea-k8s.yml: set replicaCount: 0
```

---

## Post-Migration Cleanup

After successful migration and verification period:

```bash
# Remove Docker containers
docker rm vault gitea

# Remove Docker volumes (AFTER confirming backups)
docker volume rm bootstrap-net_vault-data bootstrap-net_gitea-data

# Remove bootstrap directory (optional, keep for reference)
# rm -rf /opt/bootstrap

# Remove Docker bootstrap role from future playbook runs
# Add skip tag or remove role from playbook
```

---

## Verification Checklist

### Vault Migration
- [ ] K8s Vault is unsealed and healthy
- [ ] All secrets are accessible
- [ ] External Secrets are syncing
- [ ] ArgoCD can authenticate (if using Vault auth)
- [ ] Applications can access secrets

### Gitea Migration
- [ ] K8s Gitea is accessible
- [ ] All repositories are present
- [ ] ArgoCD can sync from K8s Gitea
- [ ] Webhooks are functioning
- [ ] SSH access works (if configured)

### Final Verification
- [ ] All ArgoCD applications are synced
- [ ] Monitoring shows healthy metrics
- [ ] TLS certificates are valid
- [ ] No errors in logs
