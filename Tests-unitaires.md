# Degand Louis

Info utilisation IA

## Méthode 1 :

### Signature

```

```

---

### Pointeur vers le code

Lien

---

### Tableau valeurs entrée/sortie

| État initial / entrée 1 | Entrée / paramètre 2 | Valeur de retour | Effet / état final 1 | État final 2 |
|:---|:---|:---|:---|:---|
| | | | | |
| | | | | |
| | | | | |

---

### Spécification PRE/POST

```

```

---

## Méthode 2 :
### Signature

```

```

---

### Pointeur vers le code

Lien

---

### Tableau valeurs entrée/sortie

| État initial / entrée 1 | Entrée / paramètre 2 | Valeur de retour | Effet / état final 1 | État final 2 |
|:---|:---|:---|:---|:---|
| | | | | |
| | | | | |
| | | | | |

---

### Spécification PRE/POST

```

```

---

## Méthode 3 :

### Signature

```

```

---

### Pointeur vers le code

Lien
---

### Tableau valeurs entrée/sortie

| État initial / entrée 1 | Entrée / paramètre 2 | Valeur de retour | Effet / état final 1 | État final 2 |
|:---|:---|:---|:---|:---|
| | | | | |
| | | | | |
| | | | | |

---

### Spécification PRE/POST

```

```

# Thiel Valentin

Info utilisation IA

## Méthode 1 :

### Signature

```

```

---

### Pointeur vers le code

Lien

---

### Tableau valeurs entrée/sortie

| État initial / entrée 1 | Entrée / paramètre 2 | Valeur de retour | Effet / état final 1 | État final 2 |
|:---|:---|:---|:---|:---|
| | | | | |
| | | | | |
| | | | | |

---

### Spécification PRE/POST

```

```

---

## Méthode 2 :
### Signature

```

```

---

### Pointeur vers le code

Lien

---

### Tableau valeurs entrée/sortie

| État initial / entrée 1 | Entrée / paramètre 2 | Valeur de retour | Effet / état final 1 | État final 2 |
|:---|:---|:---|:---|:---|
| | | | | |
| | | | | |
| | | | | |

---

### Spécification PRE/POST

```

```

---

## Méthode 3 :

### Signature

```

```

---

### Pointeur vers le code

Lien
---

### Tableau valeurs entrée/sortie

| État initial / entrée 1 | Entrée / paramètre 2 | Valeur de retour | Effet / état final 1 | État final 2 |
|:---|:---|:---|:---|:---|
| | | | | |
| | | | | |
| | | | | |

---

### Spécification PRE/POST

```

```

# Martin Loïc

Aucune IA n'a été utilisée, ni pour la création, ni pour la vérification.

## Méthode 1 : modifier_diagnostic

### Signature

```
def modifier_diagnostic(self, diagnostic: str) -> None:
```

---

### Pointeur vers le code

