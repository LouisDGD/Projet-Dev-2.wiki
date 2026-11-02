# F-01 — Enregistrer les informations d'un objet à l'accueil - Louis DEGAND
```mermaid
sequenceDiagram
    autonumber
    actor B as Bénévole de l'accueil
    participant I as Interface (saisie)
    participant TO as TypeObjet
    participant V as Visiteur
    participant F as Fiche
    participant R as RegistreFiches
 
    Note over I,TO: Liste fixe des types (D-03), sans saisie libre
    B->>I: Ouvrir le formulaire d'enregistrement
    I->>TO: Lister les types d'objets
    TO-->>I: Types disponibles
    I-->>B: Affiche le formulaire avec liste déroulante
 
    B->>I: Saisir le nom du visiteur
    B->>I: Choisir le type d'objet
    B->>I: Saisir la description de l'objet
    B->>I: Saisir la marque (facultatif)
 
    alt Le visiteur a donné son accord
        B->>I: Cocher la case d'accord
        I-->>B: Débloque téléphone et e-mail
        B->>I: Saisir téléphone et/ou e-mail (facultatifs)
    else Pas d'accord
        Note over I: Champs téléphone et e-mail restent bloqués (RM-05, EF-07.1)
    end
 
    B->>I: Valider l'enregistrement
 
    alt Visiteur déjà connu (nom)
        I->>V: Récupérer le visiteur existant
        V-->>I: Visiteur
    else Nouveau visiteur
        I->>V: Créer le visiteur (nom, coordonnées si accord)
        V-->>I: Visiteur créé
    end
 
    I->>F: Créer la fiche (état = EN_ATTENTE, réparateur = aucun)
    F-->>I: Fiche créée
    I->>R: ajouter_fiche(fiche)
    R->>R: Placer en fin de file (premier arrivé, premier servi)
    R-->>I: Fiche enregistrée
    I-->>B: Confirme et affiche la fiche en fin de file
```
# Diagramme de séquence : F-02 « Consultation des données pour les réparateurs » - Valentin THIEL

*L’IA Claude Opus 5.5 a été utilisée uniquement pour relire ce texte et ce diagramme et vérifier leur cohérence avec la fiche use case et le cahier des charges*

Le diagramme ci-dessous décrit le cas d'utilisation F-02. Il vérifie que le diagramme de classes permet de réaliser ce scénario : chaque message correspond  à une méthode ou à une propriété du diagramme de classes.

<img width="1143" height="815" alt="sequence-F02 drawio" src="https://github.com/user-attachments/assets/70458ee1-75b8-4608-ad61-ae9f810d46fd" />

## Scénario nominal : le réparateur consulte les fiches du registre et sélectionne celle qu'il prend en charge
Ce diagramme suit le scénario nominal de la fiche F-03 : le réparateur modifie le diagnostic et le résultat de la fiche de réparation de l'objet dont il s'occupe.

## Déroulement

Le réparateur consulte la file d'attente.

Le système affiche la liste des fiches triées par ordre chronologique.

Le réparateur choisit une fiche, il encode son nom et la prend en charge.

## Les cas possibles (bloc alt)

| Condition | Résultat |
|---|---|
| Nom non vide et fiche en attente | Le réparateur est inscrit sur la fiche, dont l'état passe à « en cours ». La fiche mise à jour est renvoyée.|
| Nom vide | Refus, avec un message indiquant que le nom est obligatoire. Aucune donnée n'est modifiée. |
| Fiche plus en attente | Refus, avec le nom du réparateur déjà inscrit. Aucune donnée n'est modifiée. |

## Choix de conception illustrés

* Le réparateur passe toujours par le registre pour obtenir les fiches.

* La vérification se fait directement au niveau de sa fiche en vérifiant son état.

* Les erreurs sont interceptées et renvoient chacune un message unique la décrivant.

* Il n'y a pas d'attribution automatique, seul un réparateur peut encoder son nom sur une fiche en passant par la fonctionnalité.


# Diagramme de séquence : F-03 « Compléter une fiche (diagnostic et résultat) » - Loïc MARTIN
*Aucune IA n'a été utilisée pour la création de ce diagramme ou la rédaction du texte.*

Le diagramme ci-dessous décrit le cas d'utilisation F-03. Il vérifie que le diagramme de classes permet de réaliser ce scénario : chaque message correspond  à une méthode ou à une propriété du diagramme de classes.

<img width="593" height="607" alt="diag_seg_F03 drawio" src="https://github.com/user-attachments/assets/0963efc8-fa7b-408b-a1ee-cabc8b091079" />

## Scénario nominal : le réparateur modifie la fiche
Ce diagramme suit le scénario nominal de la fiche F-03 : le réparateur modifie le diagnostic et le résultat de la fiche de réparation de l'objet dont il s'occupe.

## Déroulement

Le réparateur sélectionne la fiche de l'objet dont il s'occupe (F-02).

Le système affiche la fiche de l'objet.

Le réparateur appuie sur le diagnostic et entre un texte décrivant son diagnostic (D-02).

Le système enregistre et recharge la fiche avec les changements affichés.

Le réparateur appuie sur le résultat et choisit une des 3 formes possibles (RM-02).

Le résultat est enregistré (D-02). L'état de l'objet dans la fiche (D-02) passe de "en cours" à "terminé".

Le système recharge la fiche avec les changements affichés.

## Choix de conception illustrés

* Le registre retrouve les fiches. Le réparateur utilise la fiche pour la modifier. Le registre permet de retrouver la fiche parmi toutes celles de la session.

* La validation du diagnostic est portée par la méthode dans la fiche. C’est Fiche.modifier_diagnostic() qui refuse un texte vide ou composé uniquement d’espaces et renvoie le motif du refus.

* Le passage à l’état « terminé » est un effet de modifier_resultat(). Enregistrer le résultat fait passer l’état à « terminé » dans le même appel : il est impossible d’avoir une fiche avec un résultat mais un état resté « en cours » (D-02).

* Le résultat est choisi dans une liste fermée. Le système propose les trois valeurs de Resultat (réparé, non réparable, à suivre, RM-02), sans saisie libre. modifier_resultat() vérifie en plus le type reçu avant d’enregistrer.

* Le diagnostic et le résultat sont deux étapes indépendantes. Le réparateur appuie sur chaque champ séparément (EF-03.1 et EF-03.2), et l’enregistrement de l’un n’est pas conditionné à l’autre : le diagramme montre l’ordre habituel pensé mais non imposé.