# Troubleshooting Guide

Common issues and solutions for the K8s platform.

## Quick Diagnostics

```bash
# Overall cluster health
kubectl get nodes
kubectl get pods -A | grep -v Running

# Service status
kubectl get svc -A
kubectl get ingress -A

# Certificate status
kubectl get certificates -A
kubectl get challenges -A
```

---

## K3s Issues

### K3s Won't Start

**Symptoms:** `systemctl status k3s` shows failed

**Solutions:**
```bash
# Check logs
sudo journalctl -u k3s -n 100

# Common issues:
# 1. Port 6443 in use
sudo lsof -i :6443

# 2. SELinux blocking
sudo setenforce 0  # Temporary
# Or install proper policies

# 3. Disk space
df -h

# 4. Memory
free -h
```

### Kubectl Connection Refused

**Symptoms:** `The connection to the server localhost:6443 was refused`

**Solutions:**
```bash
# Check if K3s is running
sudo systemctl status k3s

# Verify kubeconfig
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
kubectl get nodes

# For remote access, use the correct IP
export KUBECONFIG=./kubeconfig-k3s-server.yaml
```

---

## Docker Bootstrap Issues

### Containers Won't Start

**Symptoms:** `docker ps` shows no gitea/vault containers

**Solutions:**
```bash
# Check docker-compose
cd /opt/bootstrap
docker compose ps
docker compose logs

# Restart containers
docker compose down
docker compose up -d

# Check disk space for volumes
df -h /var/lib/docker
```

### Vault Sealed After Restart

**Symptoms:** Vault returns 503, shows "sealed" status

**Solutions:**
```bash
# Check seal status
curl http://127.0.0.1:8200/v1/sys/seal-status | jq

# Manual unseal
sudo /opt/bootstrap/vault-unseal.sh

# Check auto-unseal service
sudo systemctl status vault-unseal
sudo journalctl -u vault-unseal

# If keys file is missing
sudo cat /opt/bootstrap/credentials/vault-keys.json
```

### Gitea 502 Bad Gateway

**Symptoms:** Gitea returns 502 via ingress

**Solutions:**
```bash
# Check Gitea container
docker logs gitea

# Test direct access
curl http://127.0.0.1:3000/api/v1/version

# Check ingress endpoints
kubectl get endpoints gitea-external -n gitea
# Should show the host IP

# Verify host IP in endpoint matches actual IP
hostname -I
```

---

## Certificate Issues

### Certificates Stuck in "Pending"

**Symptoms:** `kubectl get certificates` shows Ready: False

**Solutions:**
```bash
# Check certificate events
kubectl describe certificate <name> -n <namespace>

# Check challenges
kubectl get challenges -A
kubectl describe challenge <name> -n <namespace>

# Common issues:
# 1. DNS not pointing to server
dig +short gitea.example.com
# Should return your server IP

# 2. Port 80 not accessible (needed for HTTP-01)
# From external machine:
curl http://gitea.example.com/.well-known/acme-challenge/test

# 3. Rate limiting (use staging issuer first)
# Check cert-manager logs
kubectl logs -n cert-manager -l app=cert-manager
```

### Certificate Invalid/Self-Signed Warning

**Solutions:**
```bash
# Check which issuer was used
kubectl get certificate <name> -n <namespace> -o yaml | grep issuerRef

# If using staging, switch to production:
kubectl delete certificate <name> -n <namespace>
# Update ingress annotation to use letsencrypt-prod
```

---

## ArgoCD Issues

### Applications Out of Sync

**Symptoms:** ArgoCD shows "OutOfSync" status

**Solutions:**
```bash
# Check sync status
argocd app get <app-name>

# Force sync
argocd app sync <app-name> --force

# If prune is needed
argocd app sync <app-name> --prune

# Check for sync errors
kubectl describe application <app-name> -n argocd
```

### Cannot Connect to Git Repository

**Symptoms:** ArgoCD shows repository connection error

**Solutions:**
```bash
# Test repository access from ArgoCD pod
kubectl exec -it deploy/argocd-repo-server -n argocd -- bash
git ls-remote http://10.x.x.x:3000/gitea_admin/gitops.git

# Check repository secret
kubectl get secret gitea-repo-creds -n argocd -o yaml

# Update credentials if needed
kubectl delete secret gitea-repo-creds -n argocd
# Re-run argocd role or create manually
```

### ArgoCD UI Not Accessible

**Solutions:**
```bash
# Check ArgoCD pods
kubectl get pods -n argocd

# Check ingress
kubectl get ingress -n argocd
kubectl describe ingress argocd-ingress -n argocd

# Port forward as workaround
kubectl port-forward svc/argocd-server -n argocd 8080:80
# Access http://localhost:8080
```

