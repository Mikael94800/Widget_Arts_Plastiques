# Widget Arts plastiques

Widget autonome pour Grist, destiné à gérer les inscriptions, le calendrier des séances et le suivi des présences aux ateliers d'arts plastiques.

## Périmètre

Le widget utilise les quatre tables Grist existantes :

- `ATELIERS_ARTS_PLASTIQUES` : référentiel existant, en lecture seule. Le widget ne crée ni ne modifie les ateliers.
- `INSCRIPTION_ARTS_PLASTIQUES` : import et gestion des inscriptions.
- `SEANCES_ARTS_PLASTIQUES` : génération et gestion du calendrier.
- `SUIVI_PRESENCE` : suivi des présences par élève et par séance.

## Modules

1. **Inscriptions** : import Excel de la feuille `Document_final` uniquement, aperçu et contrôle avant validation, détection des doublons, gestion des statuts et affectation à un atelier différent de l'atelier demandé si nécessaire.
2. **Calendrier** : génération des séances à partir des ateliers existants, hors vacances scolaires de la zone C et jours fériés, gestion des séances prévues/réalisées/annulées.
3. **Présences** : feuille d'appel par atelier et séance, validation de l'appel, correction ultérieure et conservation de l'historique.

## Principes de sécurité des données

- Sélection de l'année scolaire ; affichage de l'année courante par défaut.
- Aucune suppression des données des années précédentes.
- Contrôle des doublons avant toute création.
- Une seule ligne de suivi par élève et par séance.
- Une séance dont l'appel n'a pas été validé doit rester distincte d'une séance avec des absences.
- Les actualisations du calendrier ne doivent jamais effacer les présences enregistrées.
- Toute importation doit être précédée d'un aperçu et d'une validation explicite.

## Contraintes techniques

- Widget HTML autonome pour Grist.
- Aucun CDN ni bibliothèque chargée depuis un service tiers.
- Utilisation de l'API du widget Grist pour lire et écrire dans le document courant.
- Les fichiers de données importés ne doivent pas être envoyés vers un service externe.

## Schéma de données retenu

### ATELIERS_ARTS_PLASTIQUES
`AnneeScolaire`, `LieuAtelier`, `JourAtelier`, `Horaires`, `DateDebut`, `DateFin`, `Description`, `Enseignant`.

### INSCRIPTION_ARTS_PLASTIQUES
`AnneeScolaire`, `NOM`, `PRENOM`, `Genre`, `DateNaissance`, `AgeInscription`, `DateDemande`, `DateInscription`, `AtelierDemande`, `AtelierAffecte`, `StatutInscription`, `Commentaire`, `Telephone_Principal`, `Telephones_Secondaires`, `EMAIL_PRINCIPAL`, `EMAILS_SECONDAIRES`, `PremierCours`, `Tarif`, `Ville`, `NumeroFamille`, `AncienEleve`.

### SEANCES_ARTS_PLASTIQUES
`AnneeScolaire`, `Atelier`, `DateSeance`, `EtatSeance` (Prévue, Réalisée, Annulée).

### SUIVI_PRESENCE
`AnneeScolaire`, `NOM` (référence à INSCRIPTION_ARTS_PLASTIQUES), `PRENOM` (référence à INSCRIPTION_ARTS_PLASTIQUES), `Atelier`, `Seance`, `Presence`.

## État du développement

Cahier des charges fonctionnel validé. Le développement du fichier principal `index.html` vient ensuite.
