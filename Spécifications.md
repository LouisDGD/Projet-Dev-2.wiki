# Degand Louis

Aucun outil d'intelligence artificielle n'a été utilisé, ni pour la création, ni pour la correction ni pour la pertinence.

## Méthode 1
### Signature

def ajout_file_attente(self, fiche: Fiche) -> None:

---
### Pointeur vers le code

https://github.com/LouisDGD/Projet-Dev-2/blob/e9ece80324481db32e85cbbe15b064d689c7fd06/project/domaine/registre.py#L11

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

        PRE : aucune.
        POST : L'élément est ajouté a la file d'attente file_attente[].

---
## Méthode 2
### Signature

def prochain_id(self) -> int(id):

---
### Pointeur vers le code

 https://github.com/LouisDGD/Projet-Dev-2/blob/4ff928e4e99038c482e0789ac3968c93cbf25d2e/project/domaine/registre.py#L19

---
### Tableau valeurs entrée/sortie
|État initial|Fichier avant appel|Valeur de retour|Effet de la méthode|Fichier après|
|:---|:---|---:|:---|:---|
|  Registre vide  | []   |  1  | Aucun   | []   |
| Registre avec 1 fiche   |  [F(id=1)]   | 2   |  Aucun  |  [F(id=1)]   |
|  Registre avec plusieurs fiches  | [F(id=1), F(id=83)]    | 84   | Aucun   | [F(id=1), F(id=83)]      |
|  Ids dans le désordre  |  [F(id=1), F(id=83), F(id=5)]      |  84  |  Aucun   |  [F(id=1), F(id=83), F(id=5)]  |
---
### Spécification PRE/POST

        PRE : aucune.
        POST : L'id est renvoyé

---
## Méthode 3
### Signature

def trouver_visiteur(self, nom, prenom) -> Visiteur:

---
### Pointeur vers le code

https://github.com/LouisDGD/Projet-Dev-2/blob/885e213baca5a9fe360c88cd6c963be7a581eedc/project/domaine/registre.py#L28

