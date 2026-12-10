# Widget Arts plastiques

Deux widgets autonomes pour le document Grist des ateliers d'arts plastiques.

## Accès

- Portail : https://mikael94800.github.io/Widget_Arts_Plastiques/
- Configuration annuelle : https://mikael94800.github.io/Widget_Arts_Plastiques/configuration.html
- Suivi des présences : https://mikael94800.github.io/Widget_Arts_Plastiques/presences.html

Les deux pages doivent être ouvertes depuis le document Grist concerné (widget personnalisé) pour disposer de l'accès aux tables.

## Tables utilisées

Les widgets partagent les quatre tables Grist existantes : `ATELIERS_ARTS_PLASTIQUES`, `INSCRIPTION_ARTS_PLASTIQUES`, `SEANCES_ARTS_PLASTIQUES` et `SUIVI_PRESENCE`.

## Version V6 — commandes de validation de l'import

- Case « J'ai vérifié les doublons signalés » agrandie et alignée avec les boutons d'action.
- Bouton « Confirmer l'importation » en vert.
- Bouton « Annuler l'importation » en rouge : abandonne la préparation en cours, vide la prévisualisation et réinitialise le choix du fichier sans ajouter de dossier dans Grist.

## Version V5 — import Excel natif et encodages français

Dans `ATELIERS_ARTS_PLASTIQUES`, `RefAtelier` est un numéro stable de 1 à 8. Dans `INSCRIPTION_ARTS_PLASTIQUES`, `RefAtelierDemande` et `RefAtelierAffecte` sont des colonnes de référence vers les lignes de cette table. Dans `SEANCES_ARTS_PLASTIQUES` et `SUIVI_PRESENCE`, `RefAtelier` est également une référence Grist vers `ATELIERS_ARTS_PLASTIQUES`.

| RefAtelier | Atelier |
|---:|---|
| 1 | Mardi 17H-19H 7>9 ans |
| 2 | Mercredi 10h-11H30 4>9 ans |
| 3 | Mercredi 10h30-12h 4>6 ans |
| 4 | Mercredi 13H30-15H30 7>11 ans |
| 5 | Mercredi 15h30-17H30 12>17 ans |
| 6 | Samedi 10h30-12h30 9>11 ans |
| 7 | Samedi 13H30-15H30 12>17 ans |
| 8 | Samedi 15H30-17h30 Adulte |

La valeur est à renseigner chaque année dans la table des ateliers. Elle doit rester associée au même type d'atelier, même si sa description évolue.

### Configuration annuelle

- Création d'un cours avec choix obligatoire du `RefAtelier` (1 à 8) ; un même numéro ne peut être utilisé deux fois dans la même année.
- Import direct des fichiers Excel `.xlsx` et `.xls`, ou CSV UTF-8 / Windows-1252 / UTF-16, avec association des colonnes sources.
- Le fichier source comporte obligatoirement `RefAtelierDemande` et `RefAtelierAffecte`, avec les numéros 1 à 8 (0 ou cellule vide si aucun atelier).
- Le widget convertit chaque numéro en identifiant de ligne Grist correspondant dans `ATELIERS_ARTS_PLASTIQUES` et renseigne directement les deux colonnes de référence.
- Les colonnes de référence restent vides si aucune valeur n'est fournie ; aucun atelier n'est déduit d'un libellé.
- Aperçu, contrôle des anomalies et détection de doublons avant toute écriture.
- Les statuts Inscrit, En attente / Liste d'attente, Refusée, Annulation et Désistement sont conservés.
- Synthèses par atelier : genre et distribution des âges.

### Suivi des présences

- Choix de l'année et de l'atelier par `RefAtelier`.
- Les séances, inscriptions et présences sont rapprochées par l'identifiant de ligne Grist de l'atelier référencé.
- Les inscriptions sont filtrées à partir de `RefAtelierAffecte`.
- À l'enregistrement, `RefAtelier` est écrit comme référence Grist dans `SUIVI_PRESENCE`.
- Validation de l'appel, correction ultérieure et mise à jour des lignes existantes sans doublon.

## Points restant à développer

