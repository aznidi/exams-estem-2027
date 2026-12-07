# Business Intelligence

## 1. Théorie · Définitions du décisionnel

**Q1 : Qu’est-ce que la Business Intelligence ?**

**Réponse :** La Business Intelligence (BI), ou informatique décisionnelle, regroupe les méthodes et les outils qui collectent, préparent, analysent et présentent les données pour aider à la prise de décision.

**Q2 : Qu’est-ce que Power BI ?**

**Réponse :** Power BI est la plateforme d’analyse de données de Microsoft. Elle permet de se connecter à plusieurs sources, de préparer et modéliser leurs données, puis de créer et partager des rapports interactifs.

**Q3 : Quels sont les rôles des systèmes opérant, d’information et de pilotage ?**

**Réponse :** Le système opérant réalise les activités de l’entreprise. Le système d’information collecte, mémorise et diffuse l’information. Le système de pilotage analyse les résultats, prend les décisions et contrôle leur exécution.

**Q4 : Quelle est la différence entre un système opérationnel (OLTP) et un système décisionnel (OLAP) ?**

**Réponse :** L’OLTP enregistre les opérations courantes, comme la création d’une réservation. L’OLAP facilite l’analyse de volumes de données selon plusieurs dimensions, par exemple le nombre de réservations par mois, hôtel et région.

**Q5 : Qu’est-ce qu’un Data Warehouse et quelles sont ses caractéristiques ?**

**Réponse :** Un Data Warehouse est un entrepôt destiné à l’analyse et à la prise de décision. Il conserve des données **orientées sujet** comme les ventes, **intégrées** entre plusieurs sources, **historisées** sur plusieurs périodes et **non volatiles**, donc relativement stables après leur chargement.

**Q6 : Qu’est-ce qu’un Data Mart ?**

**Réponse :** Un Data Mart est un ensemble de données décisionnelles centré sur un métier ou un domaine, comme les ressources humaines ou les ventes.

**Q7 : Que signifie ETL et quel est son rôle ?**

**Réponse :** L’ETL (*Extract, Transform, Load*) est un processus d’intégration qui alimente l’entrepôt. Il **extrait** les données des sources, les **transforme** en contrôlant leur qualité et en harmonisant leurs formats, puis les **charge** dans le système cible. On charge généralement les dimensions avant les faits pour pouvoir rattacher les faits aux bonnes clés de dimensions.

**Q8 : Qu’est-ce qu’un ODS ?**

**Réponse :** Un ODS (*Operational Data Store*) est un référentiel qui intègre des données opérationnelles récentes issues de plusieurs systèmes. Il sert au suivi de l’activité courante, par exemple aux commandes en cours. Le Data Warehouse conserve un historique plus long pour analyser l’évolution de l’activité.

## 1. Théorie · Modélisation et qualité des données

**Q9 : Qu’est-ce qu’une table de faits et quel est son rôle dans un Data Warehouse ?**

**Réponse :** Une table de faits enregistre des événements ou des observations à un grain défini. Elle contient des clés étrangères vers les dimensions et généralement des valeurs à analyser. Dans l’entrepôt, elle permet de calculer et d’agréger les indicateurs selon les axes métier. Par exemple, dans un fait de ventes, on additionne les montants par produit, par agence ou par mois.

**Q10 : Qu’est-ce qu’une table de dimension ?**

**Réponse :** Une table de dimension décrit un axe d’analyse. Sa clé identifie chaque ligne et ses attributs permettent de filtrer ou de regrouper les faits. Par exemple, la dimension Produit contient le nom, la marque et la catégorie.

**Q11 : Qu’est-ce qu’une mesure ?**

**Réponse :** Une mesure est une valeur quantitative utilisée pour analyser les faits, par exemple une quantité vendue ou un montant total. Elle peut être stockée dans le fait ou calculée à partir des données. Dans Power BI, une mesure DAX est un calcul évalué selon les filtres du rapport.

**Q12 : Qu’est-ce que le grain d’une table de faits ?**

**Réponse :** Le grain définit ce qu’une ligne représente. Une ligne peut correspondre à une consultation, à une ligne de commande ou à un salarié à la clôture d’un mois. On fixe le grain avant de choisir les dimensions et les mesures.

**Q13 : Qu’est-ce que l’analyse dimensionnelle ?**

**Réponse :** L’analyse dimensionnelle étudie une mesure selon un ou plusieurs axes, appelés dimensions. Par exemple, on analyse le chiffre d’affaires par produit, par région et par mois, puis on peut passer du total régional au détail par ville.

