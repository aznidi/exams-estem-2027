# Data Warehouse et Data Mining · Corrigé 2025–2026

## Exercice 1 · Définitions

**Q1 : Définir une table de faits.**

**Réponse :** Une table de faits enregistre les événements ou observations d’un processus métier à une granularité définie. Elle contient les clés étrangères des dimensions et les valeurs à mesurer. Dans un entrepôt RH, elle permet de calculer l’effectif, le salaire moyen ou les absences selon la période et l’organisation.

**Q2 : Définir une table de dimensions.**

**Réponse :** Une table de dimensions décrit un axe d’analyse. Sa clé identifie chaque ligne et ses attributs servent à filtrer, regrouper et détailler les faits. Par exemple, la dimension Organisation décrit le pays, la compagnie et le service.

**Q3 : Définir un Data Warehouse.**

**Réponse :** Un Data Warehouse est un entrepôt conçu pour l’analyse et la prise de décision. Ses données sont orientées sujet, intégrées à partir de plusieurs sources, historisées et non volatiles.

## Exercice 2 · Faits et mesures RH

**Q1 : Quelles sont les tables de faits ?**

**Réponse :** Deux tables sont proposées, car les observations RH sont mensuelles et les primes sont annuelles.

| Table de faits | Grain | Données stockées |
| --- | --- | --- |
| `FaitRH` | Une ligne par employé ayant travaillé ou été sous contrat pendant le mois. | `ActifFinMois` (1 ou 0), salaire mensuel, jours d’absence du mois. |
| `FaitPrime` | Une ligne par employé éligible et par année. | Montant annuel de la prime, égal à zéro si aucune prime n’est versée. |

**Q2 : Quelles sont les mesures ?**

**Réponse :**

| Mesure | Calcul |
| --- | --- |
| Nombre d’employés | Nombre de salariés actifs à la clôture du mois choisi, soit la somme de `ActifFinMois` pour ce mois. |
| Pourcentage d’employés | Effectif de la population étudiée ÷ effectif total du groupe à la même date × 100. |
| Salaire moyen | Moyenne des salaires mensuels des salariés actifs à la clôture. Pour comparer des pays, exprimer les salaires dans une devise commune. |
| Nombre de jours d’absence | Somme des jours d’absence sur les mois retenus. |
| Prime de performance moyenne | Moyenne des montants annuels pour les salariés éligibles sur la période analysée. |

## Exercice 2 · Dimensions et schéma en étoile

**Q3 : Combien de tables de dimensions ont été retenues ? Quelles sont-elles ?**

**Réponse :** Le modèle retient **cinq dimensions**, communes aux deux faits.

| Dimension | Clé primaire | Attributs principaux |
| --- | --- | --- |
| `DimEmploye` | `IdEmploye` | Numéro d’employé, nom, date de naissance, sexe, situation familiale et date d’engagement. |
| `DimOrganisation` | `IdOrganisation` | Service, compagnie et pays. |
| `DimContrat` | `IdContrat` | Type de contrat. |
| `DimGrade` | `IdGrade` | Grade de 1 à 25 et statut de cadre. Un grade supérieur à 20 correspond au statut cadre. |
| `DimDate` | `IdDate` | Date, mois, trimestre et année. |

L’âge et l’ancienneté se calculent à la date de l’observation à partir de la naissance et de la date d’engagement. Les faits conservent la clé du grade, du contrat et de l’organisation applicables à la date de référence. Si la situation familiale doit être historisée, chaque fait référence la version de l’employé valable à cette date.

**Q4 : Quelles sont les hiérarchies des dimensions ?**

**Réponse :** Année → Trimestre → Mois → Jour pour la date. Pays → Compagnie → Service pour l’organisation. Statut cadre ou non-cadre → Grade pour le grade. Le sexe et la situation familiale sont des attributs de filtrage de l’employé.

**Q5 : Tracer le schéma en étoile dimensionnel de l’entrepôt.**

