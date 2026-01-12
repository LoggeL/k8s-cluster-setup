# K8s Cluster Setup

A comprehensive Ansible playbook for deploying a production-ready Kubernetes platform with GitOps capabilities.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Target Server                                      │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                            K3s Cluster                                  │ │
│  │                                                                         │ │
│  │  ┌─────────────────────────────────────────────────────────────────┐   │ │
│  │  │                    Traefik Ingress (:80/:443)                    │   │ │
│  │  │  *.example.com → TLS termination → Backend services              │   │ │
│  │  └─────────────────────────────────────────────────────────────────┘   │ │
│  │                                                                         │ │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐           │ │
│  │  │  ArgoCD   │  │ Prometheus│  │  Grafana  │  │   cert-   │           │ │
│  │  │           │  │           │  │           │  │  manager  │           │ │
│  │  └───────────┘  └───────────┘  └───────────┘  └───────────┘           │ │
│  │                                                                         │ │
│  │  ┌───────────────────────────────────────────────────────────────────┐ │ │
│  │  │  External Secrets Operator ←──────── HashiCorp Vault (Docker)     │ │ │
│  │  └───────────────────────────────────────────────────────────────────┘ │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │                    Docker Bootstrap Layer (127.0.0.1)                    ││
│  │   ┌────────────────────────┐    ┌────────────────────────┐              ││
│  │   │        Gitea           │    │        Vault           │              ││
│  │   │   (Git Server)         │    │   (Secrets Mgmt)       │              ││
│  │   └────────────────────────┘    └────────────────────────┘              ││
│  └─────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────┘
```

## Components

| Component | Purpose | Namespace |
|-----------|---------|-----------|
| K3s | Lightweight Kubernetes | - |
| Traefik | Ingress controller | kube-system |
| cert-manager | TLS certificate automation | cert-manager |
| Gitea (Docker) | Git repository hosting | - |
| Vault (Docker) | Secrets management | - |
| External Secrets | Vault → K8s secrets sync | external-secrets |
| ArgoCD | GitOps continuous delivery | argocd |
| Prometheus | Metrics collection | monitoring |
| Grafana | Dashboards & visualization | monitoring |

## Prerequisites

### On the Ansible Controller

```bash
# Install Ansible
pip install ansible>=2.14

# Install required collections
cd ansible
ansible-galaxy install -r requirements.yml
```

### On the Target Server

- SSH access with key-based authentication
- User with sudo privileges (default: `fedora`)
- Docker installed
- Ports 80, 443, 6443 accessible

### DNS Configuration

Create A records pointing to your server IP:

```
argocd.example.com    → YOUR_SERVER_IP
gitea.example.com     → YOUR_SERVER_IP
vault.example.com     → YOUR_SERVER_IP
grafana.example.com   → YOUR_SERVER_IP
prometheus.example.com → YOUR_SERVER_IP
```

## Quick Start

### 1. Configure Variables

Edit the inventory and variables:

```bash
# Set your server IP
vim ansible/inventory/hosts.yml

# Set your domain and other settings
vim ansible/group_vars/all.yml

# Set sensitive credentials (encrypt this file!)
vim ansible/group_vars/all.vault.yml
```

### 2. Encrypt Sensitive Variables

```bash
# Create vault password file
echo 'your-secret-password' > ~/.vault_password
chmod 600 ~/.vault_password

# Encrypt the vault file
cd ansible
ansible-vault encrypt group_vars/all.vault.yml
```

### 3. Run the Playbook

```bash
cd ansible

# Full deployment
ansible-playbook playbook.yml --vault-password-file ~/.vault_password

