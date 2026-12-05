# Compte rendu de la démo client avec Hassan le 26/11/2026

## Mise en situation
Hassan a joué le rôle du client lors du test de notre démo pour le logiciel "Repair Cafe". Il nous a fait des retours sur notre version actuelle du TUI. Nous n'avions pas de GUI à présenter.
Ce TUI comprenait différentes fonctionnalités : 

|ID|Fonctionnalité|Acteur(s)|
|-|-|-|
|F-01|Enregistrer les informations d'un objet à l'accueil|Bénévoles de l'accueil|
|F-02|Prise en charge des fiches par les réparateurs|Réparateurs, coordinatrice|
|F-03|Compléter une fiche (diagnostic et résultat)|Réparateurs|
|F-04|Rechercher une fiche|Réparateurs, bénévoles de l'accueil, coordinatrice|
|F-07|Gérer les coordonnées des visiteurs|Coordinatrice, bénévoles de l'accueil|
|F-08|Sauvegarde automatique des données|Système|


## Améliorations proposées
* Ajout d'un séparateur lorsqu'une fonctionnalité et/ou une entrée nous donne un résultat pour améliorer la lisibilité dans le terminal suite aux entrées utilisateurs
* Ajout d'un retour pendant les entrées utilisateurs quand on utilise une fonctionnalité pour la recommencer si le bénévole fait une erreur d'encodage ou de choix.
* Dans la fonctionnalité compléter une fiche (F-03), il faudrait revenir sur le menu aux deux options de modification au lieu de revenir sur le menu des fonctionnalités. De plus, il faudrait ajouter une entrée utilisateur "0" qui permet de revenir au menu d'avant si on a choisi la mauvaise option de modification. Enfin, il ne faut pas afficher les fiches déjà terminées.
* Lors de l'enregistrement des informations d'un objet (F-01), il serait plus judicieux de demander l'id du type objet au lieu de l'écrire pour une facilité d'utilisation renforcée. --> Fait
* Pour la prise en charge par les réparateurs (F-02), les réparateurs ne devraient pouvoir voir que les objets correspondant à leur spécialité (type d'objet). Ajout du "0" pour revenir en arrière. De plus, si le réparateur a un message d'erreur lors d'une tentative de prise en charge (fiche déjà prise en charge ou déjà réparée,...), on revient dans la liste de choix et non dans le menu des fonctionnalités. 
* Nous devrions demander les poids des types objets à la cliente au lieu d'attendre la fiche du réseau des Repair Cafes.
* Le logiciel devrait reconnaitre les visiteurs réguliers et les proposer comme choix de visiteur lors de la création de la fiche.

## Ajout de fonctionnalité
* Faire un historique des visiteurs, c'est à dire une recherche par visiteur où on verrait d'un coup d'œil toutes leur fiches.

## RM découverte
* Un visiteur n'a que 2 objets par session maximum et le deuxième objet arrive à la fin de la liste pour signifier son manque de priorité par rapport aux premières entrées des autres visiteurs.

# Plan de correction
Nous comptons modifier notre domaine pour prendre en compte la nouvelle RM.
Ensuite, nous allons corriger toutes nos erreurs et améliorer le TUI en effectuant toutes les améliorations
Enfin, nous mettrons en place la nouvelle fonctionnalité.

# Améliorations appliquées
