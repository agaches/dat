---
schema: 1
niveau: socle
type: reference
titre: Réseau et filtrage
cible: socle/reference/reseau.md
---

# Réseau et filtrage

## Composants et plan réseau

<!-- Quoi : les composants réseau (machines d'administration, serveurs, bases) avec leur compte
de service ; les réseaux et sous-réseaux, leur plage d'adresses et leur rôle.
Source : IaC, équipe réseau.
Longueur : 1 ligne par composant ou réseau. -->

## Matrice de flux et filtrage

<!-- Quoi : chaque ouverture, regroupée par source, dans un tableau
| Source | Destination | Protocole | Ports | Commentaire | ; le commentaire dit le sens et la
justification.
Source : règles de pare-feu dans l'IaC, demandes d'ouverture.
Longueur : 1 ligne par règle. -->

## Exposition et résolution de noms

<!-- Quoi : les points d'entrée publics, les noms DNS, les certificats et leur renouvellement.
Source : IaC, configuration DNS.
Longueur : 3 à 10 lignes. -->

## Éléments de sécurité

<!-- Quoi : authentification des flux (comptes de service), journalisation, priorités des règles,
restrictions en entrée et en sortie, limites connues, application du moindre privilège.
Source : règles de pare-feu dans l'IaC.
Longueur : 3 à 8 lignes, une liste. -->
