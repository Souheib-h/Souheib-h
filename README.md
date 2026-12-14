# 👋 Souheib Houssein

**Administrateur systèmes et sécurité | Blue Team | Sécurité réseau**

Je travaille chez Hedal Consulting, à Djibouti : IAM Keycloak et serveur mail Stalwart sur Proxmox, migration de la messagerie vers Infomaniak kSuite, offre de cloud souverain.  
À côté, je monte des labs d'infrastructure sécurisée sur mon propre matériel : clusters Kubernetes en haute disponibilité, bastion SSH, stack NOC/SOC automatisée, et un poste entièrement chiffré.

---

## 💼 Hedal Consulting : production

| Projet | Stack | Description |
|--------|-------|-------------|
| [keycloak-stalwart-stack](https://github.com/Souheib-h/keycloak-stalwart-stack) | Keycloak · Stalwart · PostgreSQL · Proxmox | IAM + serveur mail, 4 serveurs en production |
| [stalwart-monitoring-stack](https://github.com/Souheib-h/stalwart-monitoring-stack) | Prometheus · Grafana · Docker | Supervision du serveur mail en production |

Aussi en production : migration Microsoft 365 vers Infomaniak kSuite (DNS, DKIM/SPF/DMARC) et offre de cloud souverain (Nextcloud, OnlyOffice, Jitsi, ERPNext, n8n).

---

## 🔐 Sécurité du poste

| Projet | Stack | Description |
|--------|-------|-------------|
| [arch-encrypt-in-place](https://github.com/Souheib-h/arch-encrypt-in-place) | LUKS2 · Secure Boot (sbctl) · TPM2 + PIN · UKI signés | Chiffrement sur place d'un dual boot Arch + Debian existant, sans réinstaller : 6 partitions, chaîne Secure Boot avec mes propres clés, déverrouillage TPM2 + PIN, procédures de récupération testées. Journal de bord complet, erreurs comprises. |

---

## 🔬 Labs

| Projet | Stack | État |
|--------|-------|------|
| [K3s-lab-monitoring](https://github.com/Souheib-h/K3s-lab-monitoring) | Zabbix · Wazuh · Prometheus · Grafana · Loki · Alloy · OPNsense · Ansible | ✅ Opérationnel (13 VMs) |
| [Bastion-lab](https://github.com/Souheib-h/Bastion-lab) | SSH · ProxyJump · fail2ban · OPNsense · Wazuh | ✅ Terminé |
| Cluster K8s HA | kubeadm · Calico · k9s · Kubernetes 1.35 | ✅ Opérationnel |
| Kvm-headless | Debian 13 · debootstrap · KVM/libvirt · Cockpit | ✅ Hôte de virtualisation sans écran, administré en SSH par clé depuis une clé USB Arch chiffrée |
| [Packet-Analysis-Lab](https://github.com/Souheib-h/Packet-Analysis-Lab) | PnetLab · Wireshark · tcpdump | ⏸️ En pause (phases 1 à 3 terminées) |
| [K3s-lab](https://github.com/Souheib-h/K3s-lab) | K3s HA (3 servers + 3 agents) · PostgreSQL · HAProxy | 📦 Archivé (remplacé par le cluster kubeadm) |

**Points forts de K3s-lab-monitoring** :
- Déploiement automatisé des agents Zabbix, Wazuh et Loki/Alloy sur les 13 VMs via Ansible
- Alerting enrichi VirusTotal avec envoi d'emails
- Détection de vulnérabilités Wazuh opérationnelle (diagnostic d'un bug upstream documenté)
- Dashboard Prometheus publié sur le marketplace officiel : [Grafana.com ID 25537](https://grafana.com/grafana/dashboards/25537) (100+ téléchargements)

---

## 🖥️ Mon poste

| Projet | Description |
|--------|-------------|
| [my-ship-dotfiles](https://github.com/Souheib-h/my-ship-dotfiles) | Arch Linux sur ThinkPad avec niri + Dux Shell : toute la config en bare repo, script d'installation idempotent, remontage documenté |
| [my-ship-wallpapers](https://github.com/Souheib-h/my-ship-wallpapers) | Les fonds d'écran du setup, triés par catégorie, sources créditées |

---

## 🎓 Certifications

- **Cisco CCST Cybersecurity** (2025)

---

## 🛠️ Stack

`Proxmox` `KVM/libvirt` `Kubernetes (K3s, kubeadm)` `Keycloak` `Ansible` `Wazuh` `Zabbix` `Prometheus` `Grafana` `Loki` `OPNsense` `HAProxy` `PostgreSQL` `Docker` `LUKS2` `Secure Boot` `TPM2` `Wireshark` `tcpdump` `fail2ban` `Containerlab` `PNetLab` `Arch Linux` `Debian`

---

## 📊 TryHackMe

[![TryHackMe](https://tryhackme-badges.s3.amazonaws.com/SkyCruzer.png)](https://tryhackme.com/p/SkyCruzer)

> Top 4% · 109 rooms · 16 badges
