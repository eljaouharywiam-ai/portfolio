# Projet 11 — MPLS Layer 3 VPN (GNS3)

Maquette GNS3 d'un réseau opérateur MPLS Layer 3 VPN interconnectant trois agences,
réalisée dans le cadre du projet de fin d'études (PFE) — Infrastructure Digitale,
option Systèmes et Réseaux, OFPPT ISFO Casablanca.

## Topologie

- **Cœur opérateur (AS 65000)** : P1, P2 (routeurs P), PE1, PE2 (routeurs PE)
- **Client A (VRF_A, RD/RT 65000:1)** : CE1 Casablanca (LAN 192.168.1.0/24), CE2 Rabat (LAN 192.168.2.0/24)
- **Client B (VRF_B, RD/RT 65000:2)** : CE3 Marrakech (LAN 192.168.3.0/24)
- Double chemin dans le cœur (P1 / P2) pour la redondance

## Protocoles

- **OSPF** (area 0) : IGP du cœur opérateur
- **LDP** : distribution des labels MPLS
- **MP-BGP VPNv4** : échange des routes VPN entre PE1 et PE2
- **eBGP** : PE ↔ CE (AS clients 65001 / 65002)
- **VRF** : isolation des clients A et B

## Plan d'adressage

| Élément | Adresse |
|---|---|
| Loopbacks P1 / P2 / PE1 / PE2 | 1.1.1.1 / 2.2.2.2 / 3.3.3.3 / 4.4.4.4 |
| Liaisons du cœur | 10.0.0.0/30, 10.0.0.4/30, 10.0.0.8/30, 10.0.0.12/30, 10.0.0.16/30 |
| Liens PE–CE | 192.168.10.0/30, 192.168.10.4/30, 192.168.10.8/30 |

## Tests validés

- CE1 ↔ CE2 (Client A) : connectivité OK dans les deux sens
- CE1 ↔ CE3 (A vers B) : isolation confirmée (0 %)
- Voisinages OSPF, LDP et MP-BGP établis
- Correctif appliqué : `as-override` sur PE1 (CE1 et CE2 partagent l'AS 65001)

## Fichier

- `MPLS-L3VPN.gns3` — projet GNS3 (routeurs Cisco c7200)
