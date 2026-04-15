# 🛡️ Mini SOC — Infrastructure de Sécurité Virtualisée

> Projet de fin d'études — Génie des technologies de l'information (GTI)  
> École de Technologie Supérieure (ÉTS)

---

## 📋 Description

Ce projet simule l'infrastructure réseau et sécurité d'une PME sur une seule machine physique via la virtualisation. Il déploie un **Security Operations Center (SOC) miniature** composé d'un firewall, d'un système de détection d'intrusions (IDS/IPS), et d'un SIEM avec dashboard de visualisation en temps réel.

L'objectif est de reproduire un environnement réaliste d'entreprise, de simuler des cyberattaques, et de valider leur détection automatique — le tout reproductible via du code versionné sur GitHub.

---

## 🎯 Objectifs du projet

- Concevoir une architecture réseau segmentée par VLANs
- Déployer un pipeline de sécurité complet (détection → agrégation → visualisation)
- Simuler des attaques réseau courantes et valider leur détection
- Automatiser le déploiement de l'infrastructure via du code (IaC)
- Documenter une infrastructure reproductible et portable

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Machine Hôte                         │
│                  (Ubuntu 22.04 LTS)                      │
│                                                          │
│  ┌─────────┐    ┌──────────┐    ┌──────────────────┐    │
│  │  Kali   │    │ pfSense  │    │   Wazuh Server   │    │
│  │  Linux  │───▶│Firewall/ │───▶│  SIEM + IDS/IPS  │    │
│  │(Attaque)│    │ Routeur  │    │    + Grafana      │    │
│  └─────────┘    └──────────┘    └──────────────────┘    │
│                      │                                   │
│               ┌──────┴──────┐                            │
│               │   VM Cible  │                            │
│               │  (Ubuntu)   │                            │
│               └─────────────┘                            │
└─────────────────────────────────────────────────────────┘
```

### VMs déployées

| VM | OS | RAM | Rôle |
|---|---|---|---|
| **pfSense** | FreeBSD | 1 GB | Firewall, routeur, segmentation VLAN |
| **Wazuh Server** | Ubuntu 22.04 | 4 GB | SIEM, agrégation de logs, alertes |
| **Machine cible** | Ubuntu 22.04 | 1 GB | Cible des attaques simulées |
| **Kali Linux** | Kali Rolling | 2 GB | Simulation d'attaques |

---

## 🛠️ Stack technique

| Couche | Outil | Version |
|---|---|---|
| **Virtualisation** | VirtualBox | 7.x |
| **IaC** | Vagrant | 2.x |
| **Firewall/Routeur** | pfSense | 2.7.x |
| **IDS/IPS** | Suricata | 7.x |
| **SIEM** | Wazuh | 4.x |
| **Visualisation** | Grafana | 10.x |
| **Automatisation** | Ansible | 2.x |
| **OS Hôte** | Ubuntu Server | 22.04 LTS |

---

## 📁 Structure du projet

```
mini-soc/
├── README.md                   # Ce fichier
├── Vagrantfile                 # Définition des VMs
├── docs/
│   ├── architecture.md         # Schéma détaillé de l'architecture
│   ├── installation.md         # Guide d'installation complet
│   └── rapport-final.pdf       # Rapport de projet
├── infra/
│   ├── vagrant/
│   │   └── Vagrantfile         # Configuration des VMs
│   └── ansible/
│       ├── playbooks/
│       │   ├── wazuh.yml       # Déploiement Wazuh
│       │   ├── suricata.yml    # Déploiement Suricata
│       │   └── grafana.yml     # Déploiement Grafana
│       └── inventory.ini       # Inventaire des hôtes
├── configs/
│   ├── pfsense/
│   │   └── config.xml          # Configuration pfSense exportée
│   ├── suricata/
│   │   └── suricata.yaml       # Règles et configuration Suricata
│   └── wazuh/
│       └── ossec.conf          # Configuration Wazuh agent/manager
├── dashboards/
│   └── grafana/
│       └── soc-dashboard.json  # Dashboard Grafana exporté
├── attacks/
│   └── scenarios/
│       ├── port-scan.md        # Scénario : scan de ports avec nmap
│       ├── brute-force.md      # Scénario : brute force SSH
│       └── web-exploit.md      # Scénario : exploitation web basique
└── screenshots/
    └── ...                     # Captures du dashboard et des alertes
