# Retour à une version antérieure

> Statut : mécanismes prévus dès les premières alpha et bêta.

## Pourquoi prévoir un retour arrière ?

Une version expérimentale peut présenter des
anomalies empêchant une utilisation normale.

L'administrateur doit pouvoir revenir à une version
antérieure sans réinstaller entièrement son serveur.

## Sauvegarde avant migration

Toute migration du schéma de la base de données
doit être précédée d'une sauvegarde automatique,
cohérente et vérifiée.

Si cette sauvegarde échoue, la migration
ne doit pas commencer.

## Rétrogradation directe

Lorsque les données et la configuration sont
compatibles avec la version souhaitée,
une rétrogradation directe peut être proposée.

Dans le cas contraire, elle doit être refusée.

## Restauration

Lorsqu'une rétrogradation directe est impossible,
une sauvegarde compatible doit être restaurée.

Avant confirmation, l'administrateur doit connaître :

- La date de la sauvegarde.
- La version cible.
- Le risque de perte des données plus récentes.

Il doit pouvoir annuler l'opération.

En l'absence de sauvegarde compatible,
la restauration doit être refusée.

## Limites

La rétrocompatibilité universelle des bases
de données n'est pas garantie.

La priorité est de préserver leur intégrité
et de proposer un retour maîtrisé.

Ces procédures seront validées sur AMD64 et ARM64
dès les premières distributions alpha et bêta.

Les commandes définitives seront documentées
après validation technique.
