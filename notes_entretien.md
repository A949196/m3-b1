# Notes d'entretien — Sébastien Marchand (Acerox)

**Date** : `30/06/2026` — **Durée** : 30 min — **Présents** : Sébastien Marchand (chef de projet industrialisation Acerox) + `Tom` (FastIA)

---

## 1. Besoin métier

**Dit** : « La ligne 3 de notre site de Roubaix fait environ trois fois plus de non-conformités que nos autres lignes, et ça dure. On veut passer d'une logique réactive à une logique préventive : anticiper pour programmer la maintenance avant. Ce n'est pas réglementaire. Ce que je veux, c'est réduire les non-conformités sur Roubaix L3. »
 
**Interprété** : Le besoin réel est de réduire les non-conformités sur une ligne précise et identifiée (Roubaix L3), via un passage à la maintenance prédictive. Le périmètre est restreint à une seule ligne.

## 2. Sources et formats

**Dit** : « On a trois sources que j'aimerais qu'on exploite mieux : les capteurs sur les lignes, ça sort des fichiers CSV avec des mesures en continu — température, vibration, débit ; notre ERP, qui produit un export JSON une fois par jour, c'est un vieux système, il n'y a pas d'API pour s'y brancher directement ; et les logs machines, du texte brut — je vous avoue que moi, je ne les ouvre jamais. Sur un dictionnaire de données ou un modèle de données clairement défini pour l'ERP : franchement, je ne sais pas s'il en existe un. Il faudrait voir ça avec mon équipe IT, à Lyon. »
 
**Interprété** : Trois sources hétérogènes en termes de format, fréquence et maîtrise interne. Les capteurs sont la source la plus structurée et la plus fraîche (continu). L'ERP est la source la plus risquée à manipuler : batch quotidien, ancien système sans API, absence confirmée de dictionnaire de données. Les logs sont la source la moins exploitée et la moins documentée — potentiellement riche, mais nécessitant un effort de parsing spécifique. L'absence de dictionnaire ERP est un point bloquant à lever avec l'IT avant toute ingestion.

## 3. Volumétrie et fréquence

**Dit** : Le point n'a pas été abordé. Aucune donnée chiffrée sur la profondeur d'historique disponible, ni sur le nombre de non-conformités enregistrées par période.
 
**Interprété** : Sans connaître le volume d'événements de défauts sur Roubaix L3 (notamment le nombre de cas positifs dans l'historique), il est impossible d'évaluer si les données sont suffisantes pour réentraîner ou enrichir le modèle. Le déséquilibre de classes est un risque probable, à confirmer.

## 4. Contraintes (RGPD, sécurité, propriété)

**Dit** : « Toutes ces données sont 100 % internes à Acerox — pas de tiers, rien d'externe. Tout reste sur notre réseau interne. Sur le RGPD : oui, il y a un point. Dans l'export ERP, il y a un identifiant ouvrier, qui dit quel opérateur était sur la ligne. Si vous pouvez le pseudonymiser ou le retirer, je préfère qu'on parte là-dessus. »
 
**Interprété** : La propriété des données est claire (100% interne). Le risque RGPD principal est identifié et reconnu par Sébastien lui-même : le champ `ouvrier_id` dans l'export ERP permet d'identifier l'opérateur affecté à une ligne à un instant donné. Le DPO n'a pas encore été consulté — la pseudonymisation de `ouvrier_id` doit être posée comme prérequis avant toute ingestion.

## 5. Critères de succès

**Dit** : « Rater un défaut est bien plus préjudiciable qu'une fausse alerte. Une non-conformité qui part — entre le rebut, la reprise et l'impact client — ça nous coûte autour de 12 000 €. Une fausse alerte, c'est une inspection en plus, du temps perdu, mais pas grand-chose en comparaison. Donc si vous devez arbitrer, je préfère qu'on rate le moins de défauts possible, quitte à avoir quelques alertes en trop. Ceci dit, faut pas non plus crouler sous les fausses alertes, sinon mes équipes ne feront plus confiance au système. Concrètement, je saurai qu'on a réussi si on réduit de 20 % les non-conformités sur Roubaix L3, sur les 3 prochains mois. »
 
**Interprété** : L'arbitrage métier est explicite : maximiser le rappel au détriment de la précision si nécessaire, avec une limite sur les fausses alertes pour préserver l'adoption terrain. Il faut optimiser le seuil de décision du modèle en faveur du rappel, et surveiller le taux de fausses alertes comme indicateur secondaire d'acceptabilité.
 
---

## Questions restées sans réponse

- **Volumétrie et historique** : sur quelle période portent les fichiers fournis, et combien de cas de non-conformités sont enregistrés sur Roubaix L3 ?
- **Dictionnaire de données ERP** : existe-t-il une documentation des champs de l'export JSON ?
- **Diagnostic du modèle existant** : quels sont les taux actuels de faux négatifs et faux positifs sur le modèle en production ? 

## Mes impressions à chaud (10 min après)

Sébastien est un interlocuteur honnête : il renvoie vers les bonnes personnes (IT, DPO, équipe data) sans essayer de répondre à la place. Il y a des angles morts importants sur la volumétrie et le diagnostic du modèle existant, deux points à cadrer. Le périmètre est bien délimité (Roubaix L3 uniquement) et le critère de succès est chiffré (-20 % en 3 mois). Le risque RGPD sur `ouvrier_id` est identifié, ce qui facilite la discussion — la pseudonymisation reste un prérequis bloquant avant toute mise en production. L'absence de dictionnaire ERP et la non-consultation des logs machines doivent être explorés.

---

*Notes d'entretien produites par <Tom>, <30/06/2026>.*
