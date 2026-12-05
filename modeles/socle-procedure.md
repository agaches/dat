---
schema: 1
niveau: socle
type: guide
titre: Procédure d'exploitation : {nom}
cible: socle/guides/procedure-{nom}.md
---

# Procédure d'exploitation : {nom}

## Objectif et prérequis

<!-- Quoi : le composant visé, la situation qui amène à agir, les accès et outils nécessaires.
Source : équipe d'exploitation, scripts, IaC.
Longueur : 2 à 8 lignes. -->

## Supervision

<!-- Quoi : métriques disponibles (par exemple disque, mémoire, état des instances, contrôle de
santé) et alertes identifiées.
Source : code, IaC, configuration de supervision.
Longueur : 3 à 10 lignes, une liste. -->

## Sauvegarde et restauration

<!-- Quoi : les mécanismes de sauvegarde du composant et les actions de restauration.
Source : IaC, scripts.
Longueur : 2 à 15 lignes. -->

## Maintenance

<!-- Quoi : les opérations automatisées (mises à jour progressives, mise à l'échelle) et les
actions manuelles numérotées : déploiement, mise à jour, rotation des secrets, retour arrière.
Source : IaC, pipelines, scripts.
Longueur : 3 à 30 lignes. -->

## Journaux

<!-- Quoi : chaque journal, son chemin ou la commande qui l'affiche.
Source : code, configuration du service.
Longueur : 1 ligne par journal, une liste. -->

## Vérifications courantes

<!-- Quoi : pour chaque test du service, la commande exacte dans un bloc de code et le résultat
attendu (connexion, état du service, port, contrôle de santé).
Source : scripts, équipe d'exploitation.
Longueur : 3 à 25 lignes. -->

## Problèmes courants

<!-- Quoi : un tableau | Problème | Vérification | Solution |.
Source : historique des incidents, équipe d'exploitation.
Longueur : 1 ligne par problème. -->
