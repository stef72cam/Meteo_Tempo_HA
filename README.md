# Météo Tempo (Home Assistant) — Prévision J+1 à J+6

Projet personnel de prévision des couleurs Tempo (bleu, blanc, rouge), conçu pour aider à anticiper les consommations électriques et à adapter les automatisations de Home Assistant.

**Version 2.2.0 — décembre 2026**

> ⚠️ Ce projet ne remplace pas l'annonce officielle Tempo. Il fournit des estimations probabilistes, susceptibles d'évoluer au fil des publications RTE et de la météo. Le modèle V2 est en cours d'évaluation en conditions réelles ; ses probabilités ne sont pas encore calibrées statistiquement.

## Quoi de neuf en V2.2 ?

La sélection des jours rouges s'appuie sur le mécanisme de période de pointe (PP) et les matrices Bellman J-1/J-2 de RTE. La V2.2 ajoute la matrice officielle des seuils blancs et retire le modèle empirique fondé sur l'indice Z. Le bleu reçoit la probabilité restante après le rouge et le blanc.

- Prévisions J+1 à J+6, couleur favorite et probabilités bleu, blanc et rouge.
- Stocks rouges et blancs propagés par scénario. Les couleurs possibles d'une journée font évoluer les seuils des jours suivants.
- Priorité à la couleur officielle Tempo. Les signaux PP affichent l'heure de leur dernière mise à jour par RTE lorsqu'elle est disponible.
- Production éolienne terrestre, offshore et solaire issue de RTE en priorité, avec estimation Open-Meteo sur 26 zones puis profils RTE antérieurs en secours.
- Vue Lovelace épurée avec probabilités, confiance indicative et deux jauges sur une échelle commune.

## Comment lire la carte ?

![Carte Lovelace avec les prévisions Tempo à six jours et les jauges rouge et blanche](apercu-lovelace.png)

| Jauge | Mesure | Repères |
|---|---|---|
| Orange | Pointe horaire de consommation résiduelle sur la journée civile | Traits rouges pour les seuils PP Bellman J-1 |
| Cyan | Moyenne de consommation résiduelle de 06 h à 06 h le lendemain | Traits blancs pour les seuils Tempo blancs |

Plusieurs traits indiquent plusieurs seuils selon les scénarios de stock. Les jauges affichent des puissances en GW. Les barres de couleur affichent les probabilités et les étoiles donnent un indice de confiance.

## Prérequis

