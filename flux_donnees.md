# Schéma des flux de données — Acerox Métallurgie

## Schéma

```mermaid
flowchart LR
    SRC1[📡 capteurs_iot.csv<br/>CSV<br/>51 000 lignes / 29 j<br/>Continue, densité inégale selon site]
    SRC2[📋 erp_export.json<br/>JSON<br/>2 000 ordres<br/>Export batch — Lyon absent]
    SRC3[📝 logs_machines.log<br/>Texte structuré<br/>30 000 lignes<br/>Continue]
 
    PSEUDO{{Pseudonymisation<br/>ouvrier_id}}
    INGEST[Ingestion<br/>à concevoir en M3-B2]
    BDD[(BDD pivot<br/>SQLite)]
    MODEL[Modèle existant Acerox<br/>prédiction défauts qualité]
 
    SRC1 --> INGEST
    SRC2 --> PSEUDO
    PSEUDO --> INGEST
    SRC3 --> INGEST
    INGEST -->|normalisation + dédup<br/>clé de jointure : site + line_id + fenêtre temporelle| BDD
    BDD -->|consommée par| MODEL
 
    classDef source fill:#e1f5ff,stroke:#0277bd
    classDef tofix fill:#fff4e1,stroke:#c97a00,stroke-dasharray: 5 5
    classDef rgpd fill:#ffe1e1,stroke:#c93030,stroke-dasharray: 3 3
    class SRC1,SRC2,SRC3 source
    class INGEST tofix
    class PSEUDO rgpd
```

## Légende

- **Producteur** : les capteurs IoT (mesures machine en continu) et les logs machine sont produits automatiquement par les lignes de production ; l'ERP est produit par le système de gestion de production d'Acerox.
- **Consommateur final** : le modèle existant de prédiction de défauts qualité, aujourd'hui alimenté (a priori) par les seules données capteurs — il doit être enrichi avec l'ERP et les logs.
- **Contraintes critiques** :
  - **RGPD** : `ouvrier_id` (ERP) doit être pseudonymisé avant toute jointure croisée avec les capteurs/logs, pour éviter une ré-identification indirecte des opérateurs.
  - **Couverture** : l'ERP ne couvre pas le site de Lyon — toute jointure ERP × capteurs/logs est donc limitée à Roubaix et Saint-Étienne.
  - **Qualité** : les capteurs IoT présentent des doublons (~2 %).

## Décisions associées

- Source(s) retenues en priorité : `capteurs_iot.csv` et `logs_machines.log` — disponibles et cohérentes sur les 3 sites, avec un signal métier fort déjà observé (concentration d'erreurs sur Roubaix LINE-3).
- Source(s) écartées : aucune source n'est écartée, mais `erp_export.json` est retenue avec réserve
— son usage croisé est limité à Roubaix/Saint-Étienne tant que l'absence de Lyon n'est pas expliquée, et son champ `ouvrier_id` ne doit jamais être ingéré tel quel (pseudonymisation obligatoire, voir schéma).
- Source bonus (PDF) traitée ? Non.

---

*Schéma produit par <Tom Carpentier>, <30/06/2027>, dans le cadre du brief M3-B1 ATOS.*