**Q14 : Donner trois anomalies capables de fausser une analyse.**

**Réponse :** Un doublon gonfle les totaux. Une clé étrangère orpheline empêche d’associer correctement un fait à sa dimension. Des montants exprimés dans plusieurs devises sans conversion rendent la somme ou la moyenne incohérente.

**Q15 : À quoi sert un tablespace dans PostgreSQL ?**

**Réponse :** Un tablespace désigne un emplacement du système de fichiers utilisé pour stocker des objets tels que des tables ou des index. Il permet notamment de répartir les objets entre différents supports de stockage.

## 1. Théorie · Hiérarchies et schémas

**Q16 : Qu’est-ce qu’une hiérarchie dimensionnelle ?**

**Réponse :** Une hiérarchie relie des niveaux du plus général au plus détaillé. Avec Année → Trimestre → Mois → Jour, on peut passer du chiffre d’affaires annuel au détail journalier.

**Q17 : Quelle est la différence entre un schéma en étoile et un schéma en flocon ?**

**Réponse :** En étoile, les dimensions sont reliées directement au fait. En flocon, certains attributs sont déplacés dans des sous-dimensions. Par exemple, Région peut filtrer Ville, puis Hôtel, puis Réservation.

```mermaid
flowchart TD
    A["DimClient"] --> F["FaitReservation"]
    B["DimHotel"] --> F
    C["DimDate"] --> F
```

Dans cette étoile, une ligne du fait représente une réservation. La table contient les clés des trois dimensions et le prix total. Une ligne de dimension peut correspondre à plusieurs réservations.

**Q18 : À quoi servent les clés primaire, étrangère et de substitution ?**

**Réponse :** La clé primaire identifie une ligne. La clé étrangère référence une clé d’une autre table. Une clé de substitution est un identifiant technique créé dans l’entrepôt, par exemple pour identifier chaque version d’un employé.

**Q19 : Peut-on additionner toutes les mesures dans le temps ?**

**Réponse :** On peut additionner les montants de vente de plusieurs mois. On lit l’effectif à une date de référence, car additionner les effectifs mensuels recompte les salariés présents plusieurs mois. Un panier moyen global se recalcule en divisant le CA total par le nombre total de commandes distinctes.

## 1. Théorie · Modèle Power BI et indicateurs

**Q20 : Comment choisir un fait, des dimensions et des mesures à partir d’un énoncé ?**

**Réponse :** On identifie l’événement à analyser, on précise ce qu’une ligne représente, puis on sépare les axes d’analyse des valeurs à calculer.

| Domaine | Fait et grain | Axes d’analyse | Mesures |
| --- | --- | --- | --- |
| Santé | Une ligne par consultation | Personne, médecin, date | Nombre de consultations, montant, prix moyen |
| Hôtellerie | Une ligne par réservation | Client, hôtel, chambre, date | Réservations, CA, nuitées |
| Ressources humaines | Une ligne par salarié actif à la clôture d’un mois | Employé, organisation, contrat, date | Effectif de clôture, salaire moyen, jours d’absence des salariés recensés |
| Vente | Une ligne par article dans une commande | Produit, client, agence, date | CA, commandes distinctes, unités vendues |

**Q21 : Quelle est la différence entre Power Query et DAX ?**

**Réponse :** Power Query prépare les données avant leur chargement, par exemple en corrigeant les types ou en harmonisant les dates. DAX calcule des colonnes, des tables et des mesures dans le modèle.

**Q22 : Quelle est la différence entre un indicateur et un KPI ?**

**Réponse :** Un indicateur donne une information mesurable, comme le nombre mensuel de commandes. Un KPI (*Key Performance Indicator*, indicateur clé de performance) mesure la progression vers un objectif métier. Il faut préciser la valeur mesurée, son périmètre, la période et la cible.

**Exemple :** Si le CA du mois atteint 180 000 DH pour une cible de 200 000 DH, le taux d’atteinte est de **90 %** et l’écart à la cible est de **−20 000 DH**.

**Q23 : Quelles sont les étapes d’un projet Power BI ?**

**Réponse :** On définit le besoin et les indicateurs. On collecte et prépare les données, on construit le modèle et ses relations, puis on crée et vérifie les mesures DAX. On conçoit le rapport, on le publie et on organise les accès et l’actualisation.

## 2. DAX · Agréger, compter et calculer un ratio

**Q1 : Quelle est la différence entre une colonne calculée et une mesure ?**

