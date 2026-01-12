# Day-2 Operations Guide

This guide covers common operational tasks for managing the K8s platform.

## Table of Contents

- [Accessing Services](#accessing-services)
- [ArgoCD Operations](#argocd-operations)
- [Vault Operations](#vault-operations)
- [Gitea Operations](#gitea-operations)
- [Certificate Management](#certificate-management)
- [Monitoring & Alerting](#monitoring--alerting)
- [Backup & Recovery](#backup--recovery)
- [Scaling](#scaling)
- [Updates & Upgrades](#updates--upgrades)
- [Troubleshooting](#troubleshooting)

---

## Accessing Services

### Using Kubeconfig

```bash
# From the Ansible controller
export KUBECONFIG=/path/to/k8s-cluster-setup/kubeconfig-k3s-server.yaml
kubectl get nodes
```

### Port Forwarding

```bash
# ArgoCD (if ingress is down)
kubectl port-forward svc/argocd-server -n argocd 8080:80

# Vault
kubectl port-forward svc/vault-external -n vault 8200:80

# Grafana
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
```

### SSH to Server

```bash
ssh fedora@your-server-ip

# View Docker containers
docker ps

# View credentials
sudo cat /opt/bootstrap/credentials/argocd-admin.txt
```

---

## ArgoCD Operations

### Login to ArgoCD CLI

```bash
# Install CLI
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd

# Login
argocd login argocd.example.com --username admin --password 'your-password'
```

### Common Commands

```bash
# List applications
argocd app list

# Sync an application
argocd app sync <app-name>

# Get application details
argocd app get <app-name>

# View application logs
argocd app logs <app-name>

# Rollback application
argocd app rollback <app-name> <revision>

# Delete application (careful!)
argocd app delete <app-name>
```

### Add a New Application

1. Create application manifest in `gitops/apps/`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: http://gitea.gitea.svc:3000/gitea_admin/my-app.git
    targetRevision: HEAD
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: my-app
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

2. Commit and push to gitops repo
3. ArgoCD will automatically sync

---

## Vault Operations

### Access Vault CLI

```bash
# On the server
export VAULT_ADDR=http://127.0.0.1:8200
export VAULT_TOKEN=$(sudo cat /opt/bootstrap/credentials/vault-keys.json | jq -r '.root_token')
```

### Common Commands

```bash
# Check status
vault status

# List secrets
vault kv list secret/

# Get a secret
vault kv get secret/gitea/admin

# Put a secret
vault kv put secret/myapp/config username=admin password=secret

# Delete a secret
vault kv delete secret/myapp/config
```

### Create a New Secret for an Application

1. Store in Vault:
```bash
vault kv put secret/myapp/database \
  username=myapp \
  password=$(openssl rand -base64 24)
```

2. Create ExternalSecret:
```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: myapp-database
  namespace: myapp
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: vault-backend
  target:
    name: myapp-database-secret
  data:
    - secretKey: DB_USERNAME
      remoteRef:
        key: secret/data/myapp/database
        property: username
    - secretKey: DB_PASSWORD
      remoteRef:
        key: secret/data/myapp/database
        property: password
```

### Rotate Root Token

```bash
# Generate new root token
vault operator generate-root -init

# Follow the prompts with unseal keys

# Revoke old token
vault token revoke <old-token>
```

### Manual Unseal (if auto-unseal fails)

```bash
sudo /opt/bootstrap/vault-unseal.sh
```

---

## Gitea Operations

### Access Gitea CLI

```bash
docker exec -it gitea bash
gitea --help
```

### Common Commands

```bash
# Create user
docker exec -it gitea gitea admin user create \
  --username newuser \
  --password password123 \
  --email user@example.com

# List users
docker exec -it gitea gitea admin user list

# Reset password
docker exec -it gitea gitea admin user change-password \
  --username admin \
  --password newpassword
```

### Create Repository via API

```bash
curl -X POST "https://gitea.example.com/api/v1/user/repos" \
  -H "Authorization: token $(cat /opt/bootstrap/credentials/gitea-token.txt)" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "new-repo",
    "private": false,
    "auto_init": true
  }'
```

---

## Certificate Management

### Check Certificate Status

```bash
# List all certificates
kubectl get certificates -A

# Describe a certificate
kubectl describe certificate gitea-tls -n gitea

# Check certificate details
kubectl get secret gitea-tls -n gitea -o jsonpath='{.data.tls\.crt}' | \
  base64 -d | openssl x509 -text -noout
```

### Force Certificate Renewal

```bash
# Delete the certificate secret (cert-manager will recreate)
kubectl delete secret gitea-tls -n gitea

# Or delete and recreate the Certificate resource
kubectl delete certificate gitea-tls -n gitea
# ArgoCD will recreate it
```

### Check ACME Challenges

```bash
kubectl get challenges -A
kubectl describe challenge <challenge-name> -n <namespace>
```

---

## Monitoring & Alerting

### Access Prometheus

```bash
# Port forward if needed
kubectl port-forward svc/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090
```

### Common PromQL Queries

```promql
# Node CPU usage
100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Node memory usage
100 * (1 - ((node_memory_MemAvailable_bytes) / (node_memory_MemTotal_bytes)))

# Pod restart count
sum(kube_pod_container_status_restarts_total) by (pod, namespace)

# ArgoCD sync status
argocd_app_info{sync_status!="Synced"}
```

### Grafana Dashboards

Default dashboards included:
- Kubernetes Cluster Overview
- Node Exporter
- ArgoCD (if dashboard is added)

### Add Custom Alerting Rules

Create in `gitops/manifests/monitoring/`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: custom-alerts
  namespace: monitoring
spec:
  groups:
    - name: custom
      rules:
        - alert: HighCPUUsage
          expr: 100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "High CPU usage detected"
```

---

## Backup & Recovery

### Backup Vault

```bash
# Export secrets
export VAULT_ADDR=http://127.0.0.1:8200
export VAULT_TOKEN=<root-token>

vault kv list -format=json secret/ | jq -r '.[]' | while read key; do
  vault kv get -format=json secret/$key > backup-$key.json
done
```

### Backup Gitea

```bash
docker exec -it gitea bash -c 'gitea dump -c /etc/gitea/app.ini'
docker cp gitea:/data/gitea-dump-*.zip ./
```

### Backup Kubernetes Resources

```bash
# Export all resources
kubectl get all -A -o yaml > k8s-backup.yaml

# Or use Velero (if installed)
velero backup create full-backup
```

### Backup Credentials

```bash
# Copy from server
scp fedora@server:/opt/bootstrap/credentials/* ./backup/
```

---

## Scaling

### Horizontal Scaling (Add Nodes)

K3s supports adding worker nodes:

```bash
# On master, get token
sudo cat /var/lib/rancher/k3s/server/node-token

# On worker
curl -sfL https://get.k3s.io | K3S_URL=https://<master-ip>:6443 K3S_TOKEN=<token> sh -
```

### Vertical Scaling (Increase Resources)

Update resource limits in `group_vars/all.yml` and rerun playbook, or edit deployments:

```bash
kubectl edit deployment argocd-server -n argocd
```

---

## Updates & Upgrades

### Update K3s

```bash
# On the server
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.30.0+k3s1 sh -
```

### Update Helm Charts

Update versions in `group_vars/all.yml`:
- `cert_manager_version`
- `argocd_version`
- `external_secrets_version`
- `prometheus_stack_version`

Then rerun the playbook:
```bash
ansible-playbook playbook.yml --tags gitops
```

### Update Docker Images

```bash
docker pull gitea/gitea:1.22
docker pull hashicorp/vault:1.16

cd /opt/bootstrap
docker compose up -d
```

---

## Troubleshooting

### Check System Health

```bash
# K3s
sudo systemctl status k3s
sudo journalctl -u k3s -f

# Docker
docker ps
docker logs gitea
docker logs vault
```

### Check Pod Logs

```bash
# ArgoCD
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-server -f

# cert-manager
kubectl logs -n cert-manager -l app=cert-manager -f

# External Secrets
kubectl logs -n external-secrets -l app.kubernetes.io/name=external-secrets -f
```

### Debug DNS Issues

```bash
# Test DNS resolution
kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup kubernetes.default

# Check CoreDNS
kubectl logs -n kube-system -l k8s-app=kube-dns
```

### Debug Network Issues

```bash
# Check network policies
kubectl get networkpolicies -A

# Test connectivity
kubectl run -it --rm debug --image=nicolaka/netshoot --restart=Never -- bash
# Then: curl http://service.namespace.svc.cluster.local
```

### Reset ArgoCD Admin Password

```bash
# Generate new bcrypt hash
NEW_PASSWORD="your-new-password"
HASH=$(htpasswd -nbBC 10 "" "$NEW_PASSWORD" | tr -d ':\n' | sed 's/$2y/$2a/')

# Update secret
kubectl patch secret argocd-secret -n argocd \
  -p '{"stringData": {"admin.password": "'$HASH'", "admin.passwordMtime": "'$(date +%FT%T%Z)'"}}'
```

### Force ArgoCD Sync

```bash
# Via CLI
argocd app sync <app-name> --force

# Via kubectl
kubectl patch application <app-name> -n argocd --type merge -p '{"operation": {"initiatedBy": {"username": "admin"}, "sync": {"prune": true}}}'
```
