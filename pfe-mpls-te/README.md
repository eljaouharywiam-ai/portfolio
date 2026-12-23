# PFE — MPLS Traffic Engineering (MPLS-TE)

Maquette GNS3 du projet de fin de formation : ingénierie de trafic MPLS-TE avec RSVP-TE.

- Cœur opérateur : P1, P2, PE1, PE2 (OSPF, LDP, MP-BGP)
- Tunnels TE : Tunnel0 (1000 kbps via P1) et Tunnel1 (500 kbps via P2), up/up dans les deux sens
- Clients : Casa (192.168.1.0/24), Rabat (192.168.2.0/24), Marrakech (192.168.3.0/24), isolation VRF vérifiée
- Test de panne : coupure du lien P1–PE1, re-routage dynamique via P2, ping client 100 %
- Contrôle d'admission RSVP : tunnel de 5000 kbps refusé sur un chemin de 2000 kbps
- Supervision Zabbix (SNMP) des tunnels PE1/PE2

Fichier : `PFE-12.gns3` (topologie GNS3, à ouvrir avec les images Cisco IOS utilisées en laboratoire).