**Réponse :** Une colonne calculée contient une valeur par ligne, par exemple le montant d’une ligne de vente. Une mesure est évaluée selon le contexte de filtre du rapport, par exemple le CA de l’agence sélectionnée.

Les exemples utilisent `Ventes` au grain ligne de commande. Une commande peut donc apparaître plusieurs fois. Les identifiants de commande sont renseignés. Créer chaque formule séparément dans **Nouvelle mesure** ou **Nouvelle colonne**, selon son type.

| Besoin | Fonction | Point à retenir |
| --- | --- | --- |
| Total, moyenne ou extrême | `SUM`, `AVERAGE`, `MIN`, `MAX` | Ces fonctions agrègent une colonne. |
| Compter les lignes | `COUNTROWS` | Une ligne est comptée même quand une de ses colonnes est vide. |
| Compter les valeurs renseignées | `COUNT` | Compte les valeurs non vides de la colonne. Pour les booléens, utiliser `COUNTA`. |
| Compter les valeurs uniques | `DISTINCTCOUNT` | Une valeur répétée ne compte qu’une fois. Utiliser `DISTINCTCOUNTNOBLANK` pour ignorer les valeurs vides. |
| Diviser | `DIVIDE` | Renvoie une valeur vide par défaut si le dénominateur est nul ou vide. |
| Calculer par ligne puis sommer | `SUMX` | Évalue l’expression pour chaque ligne avant de sommer le résultat. |

```dax
CA = SUM(Ventes[Montant])
Montant moyen par ligne = AVERAGE(Ventes[Montant])
Unités vendues = SUM(Ventes[Quantite])
Nombre de lignes = COUNTROWS(Ventes)
Commandes = DISTINCTCOUNT(Ventes[IdCommande])
Panier moyen = DIVIDE([CA], [Commandes])
CA recalculé = SUMX(Ventes, Ventes[Quantite] * Ventes[PrixUnitaire])
```

Deux lignes de 150 DH et 100 DH pour la même commande donnent **2 lignes**, **1 commande** et un **panier moyen de 250 DH**. La moyenne par ligne vaut **125 DH**. Le CA recalculé suppose des prix unitaires et des quantités exprimés sur la même base que le montant.

**Variante Assurance :** Si une ligne agrège déjà plusieurs contrats, le nombre de contrats se calcule avec `SUM(Ventes[Nombre])`. Le montant moyen par contrat est le montant total divisé par cette somme.

## 2. DAX · Filtres, conditions et parts du total

**Q2 : Comment calculer une mesure pour une période imposée ?**

**Réponse :** `CALCULATE` évalue une mesure en modifiant son contexte de filtre. Ici, `Calendrier` filtre `Ventes` par une relation active et les colonnes `Mois` et `Trimestre` sont numériques.

```dax
CA 2024 = CALCULATE([CA], Calendrier[Annee] = 2024)

CA janvier 2024 =
CALCULATE([CA], Calendrier[Annee] = 2024, Calendrier[Mois] = 1)

CA T1 2025 =
CALCULATE([CA], Calendrier[Annee] = 2025, Calendrier[Trimestre] = 1)
```

Ces mesures imposent les filtres des colonnes citées et conservent les autres filtres, par exemple celui de l’agence. Le même principe s’applique au **nombre d’heures travaillées** en remplaçant `[CA]` par la mesure d’heures.

**Q3 : Comment filtrer sur une condition et calculer une part du total ?**

**Réponse :** `FILTER` renvoie les lignes qui respectent une condition. Pour une part du total, on utilise `REMOVEFILTERS` sur la dimension dont on veut retirer le filtre au dénominateur.

```dax
CA lignes de 500 DH ou plus =
CALCULATE([CA], FILTER(Ventes, Ventes[Montant] >= 500))

Part CA agence =
DIVIDE([CA], CALCULATE([CA], REMOVEFILTERS(DimAgence)))
```

Si une agence réalise 30 000 DH et que l’ensemble des agences totalise 120 000 DH pendant la période sélectionnée, sa part vaut **25 %**. Appliquer le format Pourcentage à la mesure.

**Q4 : Quand utiliser `IF`, `SWITCH` et `VAR` ?**

**Réponse :** `IF` choisit entre deux résultats. `SWITCH` associe plusieurs cas à des résultats. `VAR` nomme un calcul intermédiaire que l’on peut utiliser dans l’expression après `RETURN`.

