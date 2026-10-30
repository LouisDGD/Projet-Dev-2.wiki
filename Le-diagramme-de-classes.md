# Diagramme de classes

<img width="1433" height="1242" alt="V1 drawio" src="https://github.com/user-attachments/assets/2e049f3a-ba6f-443c-862a-f454bcf0c05d" />

## Légende des éléments UML

- **Classes** : représentent les principales entités du système et regroupent leurs attributs et méthodes.
- **Attributs précédés de `-`** : attributs privés, accessibles uniquement à l'intérieur de la classe.
- **Méthodes précédées de `+`** : opérations publiques accessibles depuis d'autres classes.
- **Énumérations** : ensembles prédéfinis de valeurs, notamment `Etat` et `Resultat`.
- **Multiplicités** : indiquent le nombre d'instances pouvant participer à une relation (`1`, `0..1`, `0..*`, `1..*`).
- **Associations** : représentent les liens entre les objets du système.
- **Dépendances** : représentent l'utilisation d'une classe par une autre, sans nécessairement conserver une référence permanente.
- **Types Python** : `str`, `int`, `float`, `bool`, `datetime`, `list`, `tuple` et `X | None`.
- **Valeurs optionnelles (`X | None`)** : indiquent qu'un attribut peut ne pas encore avoir de valeur.

---

# Explications et justification des choix de modélisation

## Vue d'ensemble.


Le diagramme d'organise autour d'une chaine de possession, le **Registre des Fiches** contient les **fiches**, qui elles mêmes contiennent les **visiteurs**. En parallèle, les **réparateurs** s'occupent des fiches et réparent les objets d'un certain **type** qui font partie des fiches. Le registre des fiches est aussi utilisé pour le **Rapport de la commune** qui est constitué de toutes ses **lignes spécifiques**, le registre sert aussi a faire une copie pour la **sauvegarde**, qui copie aussi le rapport pour la commune, les Types d'objets et les réparateurs.



## Les compositions.

Une composition est retenue lorsque la partie n'a pas d'existence propre en dehors du tout : elle lui appartient de façon exclusive et disparaît avec lui.



|Relation|Multiplicité|Justification|
|-|-|-|
|**RegistreFiche** contient **Fiche**|1 / 0 … \*|Une fiche n'existe que dans le registre, qui le crée lors de son ajout (F-01) et le supprime lors de son retrait. le registre peut etre vide au départ, d'où le 0 … \*|
|**Fiche** contient **Visiteur**|1 … \* / 1|Un visiteur existe d'office, et est obligatoirement lié a une fiche au minimum, mais il peut etre lié a n fiche d'où le 1 … \*|
|**Reparateur** s'occupe de **Fiche**|0 … 1 / 0 … \*|Un réparateur peut ou peut ne pas être renseigné, et il s'occupe soit d'aucun objet, soit d'un objet soit de plusieurs objets, d'où le 0 … \*|
|**TypeObjet** fait partie de **Fiche**|1 / 0 … \*|Un objet a obligatoirement un type (exemple un ordinateur est de type électronique), mais un type n'est pas obligatoirement assigné a une fiche.|

## Les dépendances.

Une dépendance (flèche en pointillés) indique qu'une classe utilise une autre de façon temporaire (paramètre, valeur de retour, objet créé puis transmis), sans la conserver comme attribut. Elle ne porte donc ni multiplicité ni rôle.

|Dépendance|Justification|
|-|-|
|**Sauvegarde** copie **réparateur**|Une sauvegarde existe obligatoirement en un exemplaire mais peut exister en plusieurs, et il copie les données de Réparateur qui peut ne pas exister|
|**Sauvegarde** copie **Visiteur**|Une sauvegarde existe obligatoirement en un exemplaire mais peut exister en plusieurs, et il copie les données de Visiteur qui peut ne pas exister|
|**Sauvegarde** copie **RapportCommune**|Une sauvegarde existe obligatoirement en un exemplaire mais peut exister en plusieurs, et il copie les données du RapportCommune qui peut ne pas exister|
|**Sauvegarde** copie **RegistreFiches**|Une sauvegarde existe obligatoirement en un exemplaire mais peut exister en plusieurs, et il copie les données du RegistreFiches qui peut ne pas exister|
|**RapportCommune** contient **LigneRapport**|Un rapportCommune se doit d'exister mais peut etre vide et donc contenir aucune ligne de rapport d'où le 0 … \*, mais il peut aussi etre rempli et d'où le \*|

## Les énumérations

Deux énumérations sont représentées dans le diagramme : `Etat` et `Resultat`.

### Énumération Etat

L'énumération `Etat` définit les différentes étapes du suivi d'une fiche.

| Valeur | Signification |
|---|---|
| `EN_ATTENTE` | L'objet est enregistré, mais sa réparation n'a pas encore commencé. |
| `EN_COURS` | Un réparateur a commencé la prise en charge de l'objet. |
| `TERMINE` | L'intervention est terminée. |

L'utilisation d'une énumération garantit que l'état d'une fiche appartient à un ensemble de valeurs prédéfini.

Elle évite également les incohérences liées à l'utilisation de chaînes de caractères libres.

### Énumération Resultat

L'énumération `Resultat` permet de représenter la conclusion de l'intervention.

| Valeur | Signification |
|---|---|
| `REPARE` | L'objet a pu être réparé. |
| `NON_REPARABLE` | L'objet n'a pas pu être réparé. |
| `A_SUIVRE` | L'intervention nécessite un suivi ultérieur. |

La distinction entre `Etat` et `Resultat` est importante : l'état représente l'avancement de l'intervention, tandis que le résultat représente sa conclusion.

Une fiche peut ainsi être terminée avec différents résultats.

## Les attributs

### Encapsulation

Les attributs du diagramme sont privés, comme l'indique le symbole `-`.

On évite la modification des attributs hors de la classe et on leur donne un semblant de protection.

Par exemple, la classe `Fiche` dispose de plusieurs méthodes(setter) qui permettent de modifier certaines informations :

- `prendre_en_charge(reparateur: Reparateur)` : attribue un réparateur à une fiche.
- `modifier_diagnostic(diagnostic: str)` : permet de modifier le diagnostic établi.
- `modifier_resultat(resultat: Resultat)` : permet de renseigner ou modifier le résultat de l'intervention.

### Attributs optionnels

Certains attributs utilisent la notation `X | None`, qui indique qu'il peut être créer sans cette information.

Par exemple, `Fiche` :

| Attribut | Justification |
|---|---|
| `marque: str \| None` | La marque d'un objet peut être inconnue. |
| `reparateur: Reparateur \| None` | Aucun réparateur n'est spécialement attribué lors de l'enregistrement. |
| `diagnostic: str \| None` | Le diagnostic nécessite de passer par un réparateur. |
| `resultat: Resultat \| None` | Le résultat dépend du passage par le réparateur. |
| `piece_attendue: str \| None` | Une pièce n'est pas spécialement nécessaire. |

## Points encore ouverts

- **Calcul des statistiques.** Mme Moreau ne nous a pas donné la liste pour le calcul.
- **À déterminer...**