- Home Assistant avec l'intégration `command_line`, Python 3.9+ (module `zoneinfo`, données de fuseaux horaires `Europe/Paris`) et accès HTTPS sortant depuis l'environnement qui exécute la commande. Aucun paquet Python tiers n'est requis.
- Compte [DATA RTE](https://data.rte-france.com/), application OAuth avec Client ID et Client Secret, et souscription aux API **Consumption**, **Generation Forecast**, **Tempo Like Supply Contract** et **Signal V2**.
- Intégration RTE Tempo (HACS), ou capteurs équivalents fournissant les trois stocks et la couleur du lendemain. Adapter les noms d’entités de l’exemple à ceux de votre installation.
- Pour la carte d'exemple : `bar-card` et `button-card` installés dans Home Assistant.
- Accès à Open-Meteo pour les deux options météo activées par défaut ; respecter les [conditions d'utilisation](https://open-meteo.com/en/terms) du service gratuit, réservé à l'usage non commercial.
- Deux matrices PP de la période de livraison et une matrice des seuils blancs de l’année Tempo en cours.

## Installation

### 1. Installer le script et les matrices

Copier `tempo_prevision_simple.py` à la racine de `/config` de Home Assistant. Dans le script local uniquement, renseigner `CLIENT_ID` et `CLIENT_SECRET` à la place des valeurs `REMPLIR ICI`. Le script accepte également les variables d'environnement `RTE_CLIENT_ID` et `RTE_CLIENT_SECRET` lorsqu'elles sont accessibles à son processus. **Ne jamais publier les identifiants personnels sur GitHub.**

Sur le [portail RTE — Paramètres et acteurs](https://www.services-rte.com/fr/visualisez-les-donnees-publiees-par-rte/parametres-et-acteurs), rubrique « Seuils de décision de tirage des jours PP », récupérer les deux CSV officiels de la période concernée. Pour l'hiver 2026–2027 :

```text
/config/
├── tempo_prevision_simple.py
├── tableauseuils_pp_2627_j-1.csv
├── tableauseuils_pp_2627_j-2.csv
└── tableauseuils_tempoblanc_2627.csv
```

Récupérer le classeur de la période dans la rubrique des seuils du [calendrier Tempo RTE](https://www.services-rte.com/fr/visualisez-les-donnees-publiees-par-rte/calendrier-des-offres-de-fourniture-de-type-tempo.html), puis [convertir localement son onglet de seuils en CSV](docs/migration_v2.md#installer-la-matrice-des-seuils-blancs). Placer les trois CSV à côté du Python. Renouveler les deux matrices PP à chaque période de livraison et la matrice blanche à chaque année Tempo, du 1er septembre au 31 août.

### 2. Configurer les capteurs

Utiliser [examples/configuration.yaml](examples/configuration.yaml). Fusionner `command_line:` et `template:` avec les sections existantes : ne pas dupliquer les clés ni les capteurs. Remplacer les anciennes définitions Tempo par les nouvelles, tout en conservant les autres équipements et automatisations.

Le script attend, dans cet ordre : rouges restants, blancs restants, bleus restants, couleur officielle J+1 (facultative). Les trois premiers arguments doivent être des entiers valides. Vérifier les identifiants des entités dans Outils de développement → États.

Valider la configuration, puis recharger Command Line et les entités de modèle (ou redémarrer HA si le rechargement n'est pas disponible). Pour Command Line, Outils de développement → Actions :

```yaml
action: command_line.reload
data: {}
```

### 3. Actualiser les prévisions

Par défaut, `scan_interval: 7200` lance un calcul toutes les deux heures. C'est la configuration simple recommandée. L'[exemple d'automatisation](examples/Maj_previsions) propose une alternative ciblée sur les publications RTE : dans ce cas, passer `scan_interval` à `86400` et désactiver les anciennes automatisations de mise à jour pour éviter les appels redondants. Tester `homeassistant.update_entity` sur le capteur avant d'utiliser cette alternative ; sur certaines installations, le rechargement Command Line est nécessaire pour forcer un calcul manuel.

Éviter les rafraîchissements en boucle : une interrogation multi-zones Open-Meteo peut être comptabilisée comme plusieurs appels. Le service gratuit ne garantit pas sa disponibilité.

### 4. Installer la carte

[Affichage_Lovelace](examples/Affichage_Lovelace) contient une **vue Sections complète**. Dans l’éditeur de configuration brute du tableau de bord, ajouter cet objet comme nouvelle entrée sous `views:` en l’indentant. Vérifier que le chemin `tempo` est libre. L’exemple définit une sous-vue et le thème `amoled`. Pour l’afficher dans la barre des vues ou utiliser un autre thème, ajuster ces propriétés dans votre tableau de bord. Les 18 capteurs de probabilités et le capteur principal alimentent la vue.

### 5. Vérifier le premier calcul

Outils de développement → Modèle :

```jinja
{{ states.sensor.tempo_prevision_simple.attributes | to_json(pretty_print=True) }}
```

Vérifier `version: 2.2.0`, `generated_at`, `diagnostics.warnings`, `diagnostics.matrices_loaded` pour PP, `diagnostics.white_matrices_loaded` pour les blancs et les probabilités des six jours. L'état `ok` signifie qu'aucune erreur fatale n'a été renvoyée, **pas** que toutes les données sont disponibles. Une probabilité `null` doit rester indisponible, et non être transformée en 0 %.

## Documentation

- [Fonctionnement du moteur V2](docs/fonctionnement.md) : Bellman, stocks, modèle météo, blancs et limites.
- [Format de sortie JSON](docs/sortie_json.md) : champs, unités, valeurs et qualité des données.
- [Migration vers la V2.2 et installation des matrices](docs/migration_v2.md) : changements de configuration et contrôles.
- [Historique de version](CHANGELOG.md).

## Sources

- RTE : [méthode de sélection PP, note du 18 novembre 2026](https://www.services-rte.com/files/live/sites/services-rte/files/methode_selection_jourspp_2026-11-18.pdf), [paramètres et seuils PP](https://www.services-rte.com/fr/visualisez-les-donnees-publiees-par-rte/parametres-et-acteurs), [signaux PP](https://www.services-rte.com/fr/visualisez-les-donnees-publiees-par-rte/signaux-pp.html), [calendrier Tempo](https://www.services-rte.com/fr/visualisez-les-donnees-publiees-par-rte/calendrier-des-offres-de-fourniture-de-type-tempo.html).
- [Méthode de sélection des jours Tempo, note RTE du 18 novembre 2026](https://www.services-rte.com/files/live/sites/services-rte/files/methode_selection_couleurtempo_2026-11-18.pdf).
- [DATA RTE](https://data.rte-france.com/) : documentation des quatre API ; [éCO2mix](https://www.rte-france.com/donnees-publications/eco2mix-donnees-temps-reel/synthese-donnees) pour les observations.
- [Open-Meteo](https://open-meteo.com/) : données météo ; [documentation Forecast](https://open-meteo.com/en/docs).
- SDES : [éolien T3 2026](https://www.statistiques.developpement-durable.gouv.fr/tableau-de-bord-eolien-troisieme-trimestre-2026), [photovoltaïque T3 2026](https://www.statistiques.developpement-durable.gouv.fr/tableau-de-bord-solaire-photovoltaique-troisieme-trimestre-2026). Les poids géographiques du modèle sont des approximations, pas un inventaire officiel des parcs.

## Limites et perspectives

La V2.2 a été validée sur une installation Home Assistant. Les performances hors échantillon et la calibration des probabilités restent à mesurer. Une API indisponible, une matrice absente ou une fenêtre de consommation résiduelle incomplète peuvent laisser des probabilités indisponibles. Le moteur fonctionne sans cache persistant.

À terme : sauvegarde des prévisions, comparaison aux productions observées, calibration par horizon (Brier score, courbes de fiabilité), gestion plus robuste des indisponibilités et éventuellement installation simplifiée via HACS si la stabilité le permet.

Ce projet est indépendant de RTE et d'EDF, développé par passion pour la domotique. Les choix fonctionnels sont personnels ; le développement du code a bénéficié de l'assistance d'outils d'IA. Il est partagé sans garantie, dans un esprit non commercial, afin que chacun puisse l'essayer, l'étudier et l'améliorer. Pour les usages sensibles au prix, toujours donner la priorité à la couleur officielle.

## Retours et soutien

Les retours d'expérience, suggestions et résultats de tests sont les bienvenus via les [issues GitHub](https://github.com/stef72cam/Meteo_Tempo_HA/issues). Préciser la version, l'heure du calcul, l'horizon, les diagnostics et la couleur observée, sans identifiants personnels.

Et si vous souhaitez soutenir le projet, un merci fait toujours plaisir ! [Offrir un café](https://paypal.me/Stef72cam).
