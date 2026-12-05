# Migration vers la V2.2.0

[Retour au README](../README.md)

Sauvegarder le script, les blocs Tempo de Home Assistant, la vue et les automatisations. Depuis la V2.1, conserver les souscriptions aux quatre API et les deux matrices PP de la période. Depuis la V1, ajouter **Signal V2** à l’application DATA RTE en plus de **Consumption**, **Generation Forecast** et **Tempo Like Supply Contract**, puis installer les matrices PP J-1 et J-2 indiquées dans le README.

## Installer la matrice des seuils blancs

1. Dans le [calendrier Tempo du Portail Services RTE](https://www.services-rte.com/fr/visualisez-les-donnees-publiees-par-rte/calendrier-des-offres-de-fourniture-de-type-tempo.html), télécharger le classeur de la période sous « Période 2026-2027 ». Le classeur 2026–2027 s’appelle `tableauseuils_tempoblanc_2627.xlsx`.
2. Exporter sur votre ordinateur l’onglet `TableauSeuilsBlanc` en CSV UTF-8 séparé par des points-virgules. Garder les en-têtes `date` et `stock_1` à `stock_65` dans l’ordre du classeur, les dates au format `AAAA-MM-JJ`, les seuils en MW avec un point comme séparateur décimal si nécessaire et les libellés `Impossible` et `Vidage` tels quels. L’onglet des coefficients reste dans le classeur.
3. Enregistrer sous `tableauseuils_tempoblanc_2627.csv` et copier le fichier dans `/config`, à côté du Python. En septembre, refaire l’opération avec le classeur de la nouvelle année Tempo et son suffixe, par exemple `2728`.

Pour automatiser l’export sur votre ordinateur, installer `openpyxl` dans un environnement Python local, puis exécuter ce bloc depuis le dossier du classeur. Il écrit le CSV à côté du fichier téléchargé. Le moteur Home Assistant lit directement le CSV et ne nécessite aucune bibliothèque tierce.

```bash
python3 - tableauseuils_tempoblanc_2627.xlsx <<'PY'
import csv
import sys
from pathlib import Path
from openpyxl import load_workbook

source = Path(sys.argv[1])
workbook = load_workbook(source, read_only=True, data_only=True)
sheet = workbook["TableauSeuilsBlanc"]
rows = iter(sheet.values)
with source.with_suffix(".csv").open("w", encoding="utf-8", newline="") as output:
    writer = csv.writer(output, delimiter=";")
    writer.writerow(next(rows))
    for day, *thresholds in rows:
        writer.writerow((day.strftime("%Y-%m-%d"), *thresholds))
workbook.close()
PY
```

Source des données de seuils et du classeur : RTE, Portail Services. Les fichiers sont à récupérer à la source pour chaque période. Le dépôt renvoie aux fichiers officiels et documente leur conversion locale. [CGU RTE, article 9](https://www.services-rte.com/fr/conditions-generales-d-utilisation.html).

## Mettre à jour Home Assistant

1. Copier le Python V2.2.0 dans `/config` et reporter les identifiants OAuth en local ou conserver les variables d’environnement déjà configurées.
2. Comparer les blocs de [configuration.yaml](../examples/configuration.yaml) aux définitions en place. Depuis la V2.1, les quatre arguments, les attributs du capteur principal et les 18 capteurs de probabilité gardent le même contrat. Les références aux capteurs HA doivent correspondre à votre installation.
3. Adapter les automatisations qui utilisent `z`, `z_raw`, `meteo_bias` ou l’ancien bonus blanc. Ces champs de compatibilité valent désormais `null`.
4. Ajouter [Affichage_Lovelace](../examples/Affichage_Lovelace) comme vue Sections sous `views:` dans la configuration brute du tableau de bord. Conserver un seul mode d’actualisation.
5. Valider et recharger Command Line et les entités de modèle. Contrôler `version`, `generated_at`, `diagnostics.matrices_loaded` et `diagnostics.white_matrices_loaded`. Le code `2627` apparaît dans cette dernière liste dès qu’une branche requiert la matrice blanche et que son chargement réussit.

## Contrôles et dépannage

| Symptôme | Contrôle |
|---|---|
| État `error` ou stocks invalides | Vérifier les trois capteurs de stock et le message `error`. Pour HTTP 401/403, vérifier les identifiants OAuth et les souscriptions. |
| Avertissement `Matrice blanc 2627` | Vérifier le nom, le chemin, le séparateur, les 65 colonnes de stock et la présence de toutes les dates de l’année Tempo. |
| Rouge disponible, blanc/bleu indisponibles | Consulter `diagnostics.warnings` et `data_quality.white_net_source`. Vérifier le CSV et la couverture de 06 h à 06 h. |
| Une jauge est absente | Vérifier la présence d’une mesure et d’un seuil fini strictement positif. Les couleurs officielles peuvent masquer les jauges. |
| Les barres restent indisponibles | Vérifier les entités de probabilité et les extensions HACS `bar-card` et `button-card`. Les valeurs `null` restent indisponibles. |

Pour revenir à la V2.1, restaurer ensemble le script, la vue et les dépendances HA de [la release v2.1.0](https://github.com/stef72cam/Meteo_Tempo_HA/releases/tag/v2.1.0).