---

## External Secrets Issues

### Secrets Not Syncing

**Symptoms:** K8s secrets not created from Vault

**Solutions:**
```bash
# Check ClusterSecretStore status
kubectl get clustersecretstore vault-backend -o yaml

# Check ExternalSecret status
kubectl get externalsecret -A
kubectl describe externalsecret <name> -n <namespace>

# Test Vault connectivity from ESO pod
kubectl exec -it deploy/external-secrets -n external-secrets -- sh
wget -qO- http://10.x.x.x:8200/v1/sys/health

# Verify Vault token is valid
kubectl get secret vault-token -n external-secrets -o jsonpath='{.data.token}' | base64 -d
# Test with that token
curl -H "X-Vault-Token: <token>" http://10.x.x.x:8200/v1/secret/data/test
```

---

## Network Policy Issues

### Pods Can't Communicate

**Symptoms:** Connection timeouts between services

**Solutions:**
```bash
# Check network policies
kubectl get networkpolicies -n <namespace>

# Temporarily allow all (for debugging only!)
kubectl delete networkpolicy default-deny-all -n <namespace>

# Check pod labels match policy selectors
kubectl get pods -n <namespace> --show-labels

# Test connectivity
kubectl run -it --rm debug --image=nicolaka/netshoot -- bash
# Then: curl http://service.namespace.svc.cluster.local
```

---

## Monitoring Issues

### Prometheus Not Scraping

**Symptoms:** No metrics in Prometheus

**Solutions:**
```bash
# Check ServiceMonitor
kubectl get servicemonitor -A

# Check Prometheus targets
kubectl port-forward svc/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090
# Visit http://localhost:9090/targets

# Verify service has correct labels
kubectl get svc <service> -n <namespace> --show-labels
```

### Grafana Dashboard Empty

**Solutions:**
```bash
# Check Prometheus data source
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
# Go to Configuration > Data Sources

# Test Prometheus query
# In Grafana, go to Explore, select Prometheus, run: up
```

---

## Performance Issues

### High Memory Usage

```bash
# Check node resources
kubectl top nodes

# Check pod resources
kubectl top pods -A --sort-by=memory

# Identify memory leaks
kubectl get pods -A -o json | jq '.items[] | select(.status.containerStatuses[].restartCount > 5) | .metadata.name'
```

### High CPU Usage

```bash
# Check what's using CPU
kubectl top pods -A --sort-by=cpu

# Scale down non-essential services
kubectl scale deployment <name> -n <namespace> --replicas=0
```

### Disk Space Issues

```bash
# Check disk usage
df -h

# Clean Docker
docker system prune -a

# Clean K3s images
sudo k3s crictl rmi --prune

# Check PVC usage
kubectl get pvc -A
```

---

## Recovery Procedures

### Full Cluster Recovery

If the cluster is completely broken:

```bash
# 1. Save any data from Docker volumes
docker cp gitea:/data ./gitea-backup
docker cp vault:/vault/file ./vault-backup

# 2. Uninstall K3s
/usr/local/bin/k3s-uninstall.sh

# 3. Stop Docker containers
docker stop gitea vault
docker rm gitea vault

# 4. Clean up
rm -rf /opt/bootstrap/*

# 5. Re-run Ansible playbook
ansible-playbook playbook.yml

# 6. Restore data as needed
```

### Restore from Backup

```bash
# Restore Gitea
docker stop gitea
docker run --rm -v gitea-data:/data -v $(pwd):/backup alpine \
  sh -c "cd /data && tar xzf /backup/gitea-backup.tar.gz"
docker start gitea

# Restore Vault (secrets only)
export VAULT_ADDR=http://127.0.0.1:8200
export VAULT_TOKEN=<token>
for f in vault-secret-*.json; do
  key=$(echo $f | sed 's/vault-secret-//;s/.json//')
  vault kv put secret/$key @$f
done
```

---

## Getting Help

If issues persist:

1. **Check logs thoroughly:**
   ```bash
   kubectl logs -n <namespace> <pod> --previous
   journalctl -u k3s -n 500
   docker logs <container>
   ```

2. **Enable debug logging:**
   ```bash
   # K3s
   sudo systemctl edit k3s
   # Add: Environment="K3S_DEBUG=true"
   
   # ArgoCD
   kubectl patch configmap argocd-cmd-params-cm -n argocd --type merge \
     -p '{"data":{"server.log.level":"debug"}}'
   ```

3. **Collect diagnostic bundle:**
   ```bash
   kubectl cluster-info dump > cluster-dump.txt
   kubectl get events -A --sort-by='.lastTimestamp' > events.txt
   ```