[Lien](https://github.com/LouisDGD/Projet-Dev-2/blob/e9ece80324481db32e85cbbe15b064d689c7fd06/project/domaine/fiche.py#XX)

---

### Tableau valeurs entrée/sortie

|Diagnostic avant| Argument| Exception attendue| Diagnostic après| Origine de la Valeur | Nom du test |
|:---|:---|:---|:---|:---|:---|
|None|"nouveau diag"|Aucune|"nouveau diag"|cas nominal, fiche vide|test_modifier_fiche_vide|
|"diag existant"|"nouveau diag"|Aucune|"nouveau diag"|cas nominal, remplacement|test_modifier_fiche_remplie|
|"diag existant"|"   nouveau diag"|Aucune|"nouveau diag"|test du strip avec du texte|test_modifier_fiche_avec_texte_strip|
|"diag existant"|"   "|ValueError|"diag existant"|test du strip sans texte|test_modifier_fiche_sans_texte_strip|
|"diag existant"|54|TypeError|"diag existant"|type invalide|test_type_invalide|
|None|""|ValueError|None|valeur limite pour la chaine vide|test_chaine_vide|
|None|"autres attributs?"|Aucune|"autres attributs?"|Est-ce que les autres attributs changent?|test_non_modification_attributs|

---

### Spécification PRE/POST

```
    PRE : aucune.
    POST : la fiche contient un diagnostic qui est un str de taille variable.
    Les autres attributs sont inchangés.
    Exceptions :
         ValueError si le diagnostic est vide
         TypeError si le diagnostic n'est pas un str
       Dans ce cas, diagnostic n'est pas changé
```

---

## Méthode 2 : rappel_a_suivre
### Signature 

```
def rappel_a_suivre(self) -> list[Fiche]:
```

---

### Pointeur vers le code

[Lien](https://github.com/LouisDGD/Projet-Dev-2/blob/e9ece80324481db32e85cbbe15b064d689c7fd06/project/domaine/registre.py#LXX)

---

### Tableau valeurs entrée/sortie

| État initial | Valeur de retour | État final | Origine de la valeur | Nom du test |
|:---|:---|:---|:---|:---|
|[]|[]|[]|cas limite, liste vide|test_liste_vide|
|[Fiche1(Resultat.REPARE), Fiche2(Resultat.NON_REPARABLE)]|[]|[Fiche1(Resultat.REPARE), Fiche2(Resultat.NON_REPARABLE)]|cas limite, liste sans Resultat.A_SUIVRE|test_liste_sans_a_suivre|
|[Fiche1(Resultat.REPARE), Fiche2(Resultat.NON_REPARABLE), Fiche3(Resultat.A_SUIVRE)]|[Fiche3(Resultat.A_SUIVRE)]|[Fiche1(Resultat.REPARE), Fiche2(Resultat.NON_REPARABLE), Fiche3(Resultat.A_SUIVRE)]|cas normal, une seule fiche à suivre|test_une_fiche_a_suivre|
|[Fiche1(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:30:00), Fiche2(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:35:00), Fiche3(Resultat.A_SUIVRE, date_arrivee = 2022-11-14 14:30:00)]|[Fiche3(Resultat.A_SUIVRE, date_arrivee = 2022-11-14 14:30:00), Fiche1(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:30:00), Fiche2(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:35:00)]|[Fiche1(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:30:00), Fiche2(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:35:00), Fiche3(Resultat.A_SUIVRE, date_arrivee = 2022-11-14 14:30:00)]|cas normal, plusieurs fiches triées| test_fiche_a_suivre_plusieurs|
|[Fiche1(Resultat.A_SUIVRE)]|[F1]|[Fiche1(Resultat.A_SUIVRE)]|cas limite, un élément unique à suivre|test_fiche_a_suivre_unique|

---

### Spécification PRE/POST

```
Renvoie la liste des fiches qui ont le résultat Resultat.A_SUIVRE
        PRE : aucune.
        POST : renvoie une liste de fiches trié par odre chronologique qui ont l'attribut résultat Resultat.A_SUIVRE
        Renvoie une liste vide si aucune fiche ne correspond.
        Ne modifie rien
```

---

## Méthode 3 : trouver_fiche

### Signature

```
    def trouver_fiche(self, nom_visiteur: str, prenom_visiteur: str) -> list[Fiche]:
```

---

### Pointeur vers le code

[Lien](https://github.com/LouisDGD/Projet-Dev-2/blob/e9ece80324481db32e85cbbe15b064d689c7fd06/project/domaine/registre.py#LXX)

---

### Tableau valeurs entrée/sortie

| État initial file_attente | nom_visiteur | prenom_visiteur | Valeur de retour | État final file_attente | Origine de la valeur | Nom du test |
|:---|:---|:---|:---|:---|:---|:---|
| [] | "Derick" | "Maxime" | [] | [] | file vide | test_file_vide |
| [Fiche1("Derick", "Maxime"), Fiche2("Dubruille", "Xavier"), Fiche3("Kabasele", "Greg")] | "Derick" | "Maxime" | [Fiche1("Derick", "Maxime")] | [Fiche1("Derick", "Maxime"), Fiche2("Dubruille", "Xavier"), Fiche3("Kabasele", "Greg")] | cas nominal | test_visiteur_trouve |
| [Fiche1("Derick", "Maxime"), Fiche2("Dubruille", "Xavier"), Fiche3("Kabasele", "Greg")] | "derick" | "MAXIME" | [Fiche1("Derick", "Maxime")] | [Fiche1("Derick", "Maxime"), Fiche2("Dubruille", "Xavier"), Fiche3("Kabasele", "Greg")] | vérification du title, cas normal | test_insensible_casse |
| [Fiche1("Derick", "Maxime"), Fiche2("Dubruille", "Xavier"), Fiche3("Kabasele", "Greg")] | "   Derick" | "Maxime   " | [Fiche1("Derick", "Maxime")] | [Fiche1("Derick", "Maxime"), Fiche2("Dubruille", "Xavier"), Fiche3("Kabasele", "Greg")] | vérification du strip, cas normal | test_insensible_espace |
| [Fiche1("Derick", "Maxime"), Fiche2("Dubruille", "Xavier"), Fiche3("Kabasele", "Greg")] | "Derick" | "Xavier" | [] | [Fiche1("Derick", "Maxime"), Fiche2("Dubruille", "Xavier"), Fiche3("Kabasele", "Greg")] | même nom, prénom différent | test_meme_nom_prenom_different |
| [Fiche1("Derick", "Maxime"), Fiche2("Dubruille", "Xavier"), Fiche3("Kabasele", "Greg")] | "Thiel" | "Valentin" | [] | [Fiche1("Derick", "Maxime"), Fiche2("Dubruille", "Xavier"), Fiche3("Kabasele", "Greg")] | cas normal, pas de correspondance| test_visiteur_inconnu |
| [Fiche1("Derick", "Maxime"), Fiche2("Dubruille", "Maxime")] | "Derick" | "Maxime" | [Fiche1("Derick", "Maxime")] | [Fiche1("Derick", "Maxime"), Fiche2("Dubruille", "Maxime")] | cas limite, même prénom mais nom différent donc pas de correspondance | test_meme_prenom_nom_different |
| [Fiche1("Derick", "Maxime")] | "Maxime" | "Derick" | [] | [Fiche1("Derick", "Maxime")] | cas limite, nom et prénom inversés | test_nom_prenom_inverse |
| [Fiche1("Derick", "Maxime")] | "" | "Maxime" | [] | [Fiche1("Derick", "Maxime")] | cas limite, nom vide| test_nom_vide |
| [Fiche1("Derick", "Maxime")] | "Derick" | "" | [] | [Fiche1("Derick", "Maxime")] | cas limite, prénom vide | test_prenom_vide |
| [Fiche1("Derick", "Maxime", 2026-11-14), Fiche2("Derick", "Maxime", 2022-01-01), Fiche3("Derick", "Maxime", 2024-06-01)] | "Derick" | "Maxime" | [Fiche1("Derick", "Maxime", 2026-11-14), Fiche2("Derick", "Maxime", 2022-01-01), Fiche3("Derick", "Maxime", 2024-06-01)] | [Fiche2("Derick", "Maxime", 2022-01-01), Fiche3("Derick", "Maxime", 2024-06-01), Fiche1("Derick", "Maxime", 2026-11-14)] | cas normal, test du tri chronologique| test_plusieurs_fiches_triees |

---

### Spécification PRE/POST

```
Renvoie toutes les fiches du visiteur dont le nom et le prénom sont donnés
        PRE : aucune.
        POST : renvoie une liste de fiches triée par ordre chronologique, dont le visiteur
        a le nom et le prénom donnés, sans tenir compte des majuscules ni des espaces autour.
        Renvoie une liste vide si aucune fiche ne correspond.
        Ne modifie rien
```