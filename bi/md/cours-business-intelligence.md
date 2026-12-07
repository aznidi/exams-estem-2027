# Business Intelligence

## Examen 2024–2025 · Consultations

### Exercice 1 · Définition

**Q1 : Définir la Business Intelligence.**

**Réponse :** La Business Intelligence (BI), ou informatique décisionnelle, regroupe les méthodes et les outils qui collectent, préparent et analysent les données pour aider les décideurs à piloter l’activité.

### Exercice 2 · Modélisation

**Q1 : Quelles sont les tables de faits et les tables de dimensions ?**

**Réponse :** `FaitConsultation` est la table de faits. Une ligne représente une consultation. Les trois dimensions sont `DimPersonne`, `DimMedecin` et `DimDate`.

**Q2 : Quelles sont les mesures ?**

**Réponse :** Le nombre de consultations se calcule en comptant les lignes. Le montant total est la somme des prix et le prix moyen correspond à la moyenne des prix.

**Q3 : Quelles sont les hiérarchies des dimensions ?**

**Réponse :** Dans la dimension Date, on descend de l’année au trimestre, puis au mois et au jour. Dans la dimension Médecin, on descend de la spécialité au médecin. Le sexe est un attribut de Personne. L’adresse donnée dans le sujet permet une hiérarchie géographique si elle est décomposée en niveaux fiables.

**Q4 : Tracer le schéma en étoile dimensionnel de l’entrepôt et préciser la nature des tables et des champs.**

**Réponse :** Les trois dimensions sont liées directement au fait en 1 à N. CP signifie clé primaire et CE signifie clé étrangère.

```mermaid
flowchart TD
    A["DimPersonne"] --> F["FaitConsultation"]
    B["DimMedecin"] --> F
    C["DimDate"] --> F
```

| Table | Clés et champs |
| --- | --- |
| FaitConsultation | `IdConsultation` (CP ajoutée), `IdPersonne`, `IdMedecin`, `IdDate` (CE), `Prix` (mesure). |
| DimPersonne | `IdPersonne` (CP), nom, téléphone, adresse, sexe. |
| DimMedecin | `IdMedecin` (CP), téléphone, adresse, spécialité. |
| DimDate | `IdDate` (CP), date, mois, trimestre, année. |

**Q5 : Transformer le schéma précédent en schéma en flocon de neige.**

**Réponse :** On crée `DimSpecialite(IdSpecialite CP, Libelle)` et on remplace le libellé de spécialité dans `DimMedecin` par `IdSpecialite` (CE). Le chemin de filtre devient Spécialité → Médecin → Consultation. Les dimensions Personne et Date restent reliées au fait.

## Examen 2024–2025 · Tableau de bord des agences

### Exercice 2 · Assurance, page 2 du sujet

**Q1a–b : Citer quatre indicateurs pour le suivi des agences et justifier leur choix.**

**Réponse :**

| Indicateur | Calcul et utilité |
| --- | --- |
| Montant total | Somme de `Montant`, pour comparer la valeur des contrats par agence. |
| Nombre de contrats | Somme de `Nombre`, pour mesurer le volume de contrats. Chaque ligne peut en regrouper plusieurs. |
| Montant moyen par contrat | Montant total divisé par le nombre de contrats, pour comparer la valeur moyenne selon l’agence ou le type. |
| Nombre d’agences représentées | Nombre de codes agence distincts dans les lignes visibles, pour connaître la couverture de la période. |

**Q1c : Proposer quatre visuels pour afficher ces indicateurs dans Power BI et expliquer leur choix.**

**Réponse :** Un graphique en colonnes compare les montants totaux par agence. Une courbe affiche l’évolution du nombre de contrats par année et mois. Des barres horizontales comparent le montant moyen par type de contrat. Une carte affiche le nombre d’agences représentées.

**Q2a : Écrire une mesure qui calcule la somme des montants de janvier 2024.**

**Réponse :** On utilise la mesure de base `[Montant total]` avec les filtres de janvier 2024. `Mois` est un entier de 1 à 12.