```dax
Statut objectif =
VAR Cible = 200000
RETURN IF([CA] >= Cible, "Atteint", "À améliorer")

Libellé du trimestre =
SWITCH(Calendrier[Trimestre], 1, "T1", 2, "T2", 3, "T3", 4, "T4")
```

`Statut objectif` est une mesure utilisée avec un filtre de mois et une cible mensuelle fixe. `Libellé du trimestre` est une colonne calculée dans `Calendrier`.

## 2. DAX · Calendrier et calculs temporels

**Q5 : Comment préparer le calendrier pour les calculs de temps ?**

**Réponse :** Créer une table avec une ligne par jour, des dates uniques et continues sur les années analysées. Marquer la table comme table de dates, puis créer une relation active de `Calendrier[Date]` (1) vers `Ventes[DateVente]` (N). Utiliser la date du calendrier dans les visuels.

```dax
Calendrier = CALENDAR(DATE(2023, 1, 1), DATE(2025, 12, 31))
Annee = YEAR(Calendrier[Date])
Mois = MONTH(Calendrier[Date])
Trimestre = QUARTER(Calendrier[Date])
```

La première formule crée une table. Les trois suivantes créent des colonnes dans cette table. Adapter les bornes aux périodes des données et aux comparaisons voulues.

**Q6 : Comment calculer les cumuls MTD, QTD et YTD ?**

**Réponse :** MTD signifie cumul depuis le début du mois, QTD depuis le début du trimestre et YTD depuis le début de l’année. Dans chaque cas, le cumul va jusqu’à la dernière date visible.

```dax
CA MTD = TOTALMTD([CA], Calendrier[Date])
CA QTD = TOTALQTD([CA], Calendrier[Date])
CA YTD = TOTALYTD([CA], Calendrier[Date])
```

**Q7 : Comment comparer les résultats à une période précédente ?**

**Réponse :** `PREVIOUSDAY` donne la veille de la première date visible. `PREVIOUSMONTH` renvoie le mois précédent entier, d’après la première date visible. `SAMEPERIODLASTYEAR` retrouve la période correspondante de l’année précédente.

```dax
CA veille = CALCULATE([CA], PREVIOUSDAY(Calendrier[Date]))

CA mois précédent =
CALCULATE([CA], PREVIOUSMONTH(Calendrier[Date]))

CA même période N-1 =
CALCULATE([CA], SAMEPERIODLASTYEAR(Calendrier[Date]))

Variation CA annuelle =
DIVIDE([CA] - [CA même période N-1], [CA même période N-1])
```

Avec un CA de 120 000 DH sur la période et 100 000 DH sur la même période de l’année précédente, la variation est de **20 %**.

## 2. DAX · Fenêtre glissante et lecture d’une formule

**Q8 : Comment calculer le CA des 30 derniers jours avec `DATESBETWEEN` ?**

**Réponse :** On prend la dernière date visible comme borne de fin. `DATESBETWEEN` inclut les deux bornes. Pour obtenir 30 dates, on remonte de 29 jours avec un calendrier continu qui couvre la période.

```dax
CA sur 30 jours =
VAR DateFin = MAX(Calendrier[Date])
RETURN
    CALCULATE(
        [CA],
        DATESBETWEEN(Calendrier[Date], DateFin - 29, DateFin)
    )
```

Si la dernière date visible est le 30 avril, la mesure couvre la période du 1er au 30 avril. Avec `DateFin - 30`, elle inclurait également le 31 mars.

**Q9 : Quelle fonction permet d’exprimer directement une fenêtre de 30 jours ?**

**Réponse :** `DATESINPERIOD` peut construire la fenêtre à partir de sa borne de fin et d’une durée négative. Avec les mêmes dates, les deux mesures donnent le même résultat.

```dax
CA sur 30 jours bis =
CALCULATE(
    [CA],
    DATESINPERIOD(Calendrier[Date], MAX(Calendrier[Date]), -30, DAY)
)
```

**Q10 : Comment vérifier la différence entre un cumul et une valeur de la veille ?**

**Réponse :** Pour une ligne de visuel par date, on vérifie d’abord le montant du jour. On additionne ensuite les jours de la période qui correspondent au cumul demandé.

| Jour | CA du jour | CA MTD | CA YTD | CA veille |
| --- | ---: | ---: | ---: | ---: |
| 31 janvier 2024 | 100 | 100 | 100 | Vide |
| 1er février 2024 | 40 | 40 | 140 | 100 |
| 2 février 2024 | 60 | 100 | 200 | 40 |

