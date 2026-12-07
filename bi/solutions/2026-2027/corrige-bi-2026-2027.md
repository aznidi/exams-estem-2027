# Business Intelligence · Corrigé 2026–2027

## Exercices 1 et 2 · Définitions et modèle hôtelier

### Exercice 1 · Définitions

**Q1 : Définir une mesure.**

**Réponse :** Une mesure est une valeur quantitative utilisée pour analyser un fait. Elle peut être stockée, comme le prix total d’une réservation, ou calculée, comme le nombre de réservations ou la durée moyenne des séjours.

**Q2 : Définir la Business Intelligence.**

**Réponse :** La Business Intelligence (BI), ou informatique décisionnelle, regroupe les méthodes et les outils qui collectent, préparent, analysent et présentent les données pour aider à la prise de décision.

### Exercice 2 · Entrepôt des réservations

**Q1 : Quelles sont les tables de faits ?**

**Réponse :** On retient une table de faits, `FaitReservation`. Son grain est **une ligne par réservation**, identifiée par `IdReservation`. Dans le sujet, chaque réservation concerne une chambre.

**Q2 : Quelles sont les mesures ?**

**Réponse :**

| Mesure | Calcul |
| --- | --- |
| Nombre de réservations | Nombre de lignes dans `FaitReservation`. |
| Chiffre d’affaires des réservations | Somme de `PrixTotal`. |
| Nombre de nuitées | Somme de `NbNuits`, calculé pour chaque réservation par date de départ moins date d’arrivée. |
| Durée moyenne d’un séjour | Nombre total de nuitées ÷ nombre de réservations. |

Un séjour du 10 au 13 juin représente **3 nuitées**. `PrixTotal` représente le montant de la réservation. `PrixNuitee` peut rester un attribut descriptif de la chambre.

**Q3 : Combien de tables de dimensions ont été retenues ? Quelles sont-elles ?**

**Réponse :** On retient **cinq dimensions**. `DimClient` décrit le client et son pays d’origine. `DimHotel` décrit l’hôtel et sa destination. `DimChambre` décrit le type, la capacité et le tarif de la chambre. `DimDate` sert pour l’arrivée et le départ. `DimPaiement` décrit le moyen de paiement.

## Exercice 2 · Schémas en étoile et en flocon

**Q4 : Tracer le schéma en étoile dimensionnel de l’entrepôt.**

**Réponse :** Les cinq dimensions se rattachent directement à `FaitReservation` par des relations **1 à N**. La dimension Date est utilisée deux fois, via `IdDateArrivee` et `IdDateDepart`. Lors du chargement, on récupère `IdHotel` à partir de la chambre réservée.

```mermaid
flowchart TD
    C["DimClient"] --> F["FaitReservation"]
    H["DimHotel"] --> F
    R["DimChambre"] --> F
    D["DimDate"] --> F
    P["DimPaiement"] --> F
```

| Table | Clés et principaux champs |
| --- | --- |
| `FaitReservation` | `IdReservation` (CP). `IdClient`, `IdHotel`, `IdChambre`, `IdDateArrivee`, `IdDateDepart`, `IdPaiement` (CE). `PrixTotal`, `NbNuits` (valeurs mesurables). |
| `DimClient` | `IdClient` (CP), nom, prénom, e-mail, téléphone, pays d’origine. |
| `DimHotel` | `IdHotel` (CP), nom, adresse, ville, pays, catégorie, nombre d’étoiles. |
| `DimChambre` | `IdChambre` (CP), type de chambre, capacité, prix de la nuitée. |
| `DimDate` | `IdDate` (CP), date, mois, trimestre, année. |
| `DimPaiement` | `IdPaiement` (CP), libellé du moyen de paiement. |

CP = clé primaire. CE = clé étrangère.

**Q5 : Transformer le schéma précédent en schéma en flocon de neige.**

**Réponse :** On normalise la destination. `DimHotel` référence `DimVille(IdVille, NomVille, IdPays)`, puis `DimVille` référence `DimPays(IdPays, NomPays)`. Les autres dimensions restent reliées directement au fait. Le pays d’origine du client et le pays de destination décrivent deux axes d’analyse différents.

```mermaid
flowchart LR
    P["DimPays"] --> V["DimVille"] --> H["DimHotel"] --> F["FaitReservation"]
```

## Exercice 3 · Tableau de bord de la marketplace