```dax
Montant total = SUM(Ventes[Montant])

Montant janvier 2024 =
CALCULATE(
    [Montant total],
    Calendrier[Année] = 2024,
    Calendrier[Mois] = 1
)
```

Le résultat attendu d’après le tableau est **1 200**. Dans Power Query, on peut construire `DateMois` avec `#date([Annee], [Mois], 1)` et relier cette colonne à `Calendrier[Date]`. Les filtres sur l’agence et le contrat passent par les relations `Agence[CdAgence]` vers `Ventes[Agence]` et `Contrat[Contrat]` vers `Ventes[type contrat]`.

**Q2b : Décrire la formule `NbAgences = DISTINCTCOUNT(Ventes[Agence])`.**

**Réponse :** Elle compte les codes d’agence distincts présents dans les lignes filtrées. Une agence répétée plusieurs fois compte pour une seule. Le tableau contient cinq codes distincts au total et un seul pour janvier 2024. Une ligne dont le nombre de contrats est zéro peut tout de même faire compter son agence.

## DS 2025–2026 · Data Warehouse et Data Mining

### Exercice 1 · Définitions

**Q1 : Définir la table de faits, la table de dimensions et le Data Warehouse.**

**Réponse :** Une table de faits enregistre des événements ou des observations à une granularité définie. Elle contient les clés étrangères des dimensions et les valeurs à analyser. Une table de dimensions décrit un axe d’analyse et fournit les attributs de filtrage et de regroupement. Un Data Warehouse est un entrepôt de données orientées sujet, intégrées, historisées et non volatiles, conçu pour la prise de décision.

### Exercice 2 · Modélisation des ressources humaines

**Q1 : Quelles sont les tables de faits ?**

**Réponse :** `FaitRH` contient une ligne par employé actif à chaque fin de mois, avec son salaire mensuel et ses jours d’absence du mois. `FaitPrime` contient une ligne annuelle par employé éligible, avec la prime de l’année. On renseigne zéro si l’employé est éligible et n’a rien reçu. Les deux grains permettent d’analyser les absences par mois et la prime par année.

**Q2 : Quelles sont les mesures ?**

**Réponse :** L’effectif à la clôture compte les employés distincts du mois de référence. La part d’employés est l’effectif du groupe divisé par l’effectif total de la même période. Le salaire moyen à la clôture est la moyenne des salaires du mois de référence, exprimés dans une devise commune. On somme les jours d’absence et on moyenne les primes au grain annuel défini.

**Q3 : Combien de tables de dimensions sont retenues et quelles sont-elles ?**

**Réponse :** Cinq dimensions sont retenues et partagées par les deux faits.

| Dimension | Clé primaire et principaux attributs |
| --- | --- |
| Employé | `IdEmploye`, numéro d’employé, nom, sexe, naissance, date d’engagement, situation familiale. |
| Organisation | `IdOrganisation`, service, compagnie, pays. |
| Contrat | `IdContrat`, type de contrat. |
| Grade | `IdGrade`, grade de 1 à 25 et statut Cadre si le grade est supérieur à 20. |
| Date | `IdDate`, date, mois, trimestre et année. |

On rattache chaque observation à l’organisation, au contrat et au grade de sa période. L’âge et l’ancienneté se calculent à la date d’observation à partir de la naissance et de l’engagement. Si la situation familiale doit être analysée dans le temps, on conserve ses versions dans la dimension Employé avec une clé technique et on utilise la version valable à la date d’observation.

**Q4 : Quelles sont les hiérarchies des dimensions ?**

**Réponse :** Année → Trimestre → Mois → Jour, Pays → Compagnie → Service et Statut Cadre → Grade. Le sexe et le type de contrat sont utilisables comme filtres.

## DS 2025–2026 · Schémas RH et qualité des données

### Exercice 2 · Suite

**Q5 : Tracer le schéma en étoile dimensionnel de l’entrepôt.**

**Réponse :** Chaque fait est au centre de sa propre étoile. Les deux étoiles partagent les cinq dimensions du tableau précédent. Chaque dimension est liée en 1 à N à chaque fait.

