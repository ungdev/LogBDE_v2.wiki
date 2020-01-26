# Evènements

## Propriétés
  Nom
  Organisateur(s) [Individu / Groupe]
  Responsable(s)
  Période
    Début Installation (choix date / période dans l'UI)
    Début Event ( Date + Heure )
    Fin Event (choix date / durée dans l'UI)
    Fin Installation (choix date / durée dans l'UI)
  Emplacement(s)
  Statut
  [Lieux de stockages]
  Événement parent
  Sous événement(s)
  Liste d'objets
    Emplacement précédents (permet de retrouver un objet si utilisé par un évènement précédent mais non rendu)
    Objets manquant (permet location/achat)
    Utilisation consommable

??? Un évènement peut être un sous évenement d'un autre: Semaine d'intégration --> Soirée d'intégration
OU tag

### Détails propriétés

Si organisateur = individu, responsable = organisateur

Sur les dates et heures, possibilité de choisir soit en absolu (date) ou en relatif (durée) par rapport à un autre jalon (début/fin)

## Fonctionnalités

Marquage des objets comme ayant été livré à l'évènement (+ qui a livré)

Template d'évènement (pour les events récurrent, par exemple SDF, Barcamp, Afterwork, ...)

Génération de calendrier (pour export pour impression)
Mise en avant des objets à transférer en priorité (attaché aux évènements précedent et suivant)
  Exemple:
    Evenement A: 15h - 16h, salle A
    Evenement B: 16h30 - 18h, salle B
    Besoin du même objet aux deux évènements --> Génération d'un notification

Liste des objets de l'évènements + emplacement précédent

Export de la liste des objets de l'évènements (impression)
  Version juste avec les objets
  Version avec cases à cocher pour réception + retour de l'objet
  Version avec date réception/retour + responsables

Un évènement peut avoir plusieurs entités organisatrices

## Frontend

### Liste des évènements (onglet globales)

Mes évènements (en fonction de l'asso)

Evenements ou mon materiel est emprunté

### Evenement particulier

Liste des objets
  + emplacements précédents (stockage / emprunté / autre évènement )