# Or with password prompt
ansible-playbook playbook.yml --ask-vault-pass
```

## Deployment Phases

### Phase 1: Infrastructure
- System preparation (packages, firewall)
- K3s installation
- Helm installation
- cert-manager deployment

### Phase 2: Bootstrap
- Gitea & Vault Docker containers
- Vault initialization and unsealing
- Gitea admin user and gitops repository
- K8s Ingress for Docker services

### Phase 3: GitOps
- External Secrets Operator
- ArgoCD deployment
- Network policies
- Monitoring stack (via ArgoCD)

## Post-Deployment

### Access Services

| Service | URL | Credentials |
|---------|-----|-------------|
| ArgoCD | https://argocd.example.com | `/opt/bootstrap/credentials/argocd-admin.txt` |
| Gitea | https://gitea.example.com | `/opt/bootstrap/credentials/gitea-admin.txt` |
| Vault | https://vault.example.com | `/opt/bootstrap/credentials/vault-root-token.txt` |
| Grafana | https://grafana.example.com | From Vault: `secret/grafana/admin` |

### Use Kubeconfig

```bash
# The kubeconfig is fetched to the project root
export KUBECONFIG=$(pwd)/kubeconfig-k3s-server.yaml
kubectl get nodes
```

### Partial Deployments

```bash
# Only infrastructure
ansible-playbook playbook.yml --tags infrastructure

# Only bootstrap services
ansible-playbook playbook.yml --tags bootstrap

# Only GitOps layer
ansible-playbook playbook.yml --tags gitops

# Specific components
ansible-playbook playbook.yml --tags k3s
ansible-playbook playbook.yml --tags argocd
```

## File Structure

```
k8s-cluster-setup/
├── ansible/
│   ├── ansible.cfg
│   ├── inventory/hosts.yml
│   ├── group_vars/
│   │   ├── all.yml           # Configuration
│   │   └── all.vault.yml     # Secrets (encrypted)
│   ├── roles/
│   │   ├── common/           # System prep
│   │   ├── k3s/              # K3s installation
│   │   ├── helm/             # Helm installation
│   │   ├── cert-manager/     # TLS automation
│   │   ├── docker-bootstrap/ # Gitea + Vault containers
│   │   ├── vault-setup/      # Vault configuration
│   │   ├── gitea-setup/      # Gitea configuration
│   │   ├── external-services/# K8s ingress for Docker
│   │   ├── external-secrets/ # ESO deployment
│   │   ├── argocd/           # ArgoCD deployment
│   │   └── network-policies/ # Security policies
│   ├── playbook.yml
│   └── requirements.yml
├── gitops/                   # Pushed to Gitea
│   ├── apps/                 # ArgoCD Applications
│   ├── manifests/            # Kubernetes manifests
│   └── base/                 # Base configurations
└── docs/
    ├── MIGRATION.md          # Phase 4 migration guide
    └── OPERATIONS.md         # Day-2 operations
```

## Security Features

- **Ansible Vault**: Encrypted credentials in version control
- **Localhost binding**: Docker services only accessible via K3s Traefik
- **Network Policies**: Default-deny with explicit allow rules
- **External Secrets**: No secrets in Git, synced from Vault
- **TLS everywhere**: cert-manager + Let's Encrypt
- **Auto-unseal**: Vault unseals automatically on restart

## Troubleshooting

### K3s Issues

```bash
# Check K3s status
sudo systemctl status k3s

# View K3s logs
sudo journalctl -u k3s -f

# Check nodes
kubectl get nodes -o wide
```

### Certificate Issues

```bash
# Check certificate status
kubectl get certificates -A

# Check cert-manager logs
kubectl logs -n cert-manager -l app=cert-manager -f

# Check challenges
kubectl get challenges -A
```

### ArgoCD Issues

```bash
# Check ArgoCD status
kubectl get pods -n argocd

# Get admin password
cat /opt/bootstrap/credentials/argocd-admin.txt

# Check application status
kubectl get applications -n argocd
```

### Vault Issues

```bash
# Check Vault container
docker logs vault

# Check seal status
curl http://127.0.0.1:8200/v1/sys/seal-status | jq

# Manual unseal
/opt/bootstrap/vault-unseal.sh
```

## Migration to Kubernetes

See [MIGRATION.md](docs/MIGRATION.md) for detailed steps to migrate Gitea and Vault from Docker to Kubernetes.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test with `ansible-playbook --check`
5. Submit a pull request

## License

MIT License
