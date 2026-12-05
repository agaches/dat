---
schema: 1
niveau: socle
type: reference
titre: IAM
cible: socle/reference/iam.md
---

# IAM

## Identités et profils

<!-- Quoi : les fournisseurs d'identité, le mode d'authentification des personnes et des machines,
et chaque profil (par exemple DevOps, produit, exploitation, lecteurs) avec les équipes membres.
Source : IaC, configuration applicative, propos de l'architecte.
Longueur : 3 à 15 lignes. -->

## Comptes de service

<!-- Quoi : un tableau | Compte de service | Description | Droits spécifiques |.
Source : IaC.
Longueur : 1 ligne par compte. -->

## Matrice des droits

<!-- Quoi : un tableau avec les profils en colonnes et tous les rôles affectés en lignes, groupés
par famille (calcul, stockage, IAM, base, spécifiques) ; ✓ si le profil a le rôle, sinon vide.
Source : politiques IAM dans l'IaC.
Longueur : 1 ligne par rôle. -->

## Rôles personnalisés

<!-- Quoi : pour chaque rôle personnalisé, un tableau | Rôle | Description | des droits associés ;
s'il n'y en a aucun, écrire « Pas de rôle custom ».
Source : IaC.
Longueur : 1 ligne par droit. -->

## API activées

<!-- Quoi : les API du fournisseur activées sur le projet, tableau | Catégorie | API |.
Source : IaC.
Longueur : 1 ligne par catégorie. -->

## Secrets et cycle des accès

<!-- Quoi : où sont gardés les secrets (jamais leur valeur), leur rotation, la demande et le
retrait d'un accès.
Source : coffre à secrets, procédures d'équipe.
Longueur : 3 à 10 lignes. -->
