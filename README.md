# TP-InterVLAN-README.md
# TP Routage inter-VLAN

## Objectif

Permettre à des postes appartenant à des VLAN différents de communiquer entre eux.

## Contexte

Un VLAN sépare logiquement les équipements.  
Un poste du VLAN 10 ne peut pas communiquer directement avec un poste du VLAN 20 sans routage.

Le routage inter-VLAN permet de relier ces réseaux logiques.

## VLAN utilisés

| VLAN | Nom | Réseau |
|---|---|---|
| 10 | ESCRIME | 172.17.10.0/24 |
| 20 | VOLLEY | 172.17.20.0/24 |
| 30 | SALLE_A | 172.17.30.0/24 |

## Commandes principales

```bash
vlan 10
 name ESCRIME

vlan 20
 name VOLLEY

vlan 30
 name SALLE_A
