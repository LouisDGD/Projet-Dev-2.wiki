# Diagramme Use Case

<img width="720" height="600" alt="Diagramme_Use_Case drawio" src="https://github.com/user-attachments/assets/a1cd9d11-ed1a-448c-bdf6-0d66c5aa6c58" />

Version | Date | Modification | Usage IA
-- | -- | -- | --
v0.1 | 29/10/2026 | Version initiale | Aucun

Fichier source : [use-case.drawio](https://github.com/user-attachments/files/34146550/use-case.drawio)

# Fiches Use Case
* Choix Louis
* Choix Valentin
* F-03 : Compléter une fiche (diagnostic et résultat) Loïc Martin

## Choix Louis

## F-02 : Consultation des données pour les réparateurs

| Version | Date | Modification | Usage IA |
|---|---|---|---|
| v0.1 | 31/10/2026 | Version initiale F-02 | Proposition de rédaction par Claude Opus 5.5, relue par l'équipe |

### Résumé
Le réparateur consulte la liste des objets de la session en cours et prend en charge l'objet de son choix en inscrivant son nom.

### Acteurs
- **Acteur principal** : Réparateur
- **Acteurs secondaires** : Coordinatrice

### Préconditions
Aucune

### Postconditions
- **En cas de succès** : Le nom du réparateur est inscrit sur la fiche de l'objet choisi, dont l'état passe à « en cours ».
- **En cas d'échec** : Aucune donnée modifiée.

### Scénario nominal
1. Le réparateur ouvre l'écran principal.
2. Le système affiche les objets de la session en cours, triés par ordre d'arrivée, avec pour chacun le nom du visiteur, le type d'objet, le réparateur et l'état (en attente, en cours, terminé).
3. Le réparateur sélectionne un objet en attente.
4. Le réparateur encode son nom.
5. Le système vérifie que l'objet n'est pas déjà pris en charge, puis inscrit le nom du réparateur sur la fiche.
6. Le système affiche la liste mise à jour, avec le nom du réparateur et l'état « en cours ».

### Scénarios alternatifs
**2.a. Aucun objet** : si aucune fiche n'a été créée pendant la session, le système affiche un message indiquant que la liste est vide.
**3.a. Consultation seule** : si l'acteur ne sélectionne aucun objet (par exemple la coordinatrice qui vérifie qui travaille sur quoi), le cas d'utilisation se termine sans modification.
**4.a. Nom vide** : si aucun nom n'est encodé, la prise en charge est refusée avec un message d'erreur explicatif.
**5.a. Objet déjà pris en charge** : si un autre réparateur a déjà pris l'objet, la prise en charge est refusée avec un message indiquant son nom.

### Traçabilité
- **Exigences couvertes** : EF-02.1, EF-02.2, EF-02.3
- **Données impliquées** : D-01 (lecture), D-02 (lecture / modification), D-03 (lecture)

## F-03 : Compléter une fiche (diagnostic et résultat) Loïc Martin

| Version | Date | Modification | Usage IA |
|---|---|---|---|
v1.0 | 3/10/2026 | Proposition initiale | Aucune IA utilisée mais la structure est basée sur celle de la F-03 générée par IA sur le [wiki](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Diagramme-Use-Case-et-fiches#f-03--f-03---lancer-un-test-sur-un-site-web) dev II |

### Résumé

Le réparateur qui, après avoir fait son diagnostic et/ou a fini sa réparation complète la fiche existante de l'objet dont il s'occupe. Il doit pouvoir ajouter son diagnostic et choisir un statut après son intervention (réparé, non-réparable, à suivre). Ceci se fait bien par le réparateur.

### Acteurs

Acteur principal : Réparateur (déclenchement à la demande)

### Déclencheurs

Après l'intervention du réparateur, il modifie le diagnostic (EF-03.1) et ensuite le résultat (EF-03.2) sur la fiche de l'objet dont il s'occupe.

### Préconditions

La fiche de réparation de l'objet est créé (D-02).
L'énumération Résultat comprend les différents résultats possible. (réparé, non-réparable, à suivre)

### Postconditions

**En cas de succès :** Le résultat de la réparation ne prend que 3 formes (RM-02) ; Le rapport pour la commune prend en compte si l'objet a été réparé (RM-07) ; La fiche de réparation (D-02) est mise à jour avec un diagnostic et un résultat de l'intervention. L'affichage de la fiche est rafraichi pour afficher le diagnostique (EF-03.1) et le résultat (EF-03.2).

**En cas d'échec :** le diagnostic reste vide et le résultat reste vide. L'utilisateur sait que l'enregistrement a raté.

### Scénario nominal

*Déclenchement par le réparateur, dans la fiche de réparation de l'objet dont il s'occupe*

1. Le réparateur sélectionne la fiche de l'objet dont il s'occupe (F-02).
2. Le réparateur appuie sur le diagnostic et entre un texte décrivant son diagnostic (D-02).
3. Le système recharge la fiche avec les changements affichés. 
4. Le réparateur appuie sur le résultat et choisit une des 3 formes possibles (RM-02). Le résultat est enregistré (D-02). L'état de l'objet dans la fiche (D-02) passe de "en cours" à "terminé".
5. Le système recharge la fiche avec les changements affichés. 

### Scénarios alternatifs

A. Changement de diagnostique : le visiteur revient avec son ancien objet mais l'objet ne fonctionne toujours pas après la réparation. Les étapes 1 à 5 sont les mêmes mais le diagnostique peut être changé pour correspondre à la nouvelle panne.

### Traçabilité
* **Exigences couvertes :** EF-03.1, EF-03.2
* **Règles métier concernées :** RM-02, RM-03
* **Données impliquées :** D-02 (consulter, Ajout du diagnostic et du résultat)
* **Exigences non fonctionnelles concernées :** ENF-05 (exécution et affichage rapide)
* **Questions ouvertes liées :** Q-04, Q-07