# Homelab

Lab personnel monté en 2025, en parallèle de mon alternance en administration systèmes et réseaux. J'y travaille la segmentation réseau, la sécurité et l'automatisation.

![Schéma réseau](docs/reseau.png)

## Matériel

- pve1 : mini PC Intel N95, nœud [Proxmox](https://www.proxmox.com/)
- pve2 : Dell OptiPlex Micro 7020, nœud Proxmox
- Raspberry Pi 4 : QDevice du cluster et DNS secondaire
- Passerelle UniFi
- NAS Synology DS214+

## Réseau

Le réseau est découpé en 7 VLAN selon l'usage : Local, DMZ, Médias, Infra, Management, Logs et Jeux.

Le pare-feu [UniFi](https://ui.com/) bloque par défaut tout le trafic entre les zones. Chaque flux autorisé est ouvert par IP et par port.

Tous les services accessibles depuis Internet passent par [Nginx Proxy Manager](https://github.com/NginxProxyManager/nginx-proxy-manager), placé en DMZ derrière [Cloudflare](https://www.cloudflare.com/). C'est le seul point d'entrée : depuis la DMZ, NPM ne peut joindre que les ports des services qu'il publie, rien d'autre.

Le DNS local est géré par [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome). L'accès à distance passe par le VPN UniFi.

## Certificats

Les services exposés utilisent [Let's Encrypt](https://letsencrypt.org/), via Nginx Proxy Manager.

Pour les services internes, j'ai mis en place une PKI interne avec [UCM](https://github.com/NeySlim/ultimate-ca-manager), qui sert de serveur ACME. [Caddy](https://github.com/caddyserver/caddy) fait office de reverse proxy et obtient puis renouvelle ses certificats automatiquement.

## Sécurité et supervision

- [Wazuh](https://github.com/wazuh/wazuh), isolé dans un VLAN dédié, avec un agent sur chaque conteneur. Les alertes critiques sont envoyées sur Discord.
- [Prometheus](https://github.com/prometheus/prometheus), [Grafana](https://github.com/grafana/grafana) et [Alertmanager](https://github.com/prometheus/alertmanager) pour les métriques, [Uptime Kuma](https://github.com/louislam/uptime-kuma) pour la disponibilité des services.
- Accès SSH par clé uniquement, connexion root désactivée.

## Sauvegardes

Proxmox sauvegarde chaque jour les VM et les conteneurs sur le NAS, puis vers [Scaleway](https://www.scaleway.com/) S3, chiffrés. Les restaurations ont été testées.

## Automatisation

Un playbook [Ansible](https://github.com/ansible/ansible) prépare chaque nouveau conteneur : compte de service, durcissement SSH, mises à jour et Node Exporter.

[Semaphore](https://github.com/semaphoreui/semaphore) exécute les mises à jour de l'ensemble des machines chaque semaine. Les playbooks sont versionnés sur un [Gitea](https://github.com/go-gitea/gitea) interne.

## Difficultés rencontrées

**Quorum du cluster.** Avec deux nœuds, la perte de l'un d'eux faisait perdre le quorum à l'autre. J'ai ajouté le Raspberry Pi en QDevice pour obtenir un troisième vote, puis vérifié le comportement en coupant un nœud.

**VLAN sous OPNsense.** J'ai d'abord configuré les VLAN sur [OPNsense](https://opnsense.org/), puis je suis passé sur UniFi, plus simple à maintenir pour mon usage.

**PKI.** [LabCA](https://github.com/hakwerk/labca) n'étant plus maintenu, je l'ai remplacé par UCM.

## Évolutions prévues

- Centralisation des logs avec [Loki](https://github.com/grafana/loki) et [Fluent Bit](https://github.com/fluent/fluent-bit)
- Agrandissement du stockage du NAS, aujourd'hui limité à 500 Go en RAID 1
- Rack et switch UniFi manageable, pour gérer les VLAN au niveau du switch plutôt que dans Proxmox
