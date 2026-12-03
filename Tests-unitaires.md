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

## Méthode 1 : ajout_file_attente

### Signature

```
def ajout_file_attente(self, fiche: Fiche) -> None:
```

---

### Pointeur vers le code

[Lien](https://github.com/LouisDGD/Projet-Dev-2/blob/e9ece80324481db32e85cbbe15b064d689c7fd06/project/domaine/registre.py#LXX)

---

### Tableau valeurs entrée/sortie

|État initial|Fichier avant appel|Valeur de retour|Effet de la méthode|Fichier après|
|:---|:---|:---|:---|:---|
|  Registre vide  |  []  |  None  |   La fiche F1 est ajoutée |  [F1]  |
|  Registre avec une fiche  |  [F1]  | None   |  F2 est ajoutée a la fin de la file  |  [F1,F2]   |
|  Registre avec plusieurs fiches  |  [F1,F2]  |  None  |  F3 est ajoutée a la fin, l'ordre des anciennes ne change pas  | [F1,F2,F3]   |
|  Ajout d'une fiche déja présente  | [F1]   | None   | F1 est ajoutée a nouveau sans aucun tests de controle de doublon   | [F1,F1]   |

---

### Spécification PRE/POST

```
        PRE : aucune.
        POST : L'élément est ajouté a la file d'attente file_attente[].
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

| État initial / entrée 1 | Entrée / paramètre 2 | Valeur de retour | Effet / état final 1 | État final 2 |
|:---|:---|:---|:---|:---|
| | | | | |
| | | | | |
| | | | | |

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

| État initial / entrée 1 | Entrée / paramètre 2 | Valeur de retour | Effet / état final 1 | État final 2 |
|:---|:---|:---|:---|:---|
| | | | | |
| | | | | |
| | | | | |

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