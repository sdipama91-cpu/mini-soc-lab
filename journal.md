# Journal de bord

## 01/12/2026

### Installé
- VirtualBox 7.2, Ubuntu Server 24.04, Kali Linux 2026.3

### Problèmes rencontrés et solutions
- *Ubuntu sans Internet* : la carte était en réseau interne (isolé). Passage en NAT.
- *Commande ping absente* :j'ai installer le paquet iputils-ping.
- *Téléchargement du script Wazuh bloqué* : diagnostic étape par étape.
  j'ai voulu verifier d'abort si le probleme venait de mon réseau donc j'ai fait:
  - Ping vers 8.8.8.8 : OK
  - DNS (résolution de packages.wazuh.com) : OK
  - HTTPS vers Google et GitHub : OK
  - HTTPS vers packages.wazuh.com : timeout, y compris depuis Firefox sous Windows
  - Conclusion : j'ai finallement conclu que le problème vient du réseau, pas de la VM.
- *Kali en clavier QWERTY* : correction avec setxkbmap fr.

### Prochaine étape
Installer Wazuh avec une autre connexion.
