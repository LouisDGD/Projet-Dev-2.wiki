# Degand Louis

Les tests de `modifier_resultat` et de `suppression_infos_personnelles` ont été générés avec l'aide de Claude (Anthropic), puis relus et exécutés par moi, sur base de deux tests écrits pour chacun par moi . Les tests de `prendre_en_charge` ont été écrits entièrelent par moi, Ce rapport (du moins ma partie) a été mis en forme avec l'aide de Claude sur base d'un brouillon fourni.

Tous les tests se trouvent dans `project/tests/testsUnit.py` et se lancent depuis `project/` avec :

```
python -m unittest tests.testsUnit -v
```

## Méthode 1 : modifier_resultat

### Signature

```
def modifier_resultat(self, resultat: Resultat) -> None:
```

---

### Pointeur vers le code

[Lien](https://github.com/LouisDGD/Projet-Dev-2/blob/93cf6eb1086d45e3df297acbf3008d528136514f/project/domaine/fiche.py#L115)

---

### Tableau valeurs entrée/sortie

| Résultat avant | Argument | Exception attendue | Résultat après | État après | Origine de la valeur | Nom du test |
|:---|:---|:---|:---|:---|:---|:---|
| None | Resultat.REPARE | Aucune | Resultat.REPARE | Etat.TERMINE | cas nominal, premier résultat | testPremierResultat |
| None | Resultat.NON_REPARABLE | Aucune | Resultat.NON_REPARABLE | Etat.TERMINE | cas nominal, l'état passe à terminé | testEtatPasseATermine |
| Resultat.A_SUIVRE | Resultat.REPARE | Aucune | Resultat.REPARE | Etat.TERMINE | cas normal, objet revenu puis réparé | testASuivreVersRepare |
| Resultat.REPARE | Resultat.NON_REPARABLE | ValueError | Resultat.REPARE | inchangé | objet déjà réparé | testDejaRepareRefuse |
| Resultat.A_SUIVRE | Resultat.A_SUIVRE | ValueError | Resultat.A_SUIVRE | inchangé | même résultat qu'avant | testMemeResultatRefuse |
| None | "réparé" | TypeError | None | inchangé | type invalide (texte au lieu d'un Resultat) | testTexteRefuse |
| None | None | TypeError | None | inchangé | cas limite, argument None | testNoneRefuse |

---

### Spécification PRE/POST

```
Modifie le resultat F-03 et passe l'état de l'intervention de cette session à terminé
PRE : aucune.
POST : la fiche contient un resultat qui correspond à l'un des membres.
L'attribut état devient Etat.TERMINE
Les autres attributs sont inchangés.
Ne renvoie rien.
Exceptions :
     TypeError si le resultat n'est pas un membre de Resultat
     ValueError si le resultat est deja Resultat.REPARE
     ValueError si le resultat est identique au résultat actuel
Dans ces cas, resultat et état ne sont pas changés
```

---

## Méthode 2 : suppression_infos_personnelles

### Signature

```
@staticmethod
def suppression_infos_personnelles(fiches: list[Fiche], date: datetime | None = None) -> list[Fiche]:
```

---

### Pointeur vers le code

[Lien](https://github.com/LouisDGD/Projet-Dev-2/blob/93cf6eb1086d45e3df297acbf3008d528136514f/project/domaine/registre.py#L95)

---

### Tableau valeurs entrée/sortie

La date de référence est fixée au 03/12/2026 12:00 pour que les tests ne dépendent pas de l'heure réelle. « Visite il y a X j » est la `date_arrivee` de la fiche par rapport à cette date. Tous les visiteurs ont un email et un téléphone.

| fiches | Valeur de retour | État final des visiteurs | Origine de la valeur | Nom du test |
|:---|:---|:---|:---|:---|
| [] | [] | / | cas limite, liste vide | testListeVide |
| [Fiche1(visiteur 1, accord, il y a 30 j)] | [] | coordonnées gardées | cas normal, visite récente | testVisiteRecenteGardee |
| [Fiche1(visiteur 1, accord, il y a 400 j)] | [Fiche1] | accord False, email et tél. None | cas nominal, visite de plus d'un an | testVisiteAncienneEffacee |
| [Fiche1(visiteur 1, accord, il y a 400 j)] | [Fiche1] | email None | vérifie l'effacement réel de l'email | testEmailEfface |
| [Fiche1(visiteur 1, accord, il y a 364 j)] | [] | coordonnées gardées | valeur limite, juste sous un an | testJusteSousUnAn |
| [Fiche1(visiteur 1, accord, il y a 365 j)] | [Fiche1] | coordonnées effacées | valeur limite, pile un an | testPileUnAn |
| [Fiche1(visiteur 1, sans accord, il y a 400 j)] | [] | rien à effacer | visiteur sans accord | testSansAccordIgnore |
| [Fiche1(visiteur 1, accord, il y a 500 j), Fiche2(visiteur 1, accord, il y a 10 j)] | [] | coordonnées gardées | la dernière visite compte, pas la plus ancienne | testVisiteRecenteProtegeAncienne |
| [Fiche1(visiteur 1, accord, il y a 400 j), Fiche2(visiteur 2, accord, il y a 10 j)] | [Fiche1] | visiteur 1 effacé, visiteur 2 gardé | deux visiteurs traités séparément | testDeuxVisiteursSepares |

---

### Spécification PRE/POST

```
Efface les coordonnées des visiteurs dont la dernière visite date d'un an ou plus (RGPD).
PRE : chaque fiche de fiches a une date_arrivee de type datetime.
      date est un datetime ou None (None = maintenant).
POST : pour chaque visiteur avec accord dont la fiche la plus récente date
       d'au moins 365 jours avant date, accord devient False et email
       et num_tel deviennent None.
       Renvoie la liste des fiches modifiées (à sauvegarder),
       ou une liste vide si aucune fiche n'est concernée.
       Les visiteurs sans accord et les visites récentes ne sont pas modifiés.
```

Remarque : si deux fiches partagent le même objet `Visiteur`, seule la première est renvoyée. Après le premier effacement, `accord` vaut `False` et la deuxième fiche est ignorée, donc elle ne serait pas re-sauvegardée.

---

## Méthode 3 : prendre_en_charge

### Signature

```
def prendre_en_charge(self, reparateur: Reparateur) -> None:
```

---

### Pointeur vers le code

[Lien](https://github.com/LouisDGD/Projet-Dev-2/blob/93cf6eb1086d45e3df297acbf3008d528136514f/project/domaine/fiche.py#L136)

---

### Tableau valeurs entrée/sortie

| État avant | Réparateur avant | Argument | Exception attendue | Réparateur après | État après | Origine de la valeur | Nom du test |
|:---|:---|:---|:---|:---|:---|:---|:---|
| Etat.EN_ATTENTE | None | Reparateur("Degand", "Louis", "IA") | Aucune | Reparateur("Degand", "Louis", "IA") | Etat.EN_COURS | cas nominal, le réparateur est enregistré | testReparateurEnregistre |
| Etat.EN_ATTENTE | None | Reparateur("Degand", "Louis", "IA") | Aucune | Reparateur("Degand", "Louis", "IA") | Etat.EN_COURS | cas nominal, l'état passe à en cours | testEtatEnCours |
| Etat.EN_COURS | Reparateur("Degand", "Louis", "IA") | Reparateur("Martin", "Loic", "Velo") | ValueError | Reparateur("Degand", "Louis", "IA") | Etat.EN_COURS | objet déjà pris en charge | testDejaPrisEnChargeRefuse |

---

### Spécification PRE/POST

```
Inscrit le réparateur qui prend en charge l'objet.
PRE : aucune.
POST : la fiche contient le réparateur reçu et son état est Etat.EN_COURS.
Exceptions :
    TypeError si reparateur n'est pas un Reparateur
    ValueError si le nom du réparateur est vide
    ValueError si la fiche n'est pas Etat.EN_ATTENTE
    Dans ce cas, la fiche n'est pas modifiée.
```

Remarque : la vérification « nom du réparateur vide » ne peut pas être testée. Le constructeur de `Reparateur` refuse déjà un nom vide ou fait d'espaces, donc on ne peut pas créer de réparateur qui atteigne cette ligne.


# Thiel Valentin

Ces spécifications ont été rédigées par moi-même. Le code des tests unitaires associé a été rédigé en collaboration avec l'IA Claude Opus 5.5 en effort moyen.

Tous les tests se trouvent dans `project/tests/registre.py` et se lancent depuis `project/` avec :

```
python -m unittest tests.registre -v
```

## Méthode 1 : trouver_par_id

### Signature

```
def trouver_par_id(self, id_fiche: int) -> Fiche | None:
```

---

### Pointeur vers le code

[Lien](https://github.com/LouisDGD/Projet-Dev-2/blob/b446bc31d10e727771a568e7927b969098b78403/project/tests/registre.py#L120)

---

### Tableau valeurs entrée/sortie

| État initial file_attente | id_fiche | Valeur de retour | État final file_attente | Origine de la valeur | Nom du test |
|:---|:---|:---|:---|:---|:---|
| [] | 20 | None | [] | cas limite, registre vide | testRegistreVide |
| [Fiche20, Fiche30, Fiche40] | 30 | Fiche30 | [Fiche20, Fiche30, Fiche40] | cas nominal, id existant | testIdTrouve |
| [Fiche20, Fiche30, Fiche40] | 20 | Fiche20 | [Fiche20, Fiche30, Fiche40] | cas limite, première fiche | testPremiereFiche |
| [Fiche20, Fiche30, Fiche40] | 99 | None | [Fiche20, Fiche30, Fiche40] | id inexistant | testIdInexistant |
| [Fiche20, Fiche30, Fiche40] | "30" | None | [Fiche20, Fiche30, Fiche40] | type invalide, texte au lieu d'un entier | testIdTexte |
| [Fiche20, Fiche30, Fiche40] | 30 | Fiche30 | [Fiche20, Fiche30, Fiche40] | la liste n'est pas modifiée | testRegistreNonModifie |

---

### Spécification PRE/POST

```
Renvoie la fiche dont l'id est donné.
PRE : aucune.
POST : renvoie la fiche de file_attente dont l'id vaut id_fiche,
       ou None si aucune fiche ne correspond.
       file_attente n'est pas modifiée.
```

---

## Méthode 2 : trouver_visiteur

### Signature

```
def trouver_visiteur(self, nom, prenom):
```

---

### Pointeur vers le code

[Lien](https://github.com/LouisDGD/Projet-Dev-2/blob/5cefbd1e092378444ecd31d1a28a59863fcb8336/project/tests/registre.py#L156)

---

### Tableau valeurs entrée/sortie

| État initial file_attente | nom | prenom | Valeur de retour | Origine de la valeur | Nom du test |
|:---|:---|:---|:---|:---|:---|
| [] | "Derick" | "Maxime" | None | cas limite, registre vide | testRegistreVide |
| [Fiche1(Derick Maxime), Fiche2(Dubruille Xavier)] | "Derick" | "Maxime" | Visiteur(Derick Maxime) | cas nominal | testVisiteurTrouve |
| [Fiche1(Derick Maxime), Fiche2(Dubruille Xavier)] | "derick" | "MAXIME" | Visiteur(Derick Maxime) | majuscules différentes | testMinuscules |
| [Fiche1(Derick Maxime), Fiche2(Dubruille Xavier)] | "Dubruille" | "Xavier" | Visiteur(Dubruille Xavier) | visiteur d'une autre fiche que la première | testDeuxiemeVisiteur |
| [Fiche1(Derick Maxime), Fiche2(Dubruille Xavier)] | "Derick" | "Xavier" | None | même nom, prénom différent | testPrenomDifferent |
| [Fiche1(Derick Maxime), Fiche2(Dubruille Xavier)] | "Thiel" | "Valentin" | None | visiteur inconnu | testVisiteurInconnu |
| [Fiche1(Derick Maxime), Fiche2(Dubruille Xavier)] | " Derick" | "Maxime" | None | cas limite, les espaces ne sont pas retirés | testEspacesNonIgnores |

Dans tous les cas, file_attente n'est pas modifiée.

---

### Spécification PRE/POST

```
Renvoie le visiteur dont le nom et le prénom sont donnés.
PRE : nom et prenom sont des str.
POST : renvoie le visiteur de la première fiche de file_attente dont le visiteur
       a le nom et le prénom donnés, sans tenir compte des majuscules,
       ou None si aucune fiche ne correspond.
       Les espaces autour du nom et du prénom ne sont pas retirés.
       file_attente n'est pas modifiée.
```

Remarque : la docstring actuelle de la méthode indique qu'elle renvoie « la fiche du visiteur », alors qu'elle renvoie le visiteur (`fiche.visiteur`).

---

## Méthode 3 : retire_file_attente

### Signature

```
def retire_file_attente(self, fiche: Fiche) -> None:
```

---

### Pointeur vers le code

[Lien](https://github.com/LouisDGD/Projet-Dev-2/blob/b446bc31d10e727771a568e7927b969098b78403/project/tests/registre.py#L193)

---

### Tableau valeurs entrée/sortie

| État initial file_attente | fiche | Exception attendue | État final file_attente | Origine de la valeur | Nom du test |
|:---|:---|:---|:---|:---|:---|
| [Fiche20, Fiche30, Fiche40] | Fiche30 | Aucune | [Fiche20, Fiche40] | cas nominal | testFicheRetiree |
| [Fiche20, Fiche30, Fiche40] | Fiche20 | Aucune | [Fiche30, Fiche40] | cas limite, première fiche | testRetirePremiere |
| [Fiche20] | Fiche20 | Aucune | [] | cas limite, dernière fiche du registre | testDerniereFicheRetiree |
| [Fiche20, Fiche30, Fiche40] | Fiche99 | ValueError | [Fiche20, Fiche30, Fiche40] | fiche absente du registre | testFicheAbsente |
| [] | Fiche20 | ValueError | [] | cas limite, registre vide | testRegistreVide |
| [Fiche20, Fiche30, Fiche40] | autre objet Fiche avec l'id 30 | Aucune | [Fiche20, Fiche40] | la comparaison se fait sur l'id, pas sur l'objet | testMemeIdAutreObjet |

---

### Spécification PRE/POST

```
Retire une fiche de la file d'attente.
PRE : fiche a un attribut id.
POST : la première fiche de file_attente dont l'id est celui de fiche est retirée.
       Les autres fiches sont inchangées. Ne renvoie rien.
Exceptions :
     ValueError si aucune fiche de file_attente n'a cet id.
     Dans ce cas, file_attente n'est pas modifiée.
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

[Lien](https://github.com/LouisDGD/Projet-Dev-2/blob/4216b272d3840ddd765cbdacbc3c56cadce213c0/project/tests/fiche.py#L9-51)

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

[Lien](https://github.com/LouisDGD/Projet-Dev-2/blob/4216b272d3840ddd765cbdacbc3c56cadce213c0/project/tests/registre.py#L34-62)

---

### Tableau valeurs entrée/sortie

| État initial | Valeur de retour | État final | Origine de la valeur | Nom du test |
|:---|:---|:---|:---|:---|
|[]|[]|[]|cas limite, liste vide|test_liste_vide|
|[Fiche1(Resultat.REPARE), Fiche2(Resultat.NON_REPARABLE)]|[]|[Fiche1(Resultat.REPARE), Fiche2(Resultat.NON_REPARABLE)]|cas limite, liste sans Resultat.A_SUIVRE|test_liste_sans_a_suivre|
|[Fiche1(Resultat.REPARE), Fiche2(Resultat.NON_REPARABLE), Fiche3(Resultat.A_SUIVRE)]|[Fiche3(Resultat.A_SUIVRE)]|[Fiche1(Resultat.REPARE), Fiche2(Resultat.NON_REPARABLE), Fiche3(Resultat.A_SUIVRE)]|cas normal, une seule fiche à suivre|test_une_fiche_a_suivre|
|[Fiche1(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:30:00), Fiche2(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:35:00), Fiche3(Resultat.A_SUIVRE, date_arrivee = 2022-11-14 14:25:00)]|[Fiche3(Resultat.A_SUIVRE, date_arrivee = 2022-11-14 14:25:00), Fiche1(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:30:00), Fiche2(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:35:00)]|[Fiche1(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:30:00), Fiche2(Resultat.A_SUIVRE, date_arrivee = 2026-11-14 14:35:00), Fiche3(Resultat.A_SUIVRE, date_arrivee = 2022-11-14 14:25:00)]|cas normal, plusieurs fiches triées| test_fiche_a_suivre_plusieurs|
|[Fiche1(Resultat.A_SUIVRE)]|[Fiche1(Resultat.A_SUIVRE)]|[Fiche1(Resultat.A_SUIVRE)]|cas limite, un élément unique à suivre|test_fiche_a_suivre_unique|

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

[Lien](https://github.com/LouisDGD/Projet-Dev-2/blob/4216b272d3840ddd765cbdacbc3c56cadce213c0/project/tests/registre.py#L65-117)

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