```mermaid
flowchart TD
    A["Employé"] --> F["FaitRH"]
    B["Organisation"] --> F
    C["Contrat"] --> F
    D["Grade"] --> F
    E["Date"] --> F
```

| Fait | Clés étrangères | Mesures stockées |
| --- | --- | --- |
| FaitRH | Employé, Organisation, Contrat, Grade, Date de clôture mensuelle. | Salaire mensuel et jours d’absence. |
| FaitPrime | Employé, Organisation, Contrat, Grade, Date de clôture annuelle. | Montant de la prime. |

**Q6 : Transformer le schéma précédent en schéma en flocon de neige.**

**Réponse :** On décompose Organisation en `DimService(IdService, IdCompagnie)`, `DimCompagnie(IdCompagnie, IdPays)` et `DimPays(IdPays, NomPays)`. Le pays filtre la compagnie, qui filtre le service, qui filtre les faits. Chaque fait porte `IdService` au lieu de `IdOrganisation`.

**Application :** Pour l’effectif de la compagnie X au T1 2025, on filtre X et on compte les employés distincts à la clôture de mars 2025. Un classement par pays ou compagnie compare les effectifs et salaires moyens à date égale. Le montant de la prime annuelle peut servir d’indicateur pour comparer les profils et les tranches d’ancienneté. Un total des jours d’absence par mois montre les mois les plus touchés.

### Exercice 3 · Stockage et fiabilité

**Q1 : Dans PostgreSQL, à quoi sert un tablespace ? Quel est l’intérêt de stocker des tables dans différents tablespaces ?**

**Réponse :** Un tablespace désigne un emplacement du système de fichiers où PostgreSQL peut stocker les fichiers d’objets tels que les tables et index. Plusieurs tablespaces permettent de répartir l’espace disque et de placer les objets très utilisés sur un stockage rapide et les archives sur un support moins coûteux.

**Q2 : Donner trois anomalies possibles dans une table de faits et expliquer pourquoi elles faussent les analyses BI.**

**Réponse :** Les doublons gonflent les sommes et les comptages. Une clé étrangère orpheline empêche de rattacher correctement le fait à son axe d’analyse. Un montant erroné, dû par exemple à une unité incohérente, fausse les sommes et les moyennes.

## DS BI 2025–2026 · Tableau de bord RH

Les définitions de l’exercice 1 figurent dans les corrigés de l’examen 2024–2025 et du DS Data Warehouse 2025–2026. Les Q1 à Q3 de l’exercice 2 reprennent les mêmes questions RH du DS Data Warehouse. Ses Q4 et Q5 correspondent aux Q5 et Q6 de ce corrigé. Pour la compagnie X au T1 2023, on applique la même méthode à la clôture de mars 2023.

### Exercice 3 · Pilotage RH

**Q1 : Citer des indicateurs pour un tableau de bord RH et justifier leur choix.**

**Réponse :** L’effectif de clôture mesure la taille des équipes. Le salaire mensuel moyen compare les rémunérations. Le total de jours d’absence repère les périodes où les absences sont les plus nombreuses. Le nombre d’heures travaillées (NHT) mesure le volume de travail réalisé.

**Q2 : Donner les étapes d’un projet de Business Intelligence et décrire chacune.**

**Réponse :**

| Étape | Travail réalisé |
| --- | --- |
| Cadrer | Identifier les besoins, les indicateurs, leurs formules et les axes d’analyse. |
| Obtenir et préparer | Recenser les sources, extraire les données, corriger les types et les anomalies, puis charger les données. |
| Modéliser | Définir le grain des faits, les dimensions et les relations du modèle. |
| Calculer | Créer les mesures DAX et vérifier les résultats avec les données sources. |
| Concevoir | Choisir les visuels et les filtres pour répondre aux questions métier. |
| Publier et partager | Publier le rapport, gérer les accès et planifier l’actualisation. |

**Q3 : Proposer quatre visuels permettant d’afficher ces indicateurs dans Power BI.**