Ce contrôle suppose qu’aucune autre vente n’a été enregistrée depuis le 1er janvier 2024. Le 2 février, le MTD additionne les deux premiers jours de février, tandis que le YTD inclut aussi le 31 janvier.

## 3. Graphiques · Choisir le visuel Power BI

| Visuel | Quand l’utiliser | Champs dans Power BI |
| --- | --- | --- |
| **Colonnes groupées** | Comparer les ventes de plusieurs régions ou périodes. | Axe X = région, axe Y = CA, légende facultative = année. |
| **Barres horizontales** | Classer des agences ou des produits, notamment quand les libellés sont longs. | Axe Y = agence, axe X = CA. Trier par CA décroissant. |
| **Courbe** | Suivre l’évolution d’une mesure dans le temps. | Axe X = année-mois, axe Y = CA. Trier les mois chronologiquement. |
| **Colonnes empilées** | Comparer des totaux et leur composition par catégorie. | Axe X = année-mois, axe Y = CA, légende = catégorie. |
| **Colonnes empilées à 100 %** | Comparer la composition relative de plusieurs groupes. | Axe X = région, axe Y = CA, légende = catégorie. |
| **Anneau ou secteurs** | Montrer la part de quelques catégories dans un seul total. | Légende = type de contrat, valeurs = nombre de contrats. |
| **Nuage de points** | Étudier le lien entre deux valeurs numériques. | X = unités vendues, Y = marge, un point par produit. |
| **Graphique combiné** | Suivre deux mesures sur la même période. | Axe X = année-mois, colonnes = CA, courbe = marge en %. Utiliser un axe secondaire si les unités diffèrent. |
| **Cascade** | Expliquer comment des hausses et des baisses conduisent à un résultat. | Catégorie = poste de variation, valeur = contribution positive ou négative à l’écart. |

**Question possible : Quel graphique choisir pour comparer le CA des agences et suivre le CA dans le temps ?**

**Réponse :** Un graphique en barres classées compare le CA des agences. Une courbe sur un axe année-mois montre la tendance, les hausses et les baisses. Chaque visuel répond à une question différente.

## 3. Graphiques · KPI et tableau de bord

| Visuel | Quand l’utiliser | Exemple de configuration |
| --- | --- | --- |
| **Carte** | Lire immédiatement une valeur clé. | Valeur = nombre de commandes dans la période filtrée. |
| **KPI** | Comparer une valeur à une cible et afficher sa tendance. | Indicateur = CA, axe de tendance = mois, cible = objectif de CA mensuel. |
| **Tableau** | Lire des valeurs détaillées sans hiérarchie. | Agence, commandes, CA et panier moyen. |
| **Matrice** | Croiser des axes et afficher des sous-totaux. | Lignes = région puis agence, colonnes = année-mois, valeurs = CA. |
| **Segment** | Filtrer les visuels du rapport de manière interactive. | Année, région ou type de contrat. |

**Question possible : Proposer quatre visuels pour piloter l’activité d’un réseau d’agences et justifier les choix.**

**Réponse :**

| Question métier | Indicateur | Visuel et justification |
| --- | --- | --- |
| Les agences atteignent-elles l’objectif mensuel ? | CA réalisé et cible mensuelle | KPI, pour voir la position par rapport à la cible et la tendance. |
| Où se situent les agences qui vendent le plus ? | CA par agence | Barres horizontales triées, pour comparer les agences. |
| Comment évolue le volume d’activité ? | Nombre de contrats par mois | Courbe, pour repérer la tendance dans le temps. |
| Quels contrats composent l’activité de chaque région ? | Part des contrats par type et par région | Colonnes empilées à 100 %, pour comparer les proportions entre régions. |

**Question possible : Quand afficher une carte et quand afficher un visuel KPI ?**

**Réponse :** La carte convient pour afficher une valeur comme **180 000 DH de CA ce mois-ci**. Le visuel KPI convient pour comparer cette valeur à une cible de **200 000 DH** et suivre son évolution dans le temps.

### Sources du module

*Business Intelligence Partie 3* et cinq sujets BI / Data Warehouse 2024–2027. Documentation [Power BI](https://learn.microsoft.com/fr-fr/power-bi/fundamentals/power-bi-overview), [ODS](https://aws.amazon.com/what-is/operational-data-store/), [DAX](https://learn.microsoft.com/fr-fr/dax/), [visuels Power BI](https://learn.microsoft.com/fr-fr/power-bi/visuals/power-bi-visualizations-overview) et [tablespaces PostgreSQL](https://www.postgresql.org/docs/current/manage-ag-tablespaces.html).
