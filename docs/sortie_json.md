# Format de sortie JSON — V2.2.0

[Retour au README](../README.md) · [Fonctionnement](fonctionnement.md)

Le programme écrit un objet JSON sur stdout. Home Assistant expose les blocs `J+1` à `J+6` comme attributs de `sensor.tempo_prevision_simple`. [L’exemple simulé V2.2.0](../examples/sortie_json_v2.2.0.json) montre les champs calculés, les couleurs connues et les scénarios de stock.

## Métadonnées globales

| Champ | Type | Description |
|---|---|---|
| `generated_at` | string ISO 8601 | Heure de référence du calcul, avec fuseau Paris. |
| `version` | string | `2.2.0` pour cette version. |
| `J+1` … `J+6` | object ou null | Journées à venir ; null en cas d'erreur fatale. |
| `diagnostics` | object | Diagnostics globaux (peut être absent en cas d'erreur fatale). |
| `error` | string ou null | Erreur fatale ; null ne garantit pas la complétude de la prévision. |

`friendly_name` est ajouté par Home Assistant, pas par le Python.

## Couleur et probabilités

| Champ | Type | Description |
|---|---|---|
| `date` | string | Date cible `YYYY-MM-DD`. |
| `couleur` | string | `bleu`, `blanc`, `rouge` ou `inconnue`. Couleur favorite, sauf annonce officielle. |
| `modele` | string | `modele_interne`, `override_RTE`, `PP_OFFICIAL` ou `PP_MATRIX_CONSTRAINT`. |
| `p_bleu`, `p_blanc`, `p_rouge` | number 0–1 ou null | Probabilités indicatives. Somme 1 lorsque le triplet est complet. Si une partie est indisponible, le rouge peut néanmoins rester renseigné. |
| `confidence_score` | integer 1–5 ou null | Indice heuristique, pas une précision mesurée. |
| `confidence_label` | string | Très faible, Faible, Moyenne, Forte, Très forte, Indisponible. |
| `confidence_comment` | string | Commentaire du moteur : couleur publiée, données insuffisantes ou probabilités non calibrées. La carte produit ses propres commentaires complémentaires. |

`override_RTE` désigne une couleur officielle issue du calendrier ou de l'argument HA accepté par le moteur ; `PP_OFFICIAL` un signal PP/non-PP connu et non traité comme tardif ; `PP_MATRIX_CONSTRAINT` une contrainte déterministe rouge/non-rouge de la matrice. Seule la couleur officielle Tempo constitue la référence finale pour le tarif.

Les nombres sont des fractions : `0.481` correspond à 48,1 %. Les capteurs de l'exemple multiplient par 100. Ne jamais substituer 0 à null : 0 signifie une probabilité nulle selon le modèle, null signifie non calculée. En cas d'absence, ne pas en déduire qu'une consommation coûteuse est sans risque.

## Données énergétiques (MW)

| Champ | Type | Description |
|---|---|---|
| `c_mw` | number/null | Consommation moyenne sur la journée civile. |
| `gen_mw` | number/null | Production ENR moyenne sur la journée civile. |
| `gen_source` | string | Origine du profil de production. |
| `c_net_mw` | number/null | Moyenne horaire de consommation résiduelle de la journée civile. |
| `c_net_tempo_mw` | number/null | Moyenne sur la fenêtre 06h–06h ; peut être null même si la moyenne civile existe. |
| `pp_peak_mw` | number/null | Maximum horaire de consommation résiduelle sur la journée civile. Ce n'est pas la moyenne nette ni une pointe brute moins une production moyenne. |

`gen_source` :

- `RTE` : profil national intégralement fourni par RTE.
- `estime_meteo_ENR` : profil complété grâce à Open-Meteo, éventuellement mêlé à des heures ou composantes RTE.
- `estime_profil_horaire_ENR` : complété par des profils nationaux RTE antérieurs.
- `estime_mixte_ENR` : météo et extrapolation de profils, avec données RTE si disponibles.
- `missing` : profil incomplet ; la production moyenne ou la pointe peuvent être indisponibles.

## PP et matrices Bellman

| Champ | Type | Description |
|---|---|---|
| `pp_status` | string | `PP`, `NON_PP`, `PENDING` (pas de signal connu), `UNAVAILABLE` (signal non accessible). |
| `pp_updated_at` | string ISO 8601/null | Dernière mise à jour du signal selon RTE, en heure de Paris. |
| `pp_signal_official` | boolean/null | Valeur du dernier signal disponible, true pour PP, false pour NON_PP. |
| `tempo_official` | string/null | Couleur Tempo publiée ou issue de l’argument HA accepté par le moteur. |
| `pp_source` | string | Source du stock initial PP : `PP_history`, `Tempo_proxy`, `outside_PP_season`. |
| `pp_probability` | number/null | Probabilité agrégée du signal PP ; peut différer du rouge Tempo, notamment si un PP tardif est possible. |
| `pp_thresholds` | array | Scénarios de seuils avant affectation de la journée. |
| `pp_early_probability_indicative` | number/null | Indicateur de franchissement J-2 à l'horizon J+2 si calculable. N'est pas à ajouter à `p_rouge`. |
| `pp_reason` | string | Motif dominant pondéré parmi les scénarios. |
| `pp_stock_expected_after` | number/null | Espérance du nombre cumulé de PP consommés après cette journée. |

Chaque entrée de `pp_thresholds` contient :

| Champ | Description |
|---|---|
| `pp_used` | Nombre de PP consommés avant le jour. |
| `weight` | Masse probabiliste du scénario, arrondie à six décimales. Plusieurs entrées peuvent avoir le même `pp_used` et le même seuil. |
| `threshold_j1_mw`, `threshold_j2_mw` | Nombre positif en MW, `0` (tirage forcé), chaîne `"Infinity"` (interdit) ou `null` (inconnu). |
| `reason` | Motif du scénario : par exemple `BELLMAN_CALCULATED_THRESHOLD`, `CALENDAR_BLOCK`, `MONTHLY_CAP`, `RESERVED_PP_CAP`, `MATRIX_MISSING`, `PP_OFFICIAL`, `TEMPO_RED_PP_PROXY`, `TEMPO_NON_RED_PP_PROXY`, ou motif de blocage/forçage du CSV. |
| `crosses_j1`, `crosses_j2` | Boolean ou null ; comparaison stricte de la pointe et du seuil, avant les éventuels overrides. |

La jauge orange affiche la pointe PP et les seuils J-1 strictement positifs et finis. Elle est masquée notamment lorsqu’un signal PP/non-PP ou une couleur Tempo est déjà connu. Les traits indiquent des valeurs de puissance en GW.

## Stocks

| Champ | Description |
|---|---|
| `red_remaining`, `white_remaining`, `blue_remaining` | Compteurs entiers de présentation après le jour, décrémentés selon les couleurs favorites. |
| `expected_remaining` | Objet `rouge`, `blanc`, `bleu` : espérances des stocks après le jour, non nécessairement entières. |
| `stock_uncertain` | Boolean : une prévision antérieure a nécessité une propagation avec données manquantes ; false ne signifie pas que le stock futur est certain. |

## Seuils blancs et météo thermique

| Champ | Description |
|---|---|
| `white_model` | `RTE_MATRIX` dans cette version. |
| `white_thresholds` | Scénarios de seuils blancs conditionnels aux branches non rouges. Tableau vide notamment pour une couleur officielle ou un rouge certain. |
| `white_probability_conditional` | Probabilité blanche conditionnelle à l’absence de rouge, si calculable. |
| `T_nat`, `T_norm`, `delta_T` | Température nationale estimée, normale et écart en °C, si disponibles. |
| `z`, `z_raw`, `z_source`, `meteo_bias`, `white_bellman_bonus`, `white_bellman_bonus_conditional`, `red_deadline_pressure` | Champs hérités toujours à `null`. |
| `z_debug` | Facultatif avec `ENABLE_DEBUG=True`. Contient `states`, le nombre d’états après propagation. |

| Champ de `white_thresholds[]` | Description |
|---|---|
| `stock_red_white` | Somme des stocks rouges et blancs avant la journée. |
| `threshold_mw` | Puissance en MW, `0` pour une branche forcée, `"Infinity"` pour une branche interdite ou `null` si inconnue. |
| `reason` | `WHITE_RTE_THRESHOLD`, `WHITE_IMPOSSIBLE`, `WHITE_VIDAGE`, `WHITE_SUNDAY`, `WHITE_QUOTA_EXHAUSTED`, `WHITE_BLUE_STOCK_EXHAUSTED`, `WHITE_STOCK_INVALID` ou `WHITE_MATRIX_MISSING`. |
| `weight` | Poids du scénario rapporté à la masse non rouge. |
| `p_white_conditional` | Probabilité blanche dans le scénario non rouge, entre 0 et 1 ou `null`. |

La jauge cyan utilise `c_net_tempo_mw` et les seuils blancs strictement positifs et finis. Elle exige une moyenne 06h–06h disponible.

## Qualité des données

`data_quality` est présent dans chaque bloc journalier :

| Champ | Description |
|---|---|
| `gen_profile_dates` | Dates des profils RTE utilisés en secours. |
| `gen_rte_hours` | Nombre d'heures disposant d'une production nationale complète issue de RTE. |
| `gen_weather_hours` | Heures complétées par le modèle météo. |
| `gen_persistence_hours` | Heures complétées par profil historique RTE. |
| `gen_component_sources` | Objet par filière (`WIND_ONSHORE`, `WIND_OFFSHORE`, `SOLAR`, ou format hérité `WIND`) avec compteurs `RTE` et `meteo`. |
| `hours` | Heures de consommation disponibles. |
| `matched_hours` | Heures résiduelles retenues pour le calcul civil ; 0 si le profil civil est incomplet. |
| `expected_hours` | Heures attendues sur la journée civile (23, 24 ou 25). |
| `tempo_hours`, `tempo_expected_hours` | Heures disponibles/attendues pour la fenêtre 06h–06h. |
| `white_net_source` | `06h-06h` ou `missing`. |
| `probabilities_calibrated` | false dans cette version. |
| `notes` | Liste des avertissements propres à la journée. |

## Diagnostics globaux

`diagnostics.warnings` est une liste de messages (timeouts, matrices invalides, stocks incohérents, etc.). `matrices_loaded` liste les matrices valides chargées, par exemple `2627_j1`, `2627_j2` ; en dehors de la saison PP, cette liste peut être vide. `white_matrices_loaded` liste les saisons blanches valides chargées, par exemple `2627`. Les deux listes peuvent être vides lorsque les contraintes ou annonces suffisent sans lire les fichiers. `probabilities_calibrated` est false. `enr_model` décrit l'activation, les nombres de points terrestres et maritimes, `capacity_mw`, `weather_hours_by_component` (couverture totale de la requête météo, pas seulement six jours) et `calibrated` (false).

`tempo_stock_source` indique `Tempo_history`, `HA_end_today`, `HA_tomorrow_already_planned`, `HA_today_included` ou `HA_unverified`. `tempo_stock_at_end_today` contient les trois stocks réconciliés avant le lendemain.

## Exemple Home Assistant

```jinja
{% set j = state_attr('sensor.tempo_prevision_simple', 'J+3') %}
{% if j is mapping and j.get('p_rouge') is number %}
  {{ (100 * j.get('p_rouge')) | round(1) }} %
{% else %}
  Indisponible
{% endif %}
```

Pour un automatisme sensible aux tarifs, vérifier aussi la date cible, la fraîcheur de `generated_at` et la disponibilité de la couleur officielle. Une sortie partielle ou ancienne ne doit pas être traitée comme un signal de sécurité.