---
### Tableau valeurs entrée/sortie
|État initial|Fichier avant appel|Valeur de retour|Effet de la méthode|Fichier après|
|:---|:---|---:|:---|:---|
|  Registre vide (exemple, on cherche "Degand" et "Martin" |  []  |  None  |  Aucun  |  []  |
|  Visiteur existe, on renvoie sa fiche ("Degand,"Martin") |  [F1,F2]  | V1   | Aucun   |  [F1,F2]  |
| Mauvaises majuscules ("DEGAnD", "MaRTin")   |  [F1,F2]   |  V1  | Aucun   |  [F1,F2]  |
|  Bon nom mais mauvais prénom ("Degand","Martine") | [F1?F2]  |  None  |  Aucun  |   [F1,F2] | 
---
### Spécification PRE/POST


        PRE : aucune.
        POST : renvoie la premiere fiche dont le nom et le prénom correspondent , renvoie none si une des deux données ne correspond pas


---
# Thiel Valentin

L’IA Claude Opus 5.5 en effort moyen a été utilisée pour vérifier la cohérence des spécifications avec le code et l'orthographe.
[Lien](https://ephec-my.sharepoint.com/:t:/g/personal/he202720_students_ephec_be/IQCZ69-fR4eqQ5pM0SUKEfxJAZveIsP4fwp6vlaMrx0-yYE?e=etpesm) vers le fichier txt contenant INPUT/OUTPUT, version intiale et version finale

## Méthode 1 : prendre_en_charge

### Signature

def prendre_en_charge(self, reparateur: Reparateur) -> None

Inscrit le réparateur qui prend en charge l'objet et passe la fiche en cours (EF-02.2, EF-02.3).

### Pointeur vers le code

[prendre_en_charge](https://github.com/LouisDGD/Projet-Dev-2/blob/5cefbd1e092378444ecd31d1a28a59863fcb8336/project/domaine/fiche.py#L145)

### Tableau valeurs entrée/sortie

| État initial Fiche(etat, reparateur) | reparateur | Valeur de retour | État final Fiche(etat, reparateur) |
|---|---|---|---|
| Fiche1(Etat.EN_ATTENTE, None) | Reparateur("THIEL", "Valentin", "Grille-pain") | None | Fiche1(Etat.EN_COURS, THIEL) |
| Fiche1(Etat.EN_ATTENTE, None) | "THIEL" | TypeError | Fiche1(Etat.EN_ATTENTE, None) |
| Fiche1(Etat.EN_ATTENTE, None) | Reparateur("   ", "Valentin", "Grille-pain") | ValueError | Fiche1(Etat.EN_ATTENTE, None) |
| Fiche2(Etat.EN_COURS, DEGAND) | Reparateur("THIEL", "Valentin", "Grille-pain") | ValueError | Fiche2(Etat.EN_COURS, DEGAND) |
| Fiche3(Etat.TERMINE, MARTIN) | Reparateur("THIEL", "Valentin", "Grille-pain") | ValueError | Fiche3(Etat.TERMINE, MARTIN) |

### Spécification PRE/POST

	PRE: aucune.
	POST: la fiche contient le réparateur reçu et son état est Etat.EN_COURS.
	Exceptions:
	  - TypeError si reparateur n'est pas un Reparateur
	  - ValueError si le nom du réparateur est vide
	  - ValueError si l'état de la fiche n'est pas Etat.EN_ATTENTE
	  Dans ces cas, la fiche n'est pas changée.
---

## Méthode 2 : fiches_par_ordre_arrivee

### Signature

def fiches_par_ordre_arrivee(self) -> list[Fiche]

Renvoie les fiches de la file d'attente, de la plus ancienne à la plus récente (EF-01.3).

### Pointeur vers le code

[fiches_par_ordre_arrivee](https://github.com/LouisDGD/Projet-Dev-2/blob/5cefbd1e092378444ecd31d1a28a59863fcb8336/project/domaine/registre.py#L55)

### Tableau valeurs entrée/sortie

| État initial file_attente | Valeur de retour | État final file_attente |
|---|---|---|
| [] | [] | [] |
| [Fiche1(datetime(2026, 11, 14, 14, 30))] | [Fiche1] | [Fiche1] |
| [Fiche1(datetime(2026, 11, 14, 14, 30)), Fiche2(datetime(2026, 11, 14, 14, 5)), Fiche3(datetime(2026, 11, 14, 14, 15))] | [Fiche2, Fiche3, Fiche1] | [Fiche1, Fiche2, Fiche3] |
| [Fiche1(datetime(2026, 11, 14, 14, 30)), Fiche2(datetime(2026, 11, 14, 14, 30))] | [Fiche1, Fiche2] | [Fiche1, Fiche2] |

### Spécification PRE/POST

	PRE: aucune.
	POST: renvoie une nouvelle liste contenant toutes les fiches de file_attente,
	triées par date_arrivee croissante.
	Les fiches qui ont la même date_arrivee gardent leur ordre dans file_attente.
	Renvoie une liste vide si file_attente est vide.
	file_attente n'est pas modifiée.
	Exceptions: aucune.

---

## Méthode 3 : trouver_fiche

### Signature

def trouver_fiche(self, nom_visiteur: str, prenom_visiteur: str) -> list[Fiche]

Renvoie toutes les fiches d'un visiteur à partir de son nom et de son prénom (EF-04.1).

### Pointeur vers le code

[trouver_fiche](https://github.com/LouisDGD/Projet-Dev-2/blob/5cefbd1e092378444ecd31d1a28a59863fcb8336/project/domaine/registre.py#L78)

### Tableau valeurs entrée/sortie

| État initial historique | nom_visiteur | prenom_visiteur | Valeur de retour | Exception | État final historique |
|---|---|---|---|---|---|
| [] | "DERICK" | "Maxime" | [] | Aucune | [] |
| [Fiche1("DERICK", "Maxime"), Fiche2("DUBRUILLE", "Xavier"), Fiche3("KABASELE", "Greg")] | "DERICK" | "Maxime" | [Fiche1] | Aucune | [Fiche1, Fiche2, Fiche3] |
| [Fiche1("DERICK", "Maxime"), Fiche2("DUBRUILLE", "Xavier"), Fiche3("KABASELE", "Greg")] | " derick " | "MAXIME" | [Fiche1] | Aucune | [Fiche1, Fiche2, Fiche3] |
| [Fiche1("DERICK", "Maxime"), Fiche2("DUBRUILLE", "Xavier"), Fiche3("KABASELE", "Greg")] | "DERICK" | "Xavier" | [] | Aucune | [Fiche1, Fiche2, Fiche3] |
| [Fiche1("DERICK", "Maxime"), Fiche2("DUBRUILLE", "Xavier"), Fiche3("KABASELE", "Greg")] | "THIEL" | "Valentin" | [] | Aucune | [Fiche1, Fiche2, Fiche3] |
| [Fiche1("DERICK", "Maxime", 14/11/2026), Fiche2("DERICK", "Maxime", 01/01/2022)] | "DERICK" | "Maxime" | [Fiche2, Fiche1] | Aucune | [Fiche1, Fiche2] |
| [Fiche1("DERICK", "Maxime"), Fiche2("DUBRUILLE", "Xavier"), Fiche3("KABASELE", "Greg")] | 123 | "Maxime" | / | TypeError | [Fiche1, Fiche2, Fiche3] |
| [Fiche1("DERICK", "Maxime"), Fiche2("DUBRUILLE", "Xavier"), Fiche3("KABASELE", "Greg")] | "DERICK" | None | / | TypeError | [Fiche1, Fiche2, Fiche3] |

### Spécification PRE/POST

	PRE: aucune.
	POST: renvoie une nouvelle liste contenant toutes les fiches de historique dont le visiteur a le nom et le prénom donnés, sans tenir compte des majuscules ni des espaces autour. Les fiches sont triées par date_arrivee croissante. Renvoie une liste vide si aucune fiche ne correspond.
	historique n'est pas modifié.
	Exceptions:
	  - TypeError si nom_visiteur ou prenom_visiteur n'est pas un str.
	  Dans ce cas, historique n'est pas modifié.
---
# Martin Loïc

Aucune IA n'a été utilisée. Ni pour la création, ni pour la vérification.

## Méthode 1 : modifier_diagnostic

### Signature

def modifier_diagnostic(self, diagnostic: str) -> None:

---

### Pointeur vers le code

lien vers [modifier_diagnostic](https://github.com/LouisDGD/Projet-Dev-2/blob/e9ece80324481db32e85cbbe15b064d689c7fd06/project/domaine/fiche.py#L22-L38)

---

### Tableau valeurs entrée/sortie

|Fiche (diagnostic)|diagnostic|Valeur de retour|diagnostic après|
|:---|:---|:---|:---|
|None|"nouveau diag"|None|"nouveau diag"|
|"diag existant"|"nouveau diag"|None|"nouveau diag"|
|None|Fiche|TypeError|None|
|None|""|ValueError|None|
|"diag existant"|"   "|ValueError|"diag existant"|

---

### Spécification PRE/POST

        PRE : aucune.
        POST : la fiche contient un diagnostic qui est un str de taille variable.
        Les autres attributs sont inchangés.
        Exceptions :
             ValueError si le diagnostic est vide
             TypeError si le diagnostic n'est pas un str
           Dans ce cas, diagnostic n'est pas changé

---

## Méthode 2 : modifier_resultat

### Signature

def modifier_resultat(self, resultat: Resultat) -> None:

---

### Pointeur vers le code

lien vers [modifier_resultat](https://github.com/LouisDGD/Projet-Dev-2/blob/e9ece80324481db32e85cbbe15b064d689c7fd06/project/domaine/fiche.py#L40-L57)

---

### Tableau valeurs entrée/sortie

|Fiche (resultat)|Fiche (etat)|resultat|Valeur de retour|resultat après|etat après|
|:---|:---|:---|:---|:---|:---|
|None|Etat.EN_COURS|""|TypeError|None|Etat.EN_COURS|
|None|Etat.EN_ATTENTE|123|TypeError|None|Etat.EN_ATTENTE|
|Resultat.REPARE|Etat.TERMINE|Resultat.REPARE|ValueError|Resultat.REPARE|Etat.TERMINE|
|None|Etat.EN_COURS|Resultat.NON_REPARABLE|None|Resultat.NON_REPARABLE|Etat.TERMINE|
|None|Etat.EN_COURS|Resultat.REPARE|None|Resultat.REPARE|Etat.TERMINE|

---

### Spécification PRE/POST

        PRE : aucune.
        POST : la fiche contient un resultat qui correspond à l'un des membres.
        L'attribut état devient Etat.TERMINE
        Les autres attributs sont inchangés.
        Ne renvoie rien.
        Exceptions :
             TypeError si le resultat n'est pas un membre de Resultat
             ValueError si le resultat est deja Resultat.REPARE
        Dans ces cas, resultat et état ne sont pas changés

---

## Méthode 3 : rappel_a_suivre

### Signature

def rappel_a_suivre(self) -> list[Fiche]:

---

### Pointeur vers le code

lien vers [rappel_a_suivre](https://github.com/LouisDGD/Projet-Dev-2/blob/e9ece80324481db32e85cbbe15b064d689c7fd06/project/domaine/registre.py#L33-L44)

---

### Tableau valeurs entrée/sortie

|État initial (file_attente)|Valeur de retour|État final (file_attente)|
|:---|:---|:---|
|[]|[]|[]|
|[Fiche1(Resultat.REPARE), Fiche2(Resultat.NON_REPARABLE)]|[]|[Fiche1(Resultat.REPARE), Fiche2(Resultat.NON_REPARABLE)]|
|[Fiche1(Resultat.REPARE), Fiche2(Resultat.NON_REPARABLE), Fiche3(Resultat.A_SUIVRE)]|[Fiche3(Resultat.A_SUIVRE)]|[Fiche1(Resultat.REPARE), Fiche2(Resultat.NON_REPARABLE), Fiche3(Resultat.A_SUIVRE)]|
|[Fiche1(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:30:00), Fiche2(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:35:00), Fiche3(Resultat.A_SUIVRE, date_arrivee = 2022-11-14 14:30:00)]|[Fiche3(Resultat.A_SUIVRE, date_arrivee = 2022-11-14 14:30:00), Fiche1(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:30:00), Fiche2(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:35:00)]|[Fiche1(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:30:00), Fiche2(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:35:00), Fiche3(Resultat.A_SUIVRE, date_arrivee = 2022-11-14 14:30:00)]|

---

### Spécification PRE/POST

        PRE : aucune.
        POST : renvoie une liste de fiches trié par ordre chronologique qui ont l'attribut résultat Resultat.A_SUIVRE
        Renvoie une liste vide si aucune fiche ne correspond.
        Ne modifie rien

---