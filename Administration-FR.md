# Administration du serveur

> Statut : exigences prévues pour la V1.

## Administration à chaud

Les opérations courantes d'administration doivent
pouvoir être réalisées sans redémarrer Mediatheca.

Cela concerne notamment :

- Les paramètres du serveur.
- Les bibliothèques multimédias.
- Les utilisateurs.
- Les permissions.
- Les métadonnées.
- Les extensions.

Les modifications doivent être validées avant
leur application. Une configuration invalide
ne doit pas remplacer une configuration fonctionnelle.

## Continuité de service

Une modification administrative ne doit pas
interrompre inutilement les lectures en cours.

Les changements de permissions restent soumis
aux règles de sécurité du serveur.

## Redémarrages

Les redémarrages sont réservés aux opérations
qui les nécessitent techniquement.

L'administrateur doit en être informé au préalable.

Mediatheca ne doit pas provoquer automatiquement
le redémarrage du système d'exploitation.

## Voir également

- [Installation et mises à jour](APT-FR)
- [Canaux de distribution](Canaux-FR)
- [Retour à une version antérieure](Retrogradation-FR)
