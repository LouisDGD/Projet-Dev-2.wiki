# Diagramme Use Case

<img width="720" height="600" alt="Diagramme_Use_Case drawio" src="https://github.com/user-attachments/assets/a1cd9d11-ed1a-448c-bdf6-0d66c5aa6c58" />

Version | Date | Modification | Usage IA
-- | -- | -- | --
v0.1 | 29/10/2026 | Version initiale | Aucun

Fichier source : [use-case.drawio](https://github.com/user-attachments/files/34146550/use-case.drawio)

# Fiches Use Case
* F-01 : Enregistrer les informations d'un objet à l'accueil - Louis Degand
* F-02 : Consultation des données pour les réparateurs
* F-03 : Compléter une fiche (diagnostic et résultat) Loïc Martin

## F-01 : Enregistrer les informations d'un objet à l'accueil - Louis Degand

| Version | Date | Modification | Usage IA |
|---|---|---|---|
| v1.0 | 31/10/2026 | Version initiale F-01 | Relue et aide a la mise en format markdown par l'ia claude opus 5.5 en effort moyen |

### Résumé
Le bénévole de l'accueil enregistre l'objet qu'un visiteur apporte. Le système crée la fiche de réparation et la place en fin de file d'attente, pour qu'un réparateur puisse la prendre en charge.

### Acteurs
- **Acteur principal** : Bénévole de l'accueil
- **Acteurs secondaires** : Aucun

### Préconditions
- La liste des types d'objets est disponible dans le système (D-03).

### Postconditions
- **En cas de succès** : Une nouvelle fiche est enregistrée avec un numéro unique, l'état « en attente » et aucun réparateur. Elle est placée en fin de file d'attente. La date de dernière visite du visiteur est mise à jour.
- **En cas d'échec** : Aucune donnée modifiée.

### Scénario nominal
1. Le bénévole encode le nom et le prénom du visiteur.
2. Le système vérifie si le visiteur est déjà connu, puis l'indique au bénévole.
3. Le système affiche la liste des types d'objets.
4. Le bénévole choisit le type de l'objet dans la liste.
5. Le bénévole encode la description de la panne et, s'il la connaît, la marque de l'objet.
6. Le système affiche un récapitulatif de la fiche et demande confirmation.
7. Le bénévole confirme.
8. Le système vérifie que les champs obligatoires sont remplis, attribue un numéro à la fiche, l'enregistre avec l'état « en attente » et la place en fin de file d'attente.
9. Le système affiche le numéro de la fiche créée.

### Scénarios alternatifs
**2.a. Nouveau visiteur** : si aucun visiteur ne porte ce nom et ce prénom, le système crée un nouveau visiteur. Il n'est enregistré qu'à la confirmation de la fiche (étape 8).

**4.a. Choix invalide** : si le bénévole entre un numéro qui ne correspond à aucun type, le système affiche un message d'erreur et redemande le choix.

**5.a. Marque inconnue** : si le bénévole laisse la marque vide, la fiche est enregistrée sans marque.

**5.b. Coordonnées du visiteur** : si le visiteur accepte d'être recontacté, le bénévole encode son téléphone et/ou son e-mail. Ce cas relève de F-07 et n'est pas couvert par le MVP.

**7.a. Annulation** : si le bénévole ne confirme pas, le cas d'utilisation se termine sans enregistrer de fiche ni de visiteur.

**8.a. Champ obligatoire vide** : si le nom, le prénom ou la description est vide, l'enregistrement est refusé avec un message d'erreur explicatif, et le système redemande le champ manquant.

### Scénarios d'erreur
**8.b. Échec de l'enregistrement** : si les données ne peuvent pas être écrites (par exemple une fermeture brutale), aucune fiche existante n'est perdue ou abîmée (ENF-06). Le bénévole est informé que la fiche n'a pas été enregistrée.

### Traçabilité
- **Exigences couvertes** : EF-01.1, EF-01.2, EF-01.3
- **Règles métier concernées** : RM-05 (coordonnées seulement avec accord, voir 5.b)
- **Données impliquées** : D-01 (lecture / création / modification de la dernière visite), D-02 (création), D-03 (lecture)
- **Exigences non fonctionnelles concernées** : ENF-03 (utilisable sans aide par un bénévole), ENF-06 (aucune perte de données)
- **Questions ouvertes liées** : deux visiteurs avec le même nom et le même prénom sont considérés comme une seule personne (à confirmer avec Mme Moreau)

## F-02 : Consultation des données pour les réparateurs - Valentin Thiel

| Version | Date | Modification | Usage IA |
|---|---|---|---|
| v1.0 | 31/10/2026 | Version initiale F-02 | Relu et corrigé par Claude Opus 5.5 |

### Résumé
Le réparateur consulte les objets de la session en cours et prend en charge l'objet de son choix en inscrivant son nom.

### Acteurs
- **Acteur principal** : Réparateur
- **Acteurs secondaires** : Coordinatrice

### Préconditions
Aucune

### Postconditions
- **En cas de succès** : Le nom du réparateur est inscrit sur la fiche de l'objet choisi, dont l'état passe à « en cours ».
- **En cas d'échec** : Aucune donnée modifiée.

### Scénario nominal
1. Le réparateur consulte les objets de la session en cours.
2. Le système fournit les objets de la session, triés par ordre d'arrivée, avec pour chacun le nom du visiteur, le type d'objet, le réparateur et l'état (en attente, en cours, terminé).
3. Le réparateur choisit un objet en attente et encode son nom.
4. Le système vérifie que le nom n'est pas vide et que l'objet n'est pas déjà pris en charge, puis inscrit le nom du réparateur sur la fiche.

### Scénarios alternatifs
**2.a. Aucun objet** : si aucune fiche n'a été créée pendant la session, le système indique qu'il n'y a aucun objet.

**3.a. Consultation seule** : si l'acteur ne choisit aucun objet (par exemple la coordinatrice qui vérifie qui travaille sur quoi), le cas d'utilisation se termine sans modification.

**4.a. Nom vide** : si aucun nom n'est encodé, la prise en charge est refusée avec un message d'erreur explicatif.

**4.b. Objet déjà pris en charge** : si un autre réparateur a déjà pris l'objet, la prise en charge est refusée avec un message indiquant son nom.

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