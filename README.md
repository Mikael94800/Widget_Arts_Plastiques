# Widget Arts plastiques

Deux widgets autonomes pour le document Grist des ateliers d'arts plastiques.

## Accès

- Portail : https://mikael94800.github.io/Widget_Arts_Plastiques/
- Configuration annuelle : https://mikael94800.github.io/Widget_Arts_Plastiques/configuration.html
- Suivi des présences : https://mikael94800.github.io/Widget_Arts_Plastiques/presences.html

Les deux pages doivent être ouvertes depuis le document Grist concerné (widget personnalisé) pour disposer de l'accès aux tables. Le portail sert à choisir l'espace de travail.

## Tables utilisées

Les widgets partagent les quatre tables Grist existantes, sans créer de table supplémentaire :

- `ATELIERS_ARTS_PLASTIQUES`
- `INSCRIPTION_ARTS_PLASTIQUES`
- `SEANCES_ARTS_PLASTIQUES`
- `SUIVI_PRESENCE`

## Version V2 — première séparation des usages

### Configuration annuelle

- Création d'un cours dans `ATELIERS_ARTS_PLASTIQUES`, pour l'année sélectionnée.
- Affichage des cours existants.
- Import des inscriptions depuis un fichier CSV UTF-8 exporté depuis Excel ; correspondance des colonnes à vérifier avant import.
- Résolution des références d'ateliers à partir de la colonne `Description` de la table des ateliers.
- Prévisualisation, contrôle des anomalies et signalement des doublons probables avant toute écriture.
- Conservation des statuts Inscrit, En attente / Liste d'attente, Refusée, Annulation et Désistement.
- Statistiques sur les élèves inscrits et affectés : genre et distribution des âges.

### Suivi des présences

- Choix de l'année, de l'atelier et d'une séance déjà présente dans `SEANCES_ARTS_PLASTIQUES`.
- Liste des élèves ayant le statut « Inscrit » et affectés à l'atelier.
- Validation de l'appel : création des lignes manquantes et mise à jour des lignes existantes.
- La séance passe à « Réalisée » après validation ; les corrections ultérieures ne créent pas de doublons.

## Points restant à développer

- Génération automatique des séances à partir des cours, en tenant compte des vacances scolaires de la zone C et des jours fériés.
- Amélioration des statistiques et présentation de la pyramide des âges.
- Prise en compte de l'identité de l'enseignant connecté pour limiter la liste de ses ateliers.
- Import direct des fichiers Excel `.xlsx` (la V2 accepte le CSV UTF-8 exporté depuis Excel).

## Principes de sécurité

- Aucun effacement de données historiques.
- Aucun remplacement silencieux d'inscriptions existantes.
- Les doublons probables sont signalés ; aucune fusion automatique.
- Les présences sont enregistrées seulement lors de la validation de la feuille d'appel.
- Aucun CDN ni bibliothèque tierce ; seul le script officiel de l'API Grist est chargé.
- Les fichiers importés sont traités dans le navigateur et ne sont pas envoyés vers un service externe.

## Schéma de données

Le widget utilise les colonnes convenues dans les quatre tables existantes. Pour `SUIVI_PRESENCE`, les colonnes `NOM` et `PRENOM` sont toutes deux des références vers `INSCRIPTION_ARTS_PLASTIQUES`.