**Réponse :** Une carte affiche l’effectif de clôture. Des barres comparent le salaire moyen par compagnie. Une courbe montre les jours d’absence par mois. Une matrice présente le NHT par service et trimestre.

**Q4 : Écrire une mesure pour le NHT de 2025, celui du premier trimestre 2025 et le cumul annuel.**

**Réponse :** On part de `[NHT]` et de la table `Calendrier` du sujet. Le trimestre est numérique. Le cumul s’étend du 1ᵉʳ janvier à la dernière date visible.

```dax
NHT 2025 = CALCULATE([NHT], Calendrier[annee] = 2025)

NHT T1 2025 =
CALCULATE(
    [NHT],
    Calendrier[annee] = 2025,
    Calendrier[trimestre] = 1
)

NHT Cumul annuel = TOTALYTD([NHT], Calendrier[Date])
```

## DS BI 2025–2026 · Lecture des mesures DAX

### Exercice 3 · Q5

**Q5a : Décrire la formule `NHT_30`.**

```dax
NHT_30 =
CALCULATE(
    [NHT],
    DATESBETWEEN('date'[Date], MAX('date'[Date]) - 30, MAX('date'[Date]))
)
```

**Réponse :** Elle recalcule le NHT sur l’intervalle allant de la dernière date visible moins 30 jours à cette dernière date. Les deux bornes sont incluses, ce qui représente 31 dates si le calendrier les contient toutes. Pour compter exactement 30 dates en incluant la date de fin, on soustrait 29.

**Q5b : Décrire la formule `NHT P`.**

```dax
NHT P = CALCULATE([NHT], PREVIOUSDAY('date'[Date]))
```

**Réponse :** Elle recalcule le NHT pour la veille de la première date du contexte. Sur la ligne du 15 janvier, elle renvoie le NHT du 14 janvier. Si le visuel filtre du 10 au 15 janvier, la date de référence est le 10 janvier et la veille est le 9 janvier.

Dans ces deux formules, `'date'` est le nom de table écrit dans le sujet. Si le modèle nomme la table `Calendrier`, on remplace `'date'[Date]` par `Calendrier[Date]`.

## Examen 2026–2027 · Réservations hôtelières

### Exercice 1 · Définitions

**Q1 : Définir les mesures et la Business Intelligence.**

**Réponse :** Une mesure est une valeur d’analyse calculée à partir des faits, par exemple un total, une moyenne ou un comptage. En DAX, une mesure se recalcule selon les filtres. La définition de la Business Intelligence figure à l’exercice 1 du corrigé 2024–2025.

### Exercice 2 · Modélisation

**Q1 : Quelles sont les tables de faits ?**

**Réponse :** `FaitReservation` contient une ligne par réservation et la clé `IdReservation` identifie chaque ligne.

**Q2 : Quelles sont les mesures ?**

**Réponse :** Le nombre de réservations est le nombre de lignes. Le chiffre d’affaires est la somme des prix totaux. La durée d’un séjour est la différence, en jours, entre le départ et l’arrivée. On peut sommer les nuitées ou calculer une durée moyenne.

**Q3 : Combien de tables de dimensions sont retenues et quelles sont-elles ?**

**Réponse :** Cinq dimensions sont retenues dans cette proposition. Ce sont Client, Hôtel, Chambre, Date et Moyen de paiement. La même dimension Date joue deux rôles, arrivée et départ.

**Q4 : Tracer le schéma en étoile dimensionnel de l’entrepôt.**

**Réponse :** Les cinq dimensions sont reliées directement à la table de faits. La réservation référence l’hôtel associé à la chambre. Le chargement contrôle la cohérence de ce rattachement.

```mermaid
flowchart TD
    A["Client"] --> F["FaitReservation"]
    B["Hôtel"] --> F
    C["Chambre"] --> F
    D["Date"] --> F
    E["Paiement"] --> F
```

