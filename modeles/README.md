# Modèles DAT

Modèles de pages pour une documentation d'architecture tenue dans le repo, rangée par **niveau**
puis par **type Diataxis** :

| Niveau | Contenu |
|---|---|
| entreprise | principes, gouvernance des données, cartographie, catalogue des données, lineage |
| solution | vue d'ensemble, architecture, flux, exigences non fonctionnelles, données |
| socle | infrastructure, réseau, IAM, dimensionnement, exploitation, procédures, premier déploiement |

Chaque modèle porte un frontmatter (`niveau`, `type`, `titre`, `cible`) et, sous chaque section,
une consigne en commentaire `<!-- -->` : quoi écrire, d'où le tirer, quelle longueur.
`architecture.c4` est le modèle [LikeC4](https://likec4.dev) d'où sortent les schémas structurels
(vues `entreprise_capacites`, `entreprise_lineage`, `solution_contexte`, `solution_conteneurs`,
`socle_deploiement`).

Utilisés par la skill `/dat` du plugin
[archi-docs](https://github.com/agaches/claude-plugins/tree/main/plugins/archi-docs), qui les copie
dans le projet (`docs/dat/modeles/`). Ils se copient aussi à la main.
