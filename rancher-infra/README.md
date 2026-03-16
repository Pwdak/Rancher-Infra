# rancher-infra — Déploiement automatisé Rancher / RKE2

Déploiement complet de Rancher en production via Ansible.

## Architecture

```
VIP 192.168.1.10  (HAProxy Master + Backup + Keepalived)
        │
        ├── cp-node1  192.168.1.11  (RKE2 Control Plane + etcd)
        ├── cp-node2  192.168.1.12  (RKE2 Control Plane + etcd)
        ├── cp-node3  192.168.1.13  (RKE2 Control Plane + etcd)
        │
        ├── wk-node1  192.168.1.21  (Worker)
        ├── wk-node2  192.168.1.22  (Worker)
        ├── wk-node3  192.168.1.23  (Worker)
        ├── wk-node4  192.168.1.24  (Worker)
        ├── wk-node5  192.168.1.25  (Worker)
        ├── wk-node6  192.168.1.26  (Worker)
        └── wk-node7  192.168.1.27  (Worker)
```

## Prérequis

```bash
# Sur la machine de contrôle Ansible
pip install ansible kubernetes
ansible-galaxy collection install kubernetes.core
```

## Configuration initiale

### 1. Adapter l'inventaire
```bash
vi inventory/hosts.yml     # IPs de tes VMs
vi group_vars/all.yml      # VIP, hostname Rancher, versions
```

### 2. Chiffrer les secrets
```bash
# Éditer les valeurs dans group_vars/vault.yml puis chiffrer
ansible-vault encrypt group_vars/vault.yml
```

### 3. Placer les certificats CA interne
```
files/
├── ca.crt      ← Certificat de ta CA racine
├── tls.crt     ← Certificat Rancher (signé par ta CA)
└── tls.key     ← Clé privée
```

## Déploiement

### Déploiement complet
```bash
ansible-playbook playbooks/site.yml \
  -i inventory/hosts.yml \
  --ask-vault-pass
```

### Déploiement partiel par étape
```bash
# Préparer uniquement les VMs
ansible-playbook playbooks/site.yml -i inventory/hosts.yml --tags prepare

# HAProxy + Keepalived uniquement
ansible-playbook playbooks/site.yml -i inventory/hosts.yml --tags haproxy

# RKE2 uniquement
ansible-playbook playbooks/site.yml -i inventory/hosts.yml --tags rke2

# Rancher uniquement
ansible-playbook playbooks/site.yml -i inventory/hosts.yml --tags rancher
```

### Vérifier la connectivité avant déploiement
```bash
ansible all -i inventory/hosts.yml -m ping --ask-vault-pass
```

## Structure du projet

```
rancher-infra/
├── inventory/
│   └── hosts.yml
├── group_vars/
│   ├── all.yml          ← variables globales
│   └── vault.yml        ← secrets chiffrés (ansible-vault)
├── roles/
│   ├── common/          ← swap, modules, firewall
│   ├── haproxy/         ← LB + config dynamique (Jinja2)
│   ├── keepalived/      ← VIP flottante
│   ├── rke2_server/     ← control plane nodes
│   ├── rke2_agent/      ← worker nodes
│   ├── helm/            ← installation Helm + repos
│   ├── cert_manager/    ← cert-manager via Helm
│   └── rancher/         ← Rancher via Helm + secrets TLS
├── playbooks/
│   ├── site.yml         ← playbook maître
│   ├── 01_prepare.yml
│   ├── 02_haproxy.yml
│   ├── 03_rke2_control_plane.yml
│   ├── 04_rke2_workers.yml
│   └── 05_rancher.yml
└── files/
    ├── ca.crt
    ├── tls.crt
    └── tls.key
```

## Après déploiement

- Accès Rancher : `https://rancher.mon-domaine.local`
- Kubeconfig local : `/tmp/rke2-kubeconfig.yaml`
- Ajouter l'entrée DNS ou `/etc/hosts` : `192.168.1.10 rancher.mon-domaine.local`

## Mise à jour de Rancher

```bash
# Modifier rancher_version dans group_vars/all.yml puis :
ansible-playbook playbooks/site.yml \
  -i inventory/hosts.yml \
  --tags rancher \
  --ask-vault-pass
```