**Réponse :** Chaque fait forme une étoile et référence directement les cinq dimensions. Les relations sont de type **1 à N**, de chaque dimension vers le fait.

```mermaid
flowchart TD
    E["Employé"] --> R["FaitRH"]
    O["Organisation"] --> R
    C["Contrat"] --> R
    G["Grade"] --> R
    D["Date"] --> R
```

```mermaid
flowchart TD
    E["Employé"] --> P["FaitPrime"]
    O["Organisation"] --> P
    C["Contrat"] --> P
    G["Grade"] --> P
    D["Date"] --> P
```

Les deux faits portent les clés étrangères `IdEmploye`, `IdOrganisation`, `IdContrat`, `IdGrade` et `IdDate`. `IdDate` représente une date de clôture mensuelle dans `FaitRH` et une date de référence annuelle dans `FaitPrime`.

**Effectif de la compagnie X au T1 2025.** On retient l’effectif à la clôture du trimestre. On filtre la compagnie X et le mois de mars 2025, puis on compte les salariés actifs au 31 mars. Additionner les effectifs de janvier, février et mars recompterait les salariés présents plusieurs mois.

## Exercices 2 et 3 · Flocon, stockage et qualité

### Exercice 2 · Schéma en flocon de neige

**Q6 : Transformer le schéma précédent en schéma en flocon de neige.**

**Réponse :** On décompose la dimension Organisation en trois tables. `DimService` contient `IdService` comme clé primaire et `IdCompagnie` comme clé étrangère. `DimCompagnie` contient `IdCompagnie` comme clé primaire et `IdPays` comme clé étrangère. `DimPays` contient `IdPays` comme clé primaire et le nom du pays. Chaque fait référence désormais le service par `IdService`. Employé, Contrat, Grade et Date restent reliés directement aux deux faits.

```mermaid
flowchart LR
    P["Pays"] --> C["Compagnie"] --> S["Service"]
    S --> R["FaitRH"]
    S --> F["FaitPrime"]
```

### Application aux analyses demandées

| Besoin du décideur | Méthode |
| --- | --- |
| Pays et compagnies avec le plus d’employés ou les salaires les plus élevés | Comparer l’effectif de clôture et le salaire moyen par pays et compagnie, à la même date. |
| Profil des employés les plus dynamiques | Utiliser la prime annuelle comme indicateur de performance, puis observer le sexe, la tranche d’âge et le grade des salariés les mieux classés. |
| Lien entre ancienneté et performance | Comparer la prime de performance moyenne par tranche d’ancienneté sur une même année. |
| Mois où les employés sont les plus absents | Totaliser les jours d’absence par année et par mois, puis classer les mois par total décroissant. |

### Exercice 3 · Tablespaces et anomalies

**Q1 : Dans PostgreSQL, à quoi sert un tablespace ? Quel est l’intérêt de stocker des tables dans différents tablespaces ?**

**Réponse :** Un tablespace désigne un emplacement du système de fichiers où PostgreSQL peut stocker des objets, comme des tables et des index. Plusieurs tablespaces permettent de répartir l’espace disque et, par exemple, de placer les tables fréquemment consultées sur un support rapide et les archives sur un support moins coûteux.

**Q2 : Donner trois anomalies possibles dans une table de faits et expliquer pourquoi elles peuvent fausser les analyses BI.**

**Réponse :**

| Anomalie | Effet sur l’analyse |
| --- | --- |
| Doublon au grain employé-mois | Les jours d’absence et l’effectif peuvent être comptés plusieurs fois. |
| Clé étrangère orpheline | Les faits concernés manquent dans les résultats de la dimension correspondante ou se retrouvent dans une catégorie inconnue. |
| Montants en devises mélangées sans conversion | Les sommes et moyennes de salaires ne permettent plus une comparaison fiable entre pays. |

[Documentation PostgreSQL — Tablespaces](https://www.postgresql.org/docs/current/manage-ag-tablespaces.html)
