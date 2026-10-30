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