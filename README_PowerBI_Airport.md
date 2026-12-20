# Airport Authority : analyse de la ponctualité du trafic aérien (Power BI)

Tableau de bord Power BI interactif pour suivre la ponctualité des vols domestiques américains en 2018, comprendre les causes des retards et des annulations, et repérer les compagnies et aéroports les plus en difficulté.

Cas d'étude : le rôle d'un analyste de données au sein d'une autorité aéroportuaire, chargé d'éclairer la direction des opérations sur la ponctualité du trafic aérien.

## Données

Kaggle, « Airline Delay and Cancellation Data, 2009 - 2018 » (fichier `2018.csv`, 7 213 446 vols).
Les données ne sont pas incluses dans ce dépôt : elles sont téléchargeables sur Kaggle.

Règle métier utilisée : un vol est considéré comme retardé lorsque son retard à l'arrivée est supérieur ou égal à 15 minutes.

## Contenu du tableau de bord

Le rapport comporte trois pages, reliées par des boutons de navigation, avec trois segments communs (période, compagnie, aéroport d'origine).

### 1. Vue d'ensemble
Cartes d'indicateurs (nombre de vols, taux d'annulation, retard moyen, % de vols retardés), évolution mensuelle du trafic et du retard moyen, retard moyen par compagnie, % de vols retardés par mois.

![Vue d'ensemble](images/01_vue_ensemble.png)

### 2. Retards et annulations
Causes d'annulation, retard moyen selon le jour de la semaine et la tranche horaire de départ, relation entre distance et retard, annulations par aéroport d'origine.

![Retards et annulations](images/02_retards_annulations.png)

### 3. Aéroports et performance au sol
Temps de roulage au départ et à l'arrivée par aéroport, ponctualité des aéroports, principales liaisons (origine → destination).

![Aéroports et performance au sol](images/03_aeroports_performance_sol.png)

## Préparation et modélisation

- **Préparation (Power Query)** : sélection des colonnes utiles, contrôle des types, traitement des valeurs manquantes (retards vides pour les vols annulés, code d'annulation vide pour les vols non annulés) et des valeurs aberrantes, création du statut du vol, du libellé de la cause d'annulation, de la tranche horaire de départ et de la tranche de distance.
- **Modèle de données** : modèle en étoile avec une table Calendrier et des tables de dimension.
- **Mesures (DAX)** : nombre de vols, vols annulés et taux d'annulation, retard moyen au départ et à l'arrivée, % de vols retardés, temps de roulage moyen, distance moyenne.

## Principaux constats (2018)

- **Niveau global** : 7 213 446 vols, dont 18,75 % retardés de 15 minutes ou plus. Le retard moyen à l'arrivée est de 5,05 minutes et le taux d'annulation d'environ 2 %.
- **Saisonnalité** : la part de vols retardés est la plus élevée en juillet et août (environ 22 %) et la plus basse autour de 16 %, notamment en mars et en septembre.
- **Jour et heure** : les retards sont les plus marqués en soirée (10,38 minutes en moyenne entre 18 h et 23 h) et le vendredi (7,22 minutes), suivi du jeudi (6,67 minutes). Le samedi est le jour le moins touché (1,78 minute).
- **Annulations** : la météo est la première cause (environ 62 000 vols annulés), devant la compagnie et le système aérien national. La sécurité est quasi négligeable.
- **Compagnies** : les retards moyens les plus élevés concernent Frontier (F9, environ 14 minutes), JetBlue (B6) et Allegiant (G4).
- **Aéroports** : parmi les aéroports affichés, ATL est le plus ponctuel (82,69 % de vols à l'heure) et ORD le moins (73,32 %). LGA a le temps de roulage au départ le plus long, supérieur à 25 minutes.
- **Distance** : le nuage de points ne montre pas de relation nette entre la distance moyenne et le retard à l'arrivée.

## Recommandations pour la direction des opérations

Ces recommandations s'appuient sur une analyse descriptive : ce sont des hypothèses d'action à valider avec des données opérationnelles complémentaires (effectifs, rotations, capacité des pistes).

| # | Constat chiffré | Recommandation | Indicateur de suivi |
|---|---|---|---|
| 1 | Les retards s'accumulent au fil de la journée : -2,47 min la nuit, 0,14 min le matin, 7,64 min l'après-midi, 10,38 min en soirée. Les jeudis et vendredis sont les plus touchés (13,91 et 13,86 min en soirée). | Renforcer les ressources au sol (équipes, rotations) sur la tranche 18 h - 23 h les jeudis et vendredis, et prévoir des marges dans les rotations de fin de journée pour limiter la propagation des retards. | Retard moyen à l'arrivée en soirée, par jour de la semaine |
| 2 | Le trafic et les retards culminent en été : environ 22 % de vols retardés en juillet et août, contre environ 16 % en mars et en septembre. | Mettre en place un plan de capacité estival (renforts, planification des travaux et de la maintenance hors période de pointe). | % de vols retardés par mois |
| 3 | Les aéroports ne se valent pas : ATL atteint 82,69 % de vols à l'heure, contre 74,86 % pour LGA et 73,32 % pour ORD. LGA affiche aussi le roulage au départ le plus long (plus de 25 min). | Réaliser un audit de la congestion au sol et du séquencement des départs sur LGA et ORD, en prenant ATL comme référence de comparaison. | Temps de roulage moyen au départ, % de vols à l'heure par aéroport |
| 4 | La météo est la première cause d'annulation (environ 62 000 vols), mais la compagnie (environ 30 000) et le système aérien national (environ 25 000) représentent ensemble près de 55 000 annulations. | Préparer des protocoles de gestion des perturbations météo (replanification rapide, information des passagers), et agir sur les causes maîtrisables en échangeant avec les compagnies sur leurs annulations. | Nombre d'annulations par cause |
| 5 | Les retards moyens les plus élevés concernent Frontier (F9, environ 14 min), JetBlue (B6) et Allegiant (G4). | Instaurer un suivi régulier de la ponctualité par compagnie, avec un point d'échange avec les compagnies les plus en retard. | Retard moyen par compagnie, suivi trimestriel |

**À noter** : la distance du vol n'explique pas nettement les retards (pas de relation visible dans le nuage de points). Les actions doivent donc cibler le moment de la journée, la saison et l'aéroport plutôt que la longueur des vols.

**Priorisation proposée** : les recommandations 1 et 5 sont les plus rapides à mettre en œuvre (organisation interne et dialogue), la 3 demande une étude préalable, la 2 se planifie à l'avance, et la 4 combine préparation et action sur les causes contrôlables.


## Outils

Power BI Desktop, Power Query, DAX