| Table | Clés et champs |
| --- | --- |
| FaitReservation | `IdReservation` (CP), `IdClient`, `IdHotel`, `IdChambre`, `IdArrivee`, `IdDepart`, `IdPaiement` (CE), `PrixTotal`, `NbNuits`. |
| Dimensions | Client (identité, pays d’origine), Hôtel (ville, pays, catégorie, étoiles), Chambre (type, capacité, tarif), Date (mois, trimestre, année), Paiement (libellé). Chaque dimension a sa propre CP. |

**Q5 : Transformer le schéma précédent en schéma en flocon de neige.**

**Réponse :** On extrait Ville et Pays de la dimension Hôtel. `DimHotel` porte `IdVille` et `DimVille` porte `IdPays`. Le chemin devient Pays → Ville → Hôtel → Réservation. Le pays d’origine du client reste un attribut du client.

Dans Power BI, on peut utiliser la relation active sur l’arrivée et activer celle du départ dans une mesure avec `USERELATIONSHIP`, ou utiliser une dimension Date par rôle.

## Examen 2026–2027 · Tableau de bord e-commerce

### Exercice 3 · Indicateurs et mesures DAX

**Q1 : Citer quatre indicateurs clés pour analyser les performances commerciales et justifier le choix.**

**Réponse :** Le chiffre d’affaires mesure la valeur des ventes. Le nombre de commandes distinctes mesure l’activité commerciale. Le nombre d’unités vendues mesure les volumes. Le panier moyen, obtenu en divisant le CA par le nombre de commandes, mesure la valeur moyenne d’une commande.

**Q2 : Donner les étapes à suivre pour réaliser un projet de BI et décrire chaque étape.**

**Réponse :** Les six étapes sont détaillées à la Q2 du tableau de bord RH 2025–2026. Ici, on les applique aux commandes et aux produits. On fixe le grain à la ligne de commande pour distinguer les quantités vendues et les commandes uniques.

**Q3 : Proposer quatre visuels permettant d’afficher ces indicateurs dans Power BI.**

**Réponse :** Une courbe suit le CA mensuel. Une carte affiche le nombre de commandes. Des barres comparent les unités vendues par catégorie de produit. Une courbe distincte montre l’évolution du panier moyen par mois.

**Q4a–b : Écrire une mesure pour calculer le CA de 2024 et le cumul mensuel (MTD).**

**Réponse :** `CALCULATE` applique le filtre sur l’année à la mesure `[CA]`. `TOTALMTD` calcule le CA du premier jour du mois jusqu’à la dernière date visible.

```dax
CA 2024 = CALCULATE([CA], Calendrier[annee] = 2024)

CA Cumul mensuel = TOTALMTD([CA], Calendrier[Date])
```

**Q5a–b : Décrire les formules `CA_30` et `CA_P`.**

```dax
CA_30 =
CALCULATE(
    [CA],
    DATESBETWEEN(
        Calendrier[Date], MAX(Calendrier[Date]) - 30, MAX(Calendrier[Date])
    )
)

CA_P = CALCULATE([CA], PREVIOUSDAY(Calendrier[Date]))
```

**Réponse :** `CA_30` cumule le CA entre la dernière date visible moins 30 jours et cette date, soit jusqu’à 31 dates avec les bornes incluses. `CA_P` donne le CA de la veille de la première date visible. Ces deux formules reprennent la logique des mesures de NHT du DS 2025–2026.

## DS 2026–2027 · Data Warehouse et Data Mining

### Exercice 1 · ETL, faits et stockage

**Q1 : Définir le processus ETL et expliquer le rôle de chacune de ses trois étapes dans l’alimentation d’un Data Warehouse.**

**Réponse :** L’ETL (Extract, Transform, Load) extrait les données de sources telles que des fichiers, des bases ou des applications. Il les transforme en contrôlant leur qualité, en harmonisant les types et les formats, en dédoublonnant et en appliquant les règles métier. Il charge ensuite les données dans l’entrepôt. On charge généralement les dimensions avant les faits pour pouvoir affecter les clés de dimensions aux faits.

**Q2 : Définir la table de faits et préciser son rôle dans un Data Warehouse.**

**Réponse :** La table de faits enregistre les événements ou observations du processus étudié à un grain donné. Elle porte les mesures stockées et les clés étrangères des dimensions, ce qui permet de calculer des indicateurs selon plusieurs axes.

