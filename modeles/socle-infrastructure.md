---
schema: 1
niveau: socle
type: reference
titre: Infrastructure et environnements
cible: socle/reference/infrastructure.md
---

# Infrastructure et environnements

## Déploiement

<!-- Quoi : où tourne chaque conteneur (environnements, zones, nœuds) ; compléter la vue de
déploiement dans architecture/*.c4, ne pas dessiner à la main.
Source : IaC, propos de l'architecte.
Longueur : la vue et 0 à 5 lignes de lecture. -->

<!-- likec4:socle_deploiement -->
<!-- /likec4 -->

## Environnements

<!-- Quoi : chaque environnement (par exemple bac à sable, développement, recette, préproduction,
production), son usage, son hébergement et ses écarts avec la production.
Source : IaC (dossiers par environnement), pipelines de déploiement.
Longueur : 1 ligne par environnement, un tableau. -->

## Ressources

<!-- Quoi : les ressources provisionnées (serveurs, bases, stockage), leur type, leur version et
le fichier qui les décrit ; la structure du dépôt d'IaC (modules, environnements, scripts).
Source : IaC.
Longueur : 1 ligne par ressource, un tableau ; 3 à 10 lignes pour la structure. -->

## Prérequis et déploiement

<!-- Quoi : les outils, accès et commandes nécessaires pour déployer ; le nom des variables et
secrets attendus à l'exécution, jamais leur valeur.
Source : README, pipelines, scripts, IaC.
Longueur : 3 à 15 lignes. -->

## Points d'attention et support

<!-- Quoi : les pièges à connaître avant d'agir (quotas, opérations manuelles après déploiement,
durée), en liste numérotée ; comment contacter l'équipe ; des liens vers les pages IAM, réseau,
dimensionnement et exploitation.
Source : code, README, équipe.
Longueur : 3 à 12 lignes. -->
