# Ydays S2 – Infrastructure Réseau Espace_Corpoworking
## Simulation & Implémentation Cisco (Packet Tracer)

## 📌 Contexte

Conception et implémentation d’une infrastructure réseau complète pour un espace de corpoworking accueillant 500 utilisateurs (1000 appareils).

Projet réalisé avec :
- Simulation Packet Tracer
- Configuration CLI Cisco
- Soutenance technique orale

---

## 🎯 Objectifs

- Concevoir une architecture LAN/WLAN évolutive
- Segmenter le trafic via VLAN
- Mettre en place un routage inter-VLAN
- Implémenter des ACL de sécurité
- Assurer la redondance WAN
- Dimensionner le débit et les équipements

---

## 🏗️ Architecture Implémentée

### 🔹 WAN
- Routeur Cisco 2911
- Double WAN (FTTO + FTTH backup)
- Bascule automatique en cas de coupure

### 🔹 Sécurité
- Pare-feu FortiGate simulé
- Proxy dédié
- ACL inter-VLAN

### 🔹 Core Layer
- Switch L3 (routage inter-VLAN activé)
- Gestion des passerelles VLAN

### 🔹 Access Layer
- Switchs d’accès par étage
- Points d’accès Wi-Fi
- Séparation des segments utilisateurs

---

## 🌐 VLAN Configurés

| VLAN | Nom        | Réseau              |
|------|-----------|--------------------|
| 10   | Admin     | 192.168.10.0/24    |
| 20   | Technique | 192.168.20.0/24    |
| 30   | Visiteurs | 192.168.30.0/24    |
| 40   | Corpowork | 192.168.40.0/22    |

---

## ⚙️ Extraits de Configuration Cisco

### Création VLAN
vlan 10
name ADMIN
vlan 20
name TECH


### Interface VLAN (SVI)
interface vlan 10
ip address 192.168.10.1 255.255.255.0
no shutdown


### Routage inter-VLAN
ip routing


### ACL exemple
access-list 100 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 100 permit ip any any


---

## 📡 Wi-Fi

- VLAN dédié visiteurs
- Portail captif simulé
- Isolation du réseau interne

---

## 🧮 Dimensionnement

- 10 Mbps par utilisateur
- 30% actifs simultanément
- ≈ 3 Gbps estimés
- Backbone fibre OM3
- Prévision évolution vers 1000 utilisateurs

---

## 🔐 Sécurité

- ACL entre VLAN sensibles
- Isolation VLAN visiteurs
- Filtrage WAN/LAN
- Supervision réseau simulée

---

## 📂 Livrables

- Fichier Packet Tracer (.pkt)
- Configurations Cisco exportées
- Schéma logique
- Schéma physique
- Rapport technique

---

## 🎓 Compétences Validées

- Configuration VLAN
- Routage inter-VLAN
- ACL Cisco
- Architecture hiérarchique
- Dimensionnement réseau
- Gestion redondance WAN
- Présentation technique orale
