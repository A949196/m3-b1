# Note d'identification des sources — Acerox Métallurgie

> Auteur : `Tom Carpentier` — Date : `30/06/2026`

## 1. Contexte

Acerox Métallurgie est un industriel d'environ 800 salariés opérant sur 3 sites de production (Lyon, Roubaix, Saint-Étienne). L'entreprise dispose déjà d'un modèle de prédiction de défauts qualité en production, qui s'appuie a priori sur les mesures de capteurs de ses lignes de fabrication. Dans le cadre de sa démarche d'industrialisation, Acerox souhaite enrichir ce modèle existant avec de nouvelles sources de données. Cette formulation peut mener à une amélioration de la performance du modèle actuel, une extension de son périmètre (sites, lignes, types de défauts), ou un enrichissement de son usage (interprétabilité, alertes).

## 2. Demande métier reformulée

Ce que Sébastien a demandé : enrichir le modèle de prédiction de défauts qualité existant avec de nouvelles sources de données, sans préciser à ce stade s'il s'agit d'un problème de performance du modèle, d'un périmètre trop restreint, ou d'un besoin d'explicabilité pour les équipes terrain.
 
Ce que je comprends qu'il cherche vraiment : au vu des données explorées, un signal opérationnel ressort indépendamment du discours client — la ligne Roubaix LINE-3 concentre à elle seule 34 % de toutes les erreurs machine remontées sur un mois, loin devant les autres ligne des 3 sites. Le besoin réel derrière « enrichir le modèle » semble être un besoin de localisation et d'explication des défauts sur des lignes spécifiques — en particulier Roubaix LINE-3 — en croisant les données capteurs déjà utilisées avec les logs machine et le contexte de fabrication (ERP), aujourd'hui non exploités par le modèle actuel.

## 3. Inventaire des sources

| Source | Format | Volume | Fréquence | Qualité observée | Risques RGPD | Pertinence métier |
|---|---|---|---|---|---|---|
| `capteurs_iot.csv` | CSV | 51 000 lignes × 7 colonnes, période du 01/04 au 29/04/2026 | Continue, mais densité de mesures inégale selon le site | ~1,5 % de valeurs manquantes sur `vibration_mms` ; ~2,0 % de lignes strictement dupliquées ; valeurs extrêmes à valider (vibration à 0,00) | Faible directement (aucune donnée personnelle) — le `sensor_id` encode toutefois site + ligne, ce qui en fait une clé de jointure indirecte vers les autres sources | **Haute** — alimente directement le modèle de prédiction de défauts existant |
| `erp_export.json` | JSON | 2 000 ordres de fabrication, période du 01/04 au 02/05/2026 | Export/batch | 0 incohérence détectée sur les dates ; 5,5 % de `ouvrier_id` manquants ; aucun ordre enregistré pour le site de Lyon, alors que ce site remonte pourtant des données capteurs | **Moyen** — `ouvrier_id` est un identifiant employé pseudonymisable, avec un risque de ré-identification par croisement site/ligne/temps avec les autres sources | **Haute mais incomplète** — apporte le contexte de fabrication (produit, quantité, statut), mais le trou sur Lyon limite sa couverture |
| `logs_machines.log` | Texte structuré (1 événement par ligne) | 30 000 lignes | Continue | Format 100 % conforme au schéma attendu ; répartition attendue entre niveaux (75 % info, 19 % avertissement, 6 % erreur) ; concentration très marquée des erreurs sur Roubaix ligne 3 (34 % du total) | Faible directement — pas d'identifiant visible, à vérifier pour l'événement de connexion opérateur qui pourrait porter un identifiant dans le fichier complet | **Haute** — corrobore et localise précisément les incidents déjà visibles dans les données capteurs |

## 4. Recommandations

- **Ingérer en priorité** les 3 sources sur le périmètre Roubaix / Saint-Étienne, où elles se recoupent intégralement (capteurs, ERP, logs).
- **Prioriser l'investigation sur Roubaix ligne 3**, qui concentre à elle seule plus d'un tiers des erreurs machine remontées.
- **Écarter Lyon du périmètre de l'enrichissement croisé dans un premier temps** : les données capteurs et logs y sont disponibles, mais l'absence totale de données ERP empêche toute jointure avec le contexte de fabrication sur ce site. 
- **Ne pas ingérer `ouvrier_id` en clair** : le champ doit être pseudonymisé avant toute jointure avec les capteurs ou les logs.
- **Traiter en priorité la qualité des données capteurs** (doublons, valeurs extrêmes) avant toute ingestion dans un pipeline d'entraînement, ces anomalies pouvant fausser un modèle enrichi.

## 5. Points à clarifier avec Sébastien

1. Le besoin d'« enrichissement » vise-t-il en priorité la ligne Roubaix LINE-3, ou porte-t-il sur l'ensemble du périmètre des 3 sites ?
2. Pourquoi le site de Lyon n'apparaît-il dans aucun ordre de fabrication de l'export ERP transmis — absence réelle de suivi ERP sur ce site, système différent non exporté, ou absence lors de l'extraction ?
3. Quel est le processus actuel de rattachement de `ouvrier_id` à l'identité réelle d'un salarié (référentiel RH), et qui y a accès aujourd'hui ?
4. Le fichier de logs complet contient-il un identifiant d'opérateur associé à l'événement de connexion machine, ou uniquement le site et la ligne ?
5. Que s'est-il passé concrètement sur Roubaix LINE-3 pour expliquer une telle concentration d'erreurs (maintenance différée, équipement vieillissant, changement récent de produit fabriqué) ?

## 6. Limites de cette note

- Pas d'analyse statistique fouillée des source.
- Pas d'AIPD juridique formelle : les risques RGPD identifiés ici sont des points d'attention opérationnels.
- La reformulation du besoin métier (section 2) s'appuie sur un signal observé dans les données (concentration d'erreurs à Roubaix LINE-3) et reste une hypothèse de travail.
- Aucun test de croisement effectif entre les 3 sources n'a été réalisé (jointure technique) — seule la faisabilité théorique du croisement a été établie.
- Le diagnostic du modèle existant (type, performance actuelle, métrique suivie) n'a pas pu être documenté ici faute d'information transmise à ce stade.

---

*Note produite par <Tom Carpentier>, <30/06/2026>, dans le cadre du brief M3-B1 ATOS.*
