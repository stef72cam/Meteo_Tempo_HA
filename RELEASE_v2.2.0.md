# V2.2.0 — Seuils officiels RTE pour les trois couleurs Tempo

### 🔴 Rouge, blanc et bleu

- Les jours rouges restent estimés à partir de la pointe résiduelle et des matrices PP Bellman J-1/J-2.
- Les jours blancs s’appuient désormais sur les seuils officiels RTE et la moyenne résiduelle de 06 h à 06 h. Le bleu reçoit la probabilité résiduelle, selon les contraintes du calendrier et des stocks.
- Les stocks rouges et blancs évoluent dans chaque scénario. L’ancien modèle empirique fondé sur l’indice Z est retiré.

### 🌦️ Prévisions et Home Assistant

Le modèle météo ENR reste disponible en complément des données RTE. La vue Lovelace épurée affiche l’horodatage des signaux PP, une jauge orange pour la pointe et les seuils rouges, et une jauge cyan pour la moyenne Tempo et les seuils blancs.

### ⚠️ Migration

Installer le CSV des seuils blancs à côté du script et des deux matrices PP. Le [guide de migration](https://github.com/stef72cam/Meteo_Tempo_HA/blob/main/docs/migration_v2.md) explique où récupérer le classeur officiel RTE et comment l’exporter au format attendu.

La V2.2.0 a été validée sur une installation Home Assistant. Les probabilités restent indicatives et la couleur Tempo publiée reste la référence tarifaire.