**Q1 : Citer quatre indicateurs clés de performance (KPI) et justifier le choix de chacun.**

**Réponse :**

| Indicateur | Calcul | Intérêt |
| --- | --- | --- |
| Chiffre d’affaires (CA) | Somme des montants des ventes. | Suivre la valeur des ventes et l’atteinte de l’objectif commercial. |
| Nombre de commandes | Comptage des identifiants de commande distincts. | Mesurer le volume de commandes même si chacune contient plusieurs produits. |
| Quantité vendue | Somme des quantités commandées. | Comparer les volumes vendus par catégorie électronique. |
| Panier moyen | CA ÷ nombre de commandes. | Suivre la dépense moyenne par commande. |

**Q2 : Donner les étapes d’un projet de Business Intelligence et décrire chaque étape.**

**Réponse :**

| Étape | Application à la marketplace |
| --- | --- |
| Cadrer le besoin | Identifier les objectifs commerciaux, préciser le calcul des KPI et choisir les axes d’analyse. |
| Collecter et préparer | Extraire les commandes et produits, traiter les doublons et harmoniser les dates et formats. |
| Modéliser | Retenir une ligne par ligne de commande et relier les ventes aux dimensions Date, Produit et Client. |
| Calculer et vérifier | Créer les mesures DAX et comparer leurs résultats aux données sources. |
| Concevoir le rapport | Choisir les visuels et ajouter les filtres de date et de catégorie. |
| Publier et maintenir | Partager le rapport, gérer les accès et planifier l’actualisation. |

**Q3 : Proposer quatre visuels dans Power BI pour afficher ces indicateurs.**

**Réponse :**

| Visuel | Configuration et justification |
| --- | --- |
| Courbe | CA par année-mois pour suivre la tendance des ventes. |
| Carte | Nombre de commandes pour lire rapidement le total de la période. |
| Barres horizontales | Quantité vendue par catégorie de produit pour comparer les volumes. |
| Colonnes groupées | Panier moyen par trimestre pour comparer la dépense moyenne entre périodes. |

## Exercice 3 · Mesures DAX

**Q4a : Écrire une mesure qui calcule le CA de l’année 2024.**

**Réponse :** On évalue la mesure existante `[CA]` en appliquant le filtre `annee = 2024`. Pour afficher le CA de toute l’année, on utilise un visuel sans autre filtre de date.

```dax
CA 2024 = CALCULATE([CA]; Calendrier[annee] = 2024)
```

**Q4b : Écrire une mesure qui calcule le cumul mensuel (MTD).**

**Réponse :** Le cumul mensuel additionne le CA depuis le premier jour du mois jusqu’à la dernière date visible dans le contexte courant. Le 12 mars, il couvre du 1er au 12 mars inclus.

```dax
CA MTD = TOTALMTD([CA]; Calendrier[Date])
```

**Q5a : Décrire la formule `CA_30`.**

```dax
CA_30 =
CALCULATE(
    [CA];
    DATESBETWEEN(
        Calendrier[Date];
        MAX(Calendrier[Date]) - 30;
        MAX(Calendrier[Date])
    )
)
```

**Réponse :** La formule cumule le CA entre la dernière date visible moins 30 jours et cette dernière date. Les deux bornes sont incluses. Pour une dernière date au 30 juin, elle couvre du 31 mai au 30 juin, soit **31 dates** si le calendrier est continu. Pour couvrir exactement **30 dates**, on remplace `- 30` par `- 29`.

**Q5b : Décrire la formule `CA_P`.**

```dax
CA_P = CALCULATE([CA]; PREVIOUSDAY(Calendrier[Date]))
```

**Réponse :** La formule renvoie le CA de la veille de la **première date visible**. Sur la ligne du 15 mars, elle renvoie le CA du 14 mars. Pour un contexte du 11 au 15 mars, elle renvoie le CA du 10 mars.

Les exemples utilisent une table Calendrier continue, reliée aux ventes, et les points-virgules de l’énoncé comme séparateurs DAX.

[Microsoft Learn — TOTALMTD](https://learn.microsoft.com/fr-fr/dax/totalmtd-function-dax) · [DATESBETWEEN](https://learn.microsoft.com/fr-fr/dax/datesbetween-function-dax) · [PREVIOUSDAY](https://learn.microsoft.com/fr-fr/dax/previousday-function-dax)
