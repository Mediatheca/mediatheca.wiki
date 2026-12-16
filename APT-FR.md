# Installation et mises à jour sous Debian

> Statut : dépôt officiel prévu, non disponible actuellement.

## Dépôt APT officiel

Mediatheca prévoit un dépôt APT signé,
configuré lors de l'installation initiale.

Les architectures AMD64 et ARM64 seront prises
en charge.

## Mises à jour manuelles

L'objectif est de permettre les mises à jour
avec les commandes Debian habituelles :

    sudo apt update
    sudo apt upgrade

Il ne sera pas nécessaire de télécharger
manuellement chaque nouveau paquet.

## Mises à jour automatiques

La compatibilité avec unattended-upgrades
est prévue.

L'administrateur conserve le choix d'activer
ou non les mises à jour automatiques.

L'installation de Mediatheca ne doit pas
modifier les règles globales des autres dépôts.

## Conservation des données

Les mises à jour doivent préserver :

- La configuration.
- Les bibliothèques.
- Les utilisateurs et permissions.
- Les favoris et historiques.
- Les données du serveur.

Une sauvegarde vérifiée est obligatoire
avant toute migration du schéma de la base.

## Disponibilité

Les adresses des dépôts, clés de signature
et commandes d'installation seront publiées
après validation des paquets.

## Voir également

- [Canaux de distribution](Canaux-FR)
- [Retour à une version antérieure](Retrogradation-FR)
