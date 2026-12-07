# Business Intelligence · Corrigé 2024–2025

## Page 1 du sujet · Définition et consultations

**Exercice 1 : Définir la Business Intelligence.**

**Réponse :** La Business Intelligence (BI), ou informatique décisionnelle, regroupe les méthodes et les outils qui collectent, préparent et analysent les données pour produire des informations utiles à la prise de décision.

### Exercice 2 · Entrepôt des consultations

**Q1 : Quelles sont les tables de faits et les tables de dimensions ?**

**Réponse :** La table de faits est `FaitConsultation`. Son grain est **une ligne par consultation**. Les dimensions sont `DimPersonne`, `DimMedecin` et `DimDate`. La spécialité est un attribut de `DimMedecin` dans le modèle en étoile.

**Q2 : Quelles sont les mesures ?**

**Réponse :** Le **nombre de consultations** correspond au comptage des lignes. Le **montant total** est la somme des prix. Le **prix moyen** est la moyenne des prix des consultations. Le prix est une valeur stockée dans le fait et le nombre de consultations est calculé.

**Q3 : Quelles sont les hiérarchies des dimensions ?**

**Réponse :** Année → Trimestre → Mois → Jour pour la dimension Date. Spécialité → Médecin pour la dimension Médecin, en retenant une spécialité par médecin comme dans le sujet. Le sexe est un attribut de la personne utilisable comme filtre.

**Q4 : Tracer le schéma en étoile de l’entrepôt et préciser la nature des tables et des champs.**

**Réponse :** Chaque dimension se lie au fait en **1 à N** par sa clé primaire (CP) et la clé étrangère (CE) correspondante.

```mermaid
flowchart TD
    P["DimPersonne"] --> F["FaitConsultation"]
    M["DimMedecin"] --> F
    D["DimDate"] --> F
```

| Table | Nature | Clés et autres champs |
| --- | --- | --- |
| `FaitConsultation` | Fait | `IdConsultation` (CP technique ajoutée), `IdPersonne`, `IdMedecin`, `IdDate` (CE), `Prix` (valeur mesurable). |
| `DimPersonne` | Dimension | `IdPersonne` (CP), nom, téléphone, adresse, sexe (attributs). |
| `DimMedecin` | Dimension | `IdMedecin` (CP), téléphone, adresse, spécialité (attributs). |
| `DimDate` | Dimension | `IdDate` (CP), date, jour, mois, trimestre, année (attributs). |

**Q5 : Transformer le schéma précédent en schéma en flocon de neige.**

**Réponse :** On crée `DimSpecialite(IdSpecialite, Libelle)`. Dans `DimMedecin`, le libellé de spécialité est remplacé par `IdSpecialite` (CE). Le chemin devient **Spécialité → Médecin → Consultation**. Personne et Date gardent leur relation directe avec le fait.

```mermaid
flowchart LR
    S["DimSpecialite"] --> M["DimMedecin"] --> F["FaitConsultation"]
    P["DimPersonne"] --> F
    D["DimDate"] --> F
```

## Page 2 du sujet · Tableau de bord des agences

### Exercice 2 · Assurance

**Q1a : Citer des indicateurs pour le suivi des agences et justifier votre réponse.**

**Réponse :** Le montant total mesure la valeur des contrats et le nombre de contrats mesure le volume d’activité. Leur comparaison permet de repérer, par exemple, une agence qui réalise un montant élevé avec peu de contrats.

**Q1b : Citer quatre indicateurs sur lesquels vous allez vous baser et justifier votre réponse.**

**Réponse :**

| Indicateur | Calcul | Utilité |
| --- | --- | --- |
| Montant total | Somme de `Ventes[Montant]`. | Comparer la valeur des contrats par agence ou par région. |
| Nombre total de contrats | Somme de `Ventes[Nombre]`. | Mesurer le volume d’activité. Une ligne peut contenir plusieurs contrats. |
| Montant moyen par contrat | Montant total ÷ nombre total de contrats. | Comparer la valeur moyenne des contrats entre agences ou types de contrat. |
| Nombre d’agences représentées | Nombre de codes distincts dans `Ventes[Agence]`. | Connaître la couverture des agences sur la période filtrée. |

**Q1c : Proposer quatre visuels permettant d’afficher ces indicateurs dans Power BI et expliquer votre choix.**

**Réponse :**

| Visuel | Configuration | Justification |
| --- | --- | --- |
| Barres horizontales | Axe Y = agence, axe X = montant total. | Comparer et classer les agences par montant. |
| Courbe | Axe X = année-mois, axe Y = nombre de contrats. | Suivre l’évolution mensuelle du volume de contrats. |
| Colonnes groupées | Axe X = type de contrat, axe Y = montant moyen par contrat. | Comparer le montant moyen entre types. |
| Carte | Valeur = nombre d’agences représentées. | Lire immédiatement le nombre d’agences dans le périmètre sélectionné. |

### Relations pour utiliser les axes du sujet

| Côté 1 | Côté N |
| --- | --- |
| `Agence[CdAgence]` | `Ventes[Agence]` |
| `Contrat[Contrat]` | `Ventes[type contrat]` |
| `Calendrier[Date]` | `Ventes[DateMois]` |

L’agence sert à filtrer par commune et par région. Le contrat sert à filtrer par type et par segment. Pour la relation de dates, `DateMois` représente le premier jour du mois de la ligne de vente. La dernière année est écrite « 203 » dans le sujet. Il faut vérifier cette valeur auprès de la source avant d’importer la ligne.

## Page 2 du sujet · Mesures DAX

**Q2a : Écrire une mesure pour calculer la somme des montants du mois de janvier 2024.**

**Réponse :** On applique deux filtres à la mesure de somme des montants. L’année vaut 2024 et le mois vaut 1, car la colonne `Mois` est numérique dans cet exemple.

```dax
Montant total = SUM(Ventes[Montant])

Montant janvier 2024 =
CALCULATE(
    [Montant total],
    Calendrier[Année] = 2024,
    Calendrier[Mois] = 1
)
```

**Vérification :** Une ligne du tableau correspond à janvier 2024. Elle porte sur l’agence **AGCE001**, pour **2 contrats Flottes** et un montant de **1 200**. La mesure renvoie donc **1 200** pour l’ensemble des agences.

**Q2b : Décrire la formule `NbAgences = DISTINCTCOUNT(Ventes[Agence])`.**

```dax
NbAgences = DISTINCTCOUNT(Ventes[Agence])
```

**Réponse :** La mesure compte les codes agence distincts présents dans les lignes de ventes du contexte courant. Si une agence figure sur plusieurs lignes, elle compte une seule fois. Une ligne dont le nombre de contrats vaut zéro peut faire compter son agence, puisque la mesure porte sur le code agence.

| Périmètre | Agences distinctes | Résultat |
| --- | --- | ---: |
| Toutes les lignes du tableau | AGCE001, AGCE002, AGCE003, AGCE004, AGCE005 | 5 |
| Janvier 2024 | AGCE001 | 1 |
| Mars 2024 | AGCE004, AGCE005 | 2 |

### Mesures complémentaires pour les visuels

```dax
Nombre de contrats = SUM(Ventes[Nombre])

Montant moyen par contrat =
DIVIDE([Montant total], [Nombre de contrats])
```

En janvier 2024, le montant moyen par contrat est de **1 200 ÷ 2 = 600**.

[Microsoft Learn — CALCULATE](https://learn.microsoft.com/fr-fr/dax/calculate-function-dax) · [Microsoft Learn — DISTINCTCOUNT](https://learn.microsoft.com/fr-fr/dax/distinctcount-function-dax)