```

---

## 🚀 Installation et déploiement

### Prérequis

- Machine physique avec **16 GB RAM minimum**
- **Ubuntu 22.04 LTS** comme OS hôte
- CPU avec virtualisation activée (Intel VT-x ou AMD-V)
- **50 GB d'espace disque libre**

### Dépendances à installer

```bash
# VirtualBox
sudo apt update
sudo apt install virtualbox -y

# Vagrant
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install vagrant -y

# Ansible
sudo apt install ansible -y
```

### Déploiement de l'infrastructure

```bash
# Cloner le repo
git clone https://github.com/[ton-username]/mini-soc.git
cd mini-soc

# Démarrer toutes les VMs
vagrant up

# Déployer les outils de sécurité via Ansible
ansible-playbook infra/ansible/playbooks/wazuh.yml
ansible-playbook infra/ansible/playbooks/suricata.yml
ansible-playbook infra/ansible/playbooks/grafana.yml
```

### Accès aux interfaces

| Service | URL | Credentials |
|---|---|---|
| Wazuh Dashboard | https://localhost:5601 | admin / admin |
| Grafana | http://localhost:3000 | admin / admin |
| pfSense | https://192.168.1.1 | admin / pfsense |

---

## ⚔️ Scénarios d'attaques simulées

### 1. Scan de ports (nmap)
```bash
# Depuis la VM Kali
nmap -sV -sC 192.168.1.100
```
**Détection attendue :** Alerte Suricata ET-SCAN dans Wazuh

### 2. Brute Force SSH (hydra)
```bash
# Depuis la VM Kali
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://192.168.1.100
```
**Détection attendue :** Alerte Wazuh — Multiple failed SSH login attempts

### 3. Scan de vulnérabilités (nikto)
```bash
# Depuis la VM Kali
nikto -h http://192.168.1.100
```
**Détection attendue :** Alerte Suricata — Web Application Attack

---

## 📊 Dashboard de monitoring

Le dashboard Grafana affiche en temps réel :

- Nombre d'alertes par niveau de sévérité
- Top 10 des IPs sources d'attaques
- Timeline des événements de sécurité
- Statut des agents Wazuh
- Trafic réseau par interface pfSense

Pour importer le dashboard :
1. Ouvrir Grafana → Import
2. Uploader `dashboards/grafana/soc-dashboard.json`

---

## 🧠 Compétences développées

- **Réseau** — Routage statique, VLANs, règles firewall, NAT
- **Sécurité** — IDS/IPS, SIEM, analyse de logs, threat detection
- **Linux** — Administration système, scripting Bash, gestion de services
- **Infrastructure as Code** — Vagrant, Ansible, versioning d'infrastructure
- **Virtualisation** — VirtualBox, gestion de VMs, networking virtuel
- **DevOps** — Git, automatisation, documentation technique

---

## 📚 Références et ressources

- [Documentation Wazuh](https://documentation.wazuh.com)
- [Documentation pfSense](https://docs.netgate.com/pfsense/en/latest/)
- [Suricata User Guide](https://suricata.readthedocs.io)
- [Vagrant Documentation](https://developer.hashicorp.com/vagrant/docs)
- [Ansible Documentation](https://docs.ansible.com)

---

## 👤 Auteur

**[Aymen Benderis]**  
Étudiant en Génie des Technologies de l'Information  
École de Technologie Supérieure (ÉTS), Montréal  



---

> *"Ce projet reproduit fidèlement les pratiques utilisées dans les SOC d'entreprise, en utilisant uniquement des outils open source déployés sur hardware modeste."*