**Q3 : Dans PostgreSQL, à quoi sert un tablespace ? Quel est l’intérêt de stocker des tables dans différents tablespaces ?**

**Réponse :** Voir l’exercice 3, Q1 du DS Data Warehouse 2025–2026.

### Exercice 2 · Consultations

Les réponses reprennent le cas de l’examen 2024–2025, exercice 2. Dans ce DS, la Q1 demande uniquement la table de faits, la Q2 les mesures et la Q3 les dimensions. Les Q4 et Q5 demandent les mêmes schémas en étoile et en flocon.

### Exercice 3 · Ressources humaines

Les Q1 à Q6 reprennent le cas RH du DS Data Warehouse 2025–2026 dans le même ordre. Pour l’effectif de la compagnie X au T1 2023, on utilise les observations de fin mars 2023.

## Pratique DAX · Construire et contrôler un modèle

**Q1 : Comment préparer le modèle du sujet Assurance avant de créer les mesures ?**

**Réponse :** Dans Power BI Desktop, importer les données puis vérifier les types dans Power Query. `Annee`, `Mois` et `Nombre` sont des entiers, `Montant` est numérique, et les codes sont du texte. La dernière année du tableau est imprimée « 203 ». Il faut vérifier la valeur source avant de la corriger ou de charger la ligne. Créer ensuite `DateMois` au premier jour de chaque mois et lui attribuer le type Date.

**Q2 : Comment créer un calendrier pour les exercices 2022 à 2025 ?**

**Réponse :** Créer une table DAX qui couvre toute la période des exercices, puis ajouter ses trois colonnes calculées. Créer chaque formule séparément dans Power BI.

```dax
Calendrier = CALENDAR(DATE(2022, 1, 1), DATE(2025, 12, 31))

Année = YEAR(Calendrier[Date])
Mois = MONTH(Calendrier[Date])
Trimestre = QUARTER(Calendrier[Date])
```

Marquer `Calendrier` comme table de dates et sélectionner `Date`. Créer une relation active de `Calendrier[Date]` (1) vers `Ventes[DateMois]` (N), avec filtrage du calendrier vers les ventes. Adapter l’orthographe des colonnes si le sujet utilise `annee` et `trimestre`.

**Q3 : Comment calculer et vérifier les quatre mesures du sujet Assurance ?**

**Réponse :** Créer les mesures suivantes. `DIVIDE` renvoie une valeur vide si le nombre de contrats est zéro. Une matrice avec l’agence en ligne et les mesures en valeurs permet de vérifier leur réaction aux filtres.

```dax
Montant total = SUM(Ventes[Montant])
Nombre contrats = SUM(Ventes[Nombre])
Montant moyen = DIVIDE([Montant total], [Nombre contrats])
NbAgences = DISTINCTCOUNT(Ventes[Agence])
```

| Filtre d’après le sujet | Montant total | Nombre contrats | Montant moyen | NbAgences |
| --- | ---: | ---: | ---: | ---: |
| Janvier 2024 | 1 200 | 2 | 600 | 1 |
| Mars 2024 | 4 100 | 21 | 195,24 | 2 |

## Pratique DAX · Cumuls, veille et part RH

**Q4 : Quels résultats doit-on obtenir sur un calendrier journalier ?**

**Réponse :** Prenons des ventes de 50 le 31 décembre 2023, 100 le 1ᵉʳ janvier 2024, 40 le 2 janvier et 60 le 1ᵉʳ février. Les mesures du corrigé e-commerce produisent les résultats suivants. Le cumul annuel utilise la même logique que le NHT, appliquée à `[CA]`.

| Date visible | CA du jour | Cumul mensuel | Cumul annuel | CA de la veille |
| --- | ---: | ---: | ---: | ---: |
| 1ᵉʳ janvier 2024 | 100 | 100 | 100 | 50 |
| 2 janvier 2024 | 40 | 140 | 140 | 100 |
| 1ᵉʳ février 2024 | 60 | 60 | 200 | Vide |