- Génération automatique des séances à partir des cours, en tenant compte des vacances scolaires de la zone C et des jours fériés.
- Amélioration graphique de la pyramide des âges.
- Prise en compte de l'identité de l'enseignant connecté pour limiter la liste de ses ateliers.
- Import direct des fichiers Excel `.xlsx` (la V5 accepte les classeurs Excel et les CSV avec détection d'encodage.).

Le lecteur Excel SheetJS Community Edition 0.20.3 est hébergé localement dans `vendor/xlsx.full.min.js` (licence Apache-2.0 dans `vendor/SHEETJS-LICENSE.txt`). Aucun CDN tiers n'est utilisé.

## Principes de sécurité

- Aucun effacement de données historiques.
- Aucun remplacement silencieux d'inscriptions existantes.
- Les doublons probables sont signalés ; aucune fusion automatique.
- Les présences sont enregistrées seulement lors de la validation de la feuille d'appel.
- Aucun CDN ni bibliothèque tierce ; seul le script officiel de l'API Grist est chargé.
- Les fichiers importés sont traités dans le navigateur et ne sont pas envoyés vers un service externe.


## Version V7 — correction du cache de la configuration
- Le lien du portail vers `configuration.html` ajoute `?v=7` afin d'éviter de réutiliser une ancienne page conservée en cache.
- La page de configuration affiche désormais V7. Les commandes de validation de l'import restent celles introduites en V6.


## Version V8 — séparation de l'étude des publics
- Le portail propose désormais trois espaces distincts : Configurer une année, Suivi des présences et Étude des publics.
- Les synthèses d'effectifs, la répartition par genre et la structure par âge sont déplacées dans `etude-publics.html`.
- La page de configuration est recentrée sur la création des cours et l'import des inscriptions.


## V9 — Références et enseignants automatisés
- Lors de la création d'un cours, `RefAtelier` est attribuée automatiquement avec le prochain numéro disponible pour l'année scolaire sélectionnée (maximum existant + 1). Le numéro n'est plus choisi dans un menu.
- Si un enseignant est saisi, le widget ajoute son nom aux choix de la colonne Grist `ATELIERS_ARTS_PLASTIQUES.Enseignant` lorsqu'il n'existe pas encore, puis enregistre le cours avec cette valeur. La colonne doit être configurée en Choix unique.
- Le contrôle d'import des références d'ateliers accepte désormais tout numéro positif correspondant à un atelier existant pour l'année, et non plus uniquement les numéros 1 à 8.


## V10 — Taux de remplissage et édition de la synthèse

- La page Étude des publics affiche le taux de remplissage global et un tableau par atelier : inscrits, capacité d'accueil, places restantes et pourcentage de remplissage.
- Les capacités sont lues dans `ATELIERS_ARTS_PLASTIQUES.CapaciteAccueil`. Une capacité vide ou nulle est signalée comme non renseignée et n'entre pas dans le calcul du taux global.
- Le bouton « Éditer la synthèse (Word) » génère un document Word modifiable contenant les indicateurs globaux, le détail par atelier, la répartition par genre et la structure par âge.
- Après création d'un cours, un message de succès apparaît et les champs du formulaire sont vidés pour permettre la saisie d'un autre cours. La référence automatique est recalculée.


## V11 — Horaires séparés et choix automatiques

- Le formulaire de création d'un atelier utilise deux sélecteurs horaires : `DebutAtelier` et `FinAtelier`.
- Les valeurs sont enregistrées au format `HH:MM`. Les colonnes Grist `DebutAtelier` et `FinAtelier` doivent être de type Texte.
- La fin doit être postérieure au début. Le tableau des cours affiche séparément les deux horaires.
- Les colonnes `LieuAtelier`, `Description` et `Enseignant` doivent être de type Choix unique. Toute nouvelle valeur saisie est ajoutée automatiquement à leurs choix Grist avant la création du cours.
- L'étude des publics corrige le calcul du taux global : seules les inscriptions des ateliers dont la capacité est renseignée sont prises en compte dans le numérateur et le dénominateur.
- Le fichier d'import des inscriptions ne modifie pas les horaires des ateliers : il importe uniquement les dossiers d'élèves et leurs références d'ateliers.


## V12 — Horaires numériques avec affichage lisible

- Les champs « Début de l’atelier » et « Fin de l’atelier » conservent une sélection horaire pratique dans le formulaire.
- À l'enregistrement, les horaires sont convertis en nombres décimaux dans `DebutAtelier` et `FinAtelier` : 11,5 correspond à 11h30 ; 11,25 à 11h15.
- Le tableau des cours convertit les nombres en affichage français `11h30`. Il accepte aussi les anciennes valeurs textuelles `HH:MM` pour assurer la compatibilité avec les éventuelles données déjà enregistrées.
- Les colonnes `LieuAtelier`, `Description` et `Enseignant` continuent d'ajouter automatiquement les nouvelles valeurs aux choix Grist, à condition d'être configurées en Choix unique.


## V13 — Année scolaire obligatoire à la création d'un cours

- Le formulaire de création de cours comporte désormais un champ dédié « Année scolaire », obligatoire.
- La liste est alimentée avec les années présentes dans les tables et l'année scolaire courante ; elle est initialisée sur l'année du sélecteur général.
- La référence atelier automatique, le contrôle d'unicité de la description et l'enregistrement du cours utilisent l'année choisie dans le formulaire.
- Changer l'année scolaire générale synchronise le champ du formulaire ; changer l'année du formulaire recalcule la prochaine référence.


## V14 — Génération des séances

- La configuration annuelle propose un bouton explicite « Générer / actualiser les séances » pour l'année sélectionnée.
- Les séances sont générées à partir des cours de l'année, du jour de la semaine et des dates propres au cours lorsqu'elles sont renseignées. À défaut, la période retenue va du 15 septembre au 10 juillet.
- Les vacances et ponts sont lus en direct dans l’API du jeu de données officiel « Le calendrier scolaire » du ministère, filtrée sur la zone C et l’année scolaire sélectionnée ; les jours fériés nationaux sont également exclus.
- Chaque séance est créée dans `SEANCES_ARTS_PLASTIQUES` avec `AnneeScolaire`, les références d'atelier, `DateSeance` et l'état initial « Prévue ».
- La génération est incrémentale : les séances déjà présentes pour le même atelier et la même date sont ignorées. Aucune séance ni présence existante n'est supprimée ou remplacée.
- La génération demande une confirmation avant toute écriture et indique le nombre de séances ajoutées, déjà présentes ou ignorées.
- Correction complémentaire : la validation de l'année scolaire du formulaire de création de cours intervient désormais avant les contrôles de référence.

Source du calendrier scolaire : https://data.education.gouv.fr/explore/dataset/fr-en-calendrier-scolaire/ (jeu de données officiel du ministère, interrogé via son API ouverte).


## V15 — Génération des séances d'un cours nouvellement créé

- Après la création d'un cours, le formulaire active un bouton « Générer les séances » dédié à ce cours.
- Ce bouton utilise les informations réellement enregistrées dans `ATELIERS_ARTS_PLASTIQUES` (année, jour, dates, référence Grist) et génère uniquement les séances de ce nouvel atelier.
- Le bouton de génération annuelle V14 reste disponible pour planifier l'ensemble des cours de l'année sélectionnée.
- Les deux modes utilisent la même logique de calendrier officiel zone C et jours fériés, et conservent les séances déjà présentes.


## V16 — Import de l'historique des séances et des présences

- Ajout d'un onglet dédié à l'import de l'historique depuis un fichier Excel ou CSV.
- Les en-têtes de séance sont interprétés comme des lundis de semaine ; le jour réel est calculé à partir du champ `JourAtelier` de l'atelier correspondant.
- Une table de correspondance permet d'associer les libellés historiques aux ateliers de l'année dans Grist.
- `1` crée une présence avec `Presence=true` ; `abs` crée une absence explicite avec `Presence=false` ; une cellule vide ne crée aucune ligne.
- `Férié` crée une séance avec `EtatSeance=Férié`, sans ligne individuelle dans `SUIVI_PRESENCE`.
- Les séances sont créées une seule fois par année, atelier et date. Une séance déjà marquée `Prévue` peut être requalifiée en `Réalisée` ou `Férié`.
- Les présences existantes ne sont jamais remplacées ; les doublons, correspondances ambiguës, dates non reconnues et conflits d'état bloquent l'import avant confirmation.
- Les colonnes de référence de `SUIVI_PRESENCE` sont renseignées avec les identifiants de lignes Grist correspondants (inscription, atelier et séance).
