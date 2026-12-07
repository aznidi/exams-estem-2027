# Business Intelligence · Corrigé 2025–2026 I

## Exercice 3 · Tableau de bord des ressources humaines

**Q1 : Citer quelques indicateurs sur lesquels vous allez vous baser en justifiant votre réponse.**

**Réponse :**

| Indicateur | Calcul et intérêt |
| --- | --- |
| Effectif à la clôture | Nombre de salariés actifs à la date de référence. Il permet de suivre la taille des équipes. |
| Nombre d’heures travaillées (NHT) | Somme des heures travaillées sur la période. Elle mesure le volume de travail réalisé. |
| Taux d’absentéisme | Jours d’absence ÷ jours de travail théoriques × 100, sur le même périmètre. Il permet de comparer des services de tailles différentes. |
| Salaire mensuel moyen | Moyenne des salaires mensuels sur un mois de référence. Elle permet de comparer les niveaux de rémunération des services. |

**Q2 : Donner les étapes à suivre pour réaliser un projet de Business Intelligence et décrire chaque étape.**

**Réponse :**

| Étape | Application au suivi RH |
| --- | --- |
| Cadrer le besoin | Définir les questions de pilotage, les indicateurs, leurs règles de calcul et les axes d’analyse. |
| Collecter et préparer les données | Recenser les sources RH, extraire les données, traiter les doublons et harmoniser les dates et les unités. |
| Construire le modèle | Définir la granularité des faits et les relier aux dimensions comme la date, l’employé et le service. |
| Calculer et contrôler | Créer les mesures DAX et rapprocher quelques résultats des relevés RH. |
| Concevoir le rapport | Associer un visuel à chaque question et ajouter les filtres utiles, par exemple le service et la période. |
| Publier et maintenir | Organiser les droits d’accès, planifier l’actualisation et vérifier la qualité des données chargées. |

**Q3 : Proposer quatre visuels permettant d’afficher ces indicateurs dans Power BI.**

**Réponse :**

| Visuel | Configuration et justification |
| --- | --- |
| Carte | Afficher l’effectif à la clôture de la période sélectionnée pour lire rapidement ce total. |
| Courbe | Placer l’année-mois en abscisse et le NHT en ordonnée pour suivre son évolution. |
| Barres horizontales | Placer le service en catégories et le taux d’absentéisme en valeurs pour comparer les services. |
| Matrice | Placer le service en lignes, le mois en colonnes et le salaire moyen en valeurs pour comparer les services et les périodes. |

## Exercice 3 · Calculs DAX

**Q4 : Écrire les mesures du NHT de 2025, du premier trimestre 2025 et du cumul de l’année.**

**Réponse :** On utilise la mesure `[NHT]` et la table `Calendrier` reliée aux données d’heures. Le trimestre est supposé numérique. Les deux périodes fixes se lisent sur un visuel sans autre filtre de date.

```dax
NHT 2025 =
CALCULATE([NHT]; Calendrier[annee] = 2025)

NHT T1 2025 =
CALCULATE([NHT]; Calendrier[annee] = 2025; Calendrier[trimestre] = 1)

NHT Cumul annuel =
TOTALYTD([NHT]; Calendrier[Date])
```

La première mesure sélectionne l’année 2025. La deuxième retient janvier, février et mars 2025. Le cumul annuel additionne les heures du 1er janvier à la dernière date visible. Sur une ligne de février 2025, il regroupe donc janvier et février. Les points-virgules reprennent la syntaxe de l’énoncé. Dans un modèle configuré avec des virgules, utiliser des virgules.

**Q5a : Décrire la formule `NHT_30`.**

```dax
NHT_30 =
CALCULATE(
    [NHT];
    DATESBETWEEN('date'[Date]; MAX('date'[Date]) - 30; MAX('date'[Date]))
)
```

**Réponse :** Elle recalcule le NHT entre la dernière date visible moins 30 jours et cette dernière date. Les deux bornes sont incluses. Si la dernière date est le 30 juin, la mesure couvre du 31 mai au 30 juin, soit **31 dates** dans un calendrier continu. Pour une fenêtre de **30 dates** incluant le 30 juin, il faut utiliser `MAX('date'[Date]) - 29`.

**Q5b : Décrire la formule `NHT P`.**

```dax
NHT P = CALCULATE([NHT]; PREVIOUSDAY('date'[Date]))
```

**Réponse :** Elle renvoie les heures travaillées la veille de la **première date visible** dans le contexte courant. Sur la ligne du 15 mars, elle donne le NHT du 14 mars. Si le contexte contient les dates du 11 au 15 mars, elle donne le NHT du 10 mars.

Le sujet écrit `'date'[Date]` à la Q5. Si la table du modèle s’appelle `Calendrier`, utiliser `Calendrier[Date]`.

[Microsoft Learn — TOTALYTD](https://learn.microsoft.com/fr-fr/dax/totalytd-function-dax) · [DATESBETWEEN](https://learn.microsoft.com/fr-fr/dax/datesbetween-function-dax) · [PREVIOUSDAY](https://learn.microsoft.com/fr-fr/dax/previousday-function-dax)