**Q5 : Comment calculer la part de l’effectif par organisation ?**

**Réponse :** Pour un mois de clôture déjà sélectionné, on compte les numéros d’employés distincts. On divise l’effectif visible par l’effectif de toutes les organisations en conservant le filtre de période et les autres filtres. `IdEmploye` représente ici le numéro métier stable. Avec une dimension versionnée, utiliser un numéro métier stable exposé par le fait, ou compter les lignes au grain employé-mois quand exactement un mois est sélectionné.

```dax
Effectif = DISTINCTCOUNT(FaitRH[IdEmploye])

Part effectif =
DIVIDE(
    [Effectif],
    CALCULATE([Effectif], REMOVEFILTERS(DimOrganisation))
)
```

Dans une matrice par compagnie, si X compte 40 employés et le total est de 100, la mesure affiche **40 %** avec le format Pourcentage.

**Q6 : Quand utiliser une colonne calculée, `COUNTROWS` et `DISTINCTCOUNT` ?**

**Réponse :** La durée d’une réservation est calculée pour chaque ligne. On utilise une colonne calculée pour obtenir cette durée et des mesures pour les résultats du rapport.

```dax
NbNuits = DATEDIFF(Reservation[DateArrivee], Reservation[DateDepart], DAY)

Nb réservations = COUNTROWS(Reservation)
Total nuitées = SUM(Reservation[NbNuits])
Nb clients = DISTINCTCOUNT(Reservation[IdClient])
```

Deux séjours de deux et trois nuits effectués par un même client donnent deux réservations, cinq nuitées et un client distinct. On contrôle à l’import que chaque départ est postérieur à l’arrivée.

## Théorie · Décisionnel et entrepôt de données

**Q1 : Quel est le rôle du système opérant, du système d’information et du système de pilotage ?**

**Réponse :** Le système opérant exécute les activités de l’entreprise. Le système d’information collecte, mémorise, traite et diffuse l’information. Le système de pilotage analyse la situation, prend les décisions et contrôle l’exécution.

**Q2 : Quelle est la différence entre système opérationnel et système décisionnel ?**

**Réponse :** Le système opérationnel enregistre l’activité quotidienne, comme une réservation. Le système décisionnel analyse les données intégrées et historiques, par exemple les réservations par mois et par ville.

**Q3 : Quelles sont les quatre caractéristiques d’un Data Warehouse ?**

**Réponse :** Les données sont orientées sujet, car elles sont organisées par domaine métier. Elles sont intégrées, car elles sont harmonisées entre les sources. Elles sont historisées, car elles conservent plusieurs périodes. Elles sont non volatiles, car les données chargées restent stables pour l’analyse et sont alimentées par des traitements maîtrisés.

**Q4 : Quelles sont les fonctions essentielles d’une chaîne BI ?**

**Réponse :** Elle collecte les données des sources, les intègre après transformation, les organise dans l’entrepôt et les restitue aux utilisateurs. La documentation des sources, champs et règles de calcul accompagne ces étapes.

**Q5 : Qu’est-ce qu’un Data Mart ?**

**Réponse :** Un Data Mart est un ensemble de données décisionnelles centré sur une activité ou un domaine, comme les ventes ou les ressources humaines.

**Q6 : Comment définir le grain d’une table de faits ?**

**Réponse :** Le grain précise ce que représente une ligne, par exemple une consultation, une ligne de commande ou l’observation d’un employé à la fin d’un mois. Il se définit avant les clés et les mesures afin que tous les faits d’une table soient au même niveau de détail.

**Q7 : Qu’est-ce qu’une hiérarchie dimensionnelle ?**

**Réponse :** Une hiérarchie organise un axe d’analyse du niveau général au niveau détaillé. Une hiérarchie Année → Trimestre → Mois → Jour permet de descendre d’un total annuel au détail journalier.

**Q8 : Quelle est la différence entre schéma en étoile et schéma en flocon ?**

**Réponse :** En étoile, chaque dimension est liée directement au fait et contient ses attributs descriptifs. En flocon, certains niveaux sont normalisés dans des sous-dimensions reliées entre elles, comme Région → Département → Magasin → Vente.

**Q9 : À quoi servent les clés primaire, étrangère et de substitution ?**

**Réponse :** La clé primaire identifie une ligne. La clé étrangère assure le lien vers une autre table. Une clé de substitution est un identifiant technique créé dans l’entrepôt, par exemple pour identifier séparément plusieurs versions d’un même employé.

**Q10 : Peut-on additionner toutes les mesures ?**

**Réponse :** Le chiffre d’affaires se somme sur les lignes de vente. L’effectif mensuel se lit à une date de référence et sa somme sur plusieurs mois compte plusieurs fois les mêmes employés. Un ratio se recalcule à partir des totaux de son numérateur et de son dénominateur.

**Q11 : Qu’est-ce que l’analyse multidimensionnelle ?**

**Réponse :** Elle étudie les mêmes indicateurs selon plusieurs axes. On peut, par exemple, lire le chiffre d’affaires par produit, par région et par mois, puis descendre de la région à la ville.

## Théorie · Exemples du support et Power BI

**Q12 : Comment modéliser les ventes par produit, client, vendeur et date ?**

**Réponse :** Dans l’exercice 1 du support, une ligne de `FaitVente` représente une vente d’un seul produit. Le fait contient le montant et les clés étrangères vers Produit, Client, Vendeur et Date. La famille est un attribut de Produit, la catégorie socioprofessionnelle un attribut de Client et le service un attribut de Vendeur. La somme du montant donne le chiffre d’affaires.

**Q13 : Comment modéliser les ventes d’articles jetables en étoile puis en flocon ?**

**Réponse :** Dans l’exercice 2 du support, une ligne porte le nombre d’articles et le CA par type d’article, magasin et période. En étoile, les dimensions TypeArticle, Magasin et Période sont directement liées au fait. En flocon, on ajoute Département puis Région à la branche Magasin, et Mois, Trimestre puis Année à la branche Période. Les clés de Mois et de Trimestre distinguent les années.

**Q14 : Quel est le rôle de Power BI Desktop, du Service Power BI et de l’application mobile ?**

**Réponse :** Desktop sert à importer, préparer et modéliser les données, puis à créer un rapport. Le Service Power BI sert à publier, partager et actualiser les rapports selon les accès. L’application mobile permet de consulter les rapports et tableaux de bord publiés.

**Q15 : À quoi servent Power Query et DAX ?**

**Réponse :** Power Query prépare les données avant leur chargement, par exemple en corrigeant les types ou en construisant une date mensuelle. DAX calcule des mesures, colonnes et tables dans le modèle, par exemple le montant total filtré par agence.

**Q16 : Quelle est la différence entre une colonne calculée et une mesure DAX ?**

**Réponse :** Une colonne calculée donne une valeur par ligne, stockée dans un modèle importé et recalculée à l’actualisation. Une mesure s’évalue dans le contexte du rapport. Dans une matrice, elle peut donc renvoyer un résultat par région et un autre au total.

**Q17 : Que font `CALCULATE`, `TOTALMTD` et `TOTALYTD` ?**

**Réponse :** `CALCULATE` évalue une expression dans un contexte de filtre modifié. `TOTALMTD` calcule un cumul depuis le début du mois et `TOTALYTD` depuis le début de l’année, jusqu’à la dernière date visible. Les formules utilisent une dimension Date continue et reliée aux faits.

### Sources du module

*Business Intelligence Partie 3*, diapositives 1 à 40. Examen BI 2024–2025, DS 2025–2026 de Data Warehouse et Data Mining, DS BI 2025–2026, examen BI 2026–2027 et DS 2026–2027 de Data Warehouse et Data Mining.

Vérification technique sur [Microsoft Learn — Fonctions de temps DAX](https://learn.microsoft.com/fr-fr/dax/time-intelligence-functions-dax) et [PostgreSQL — Tablespaces](https://www.postgresql.org/docs/current/manage-ag-tablespaces.html).

