# Biomasse et appétence de fourrages

> **Besoin** : Quelles espèces fourragères produisent le plus de biomasse, et lesquelles sont les plus consommées par les animaux lors d'un test d'appétence ?  
> **Décision éclairée** : Orienter le choix des espèces fourragères à promouvoir selon le double critère rendement / appétence.

| | |
|---|---|
| **Domaine** | agronomie, nutrition animale, biostatistique |
| **Échantillon** | 4 espèces de plantes fourragères de couverture + 5 variétés d'une légumineuse fourragère ; 3 quadrats par variété ; 3 essais cafétéria de 10 min chez des ovins |
| **Outils** | R (tidyverse, lme4, lmerTest, emmeans) |
| **Méthodes clés** | Descriptif (moyenne, écart-type, CV, MS), modèles mixtes, test de Friedman, post-hoc appariés |

## Données

Biomasse fraîche/sèche (PCF) et sèche (légumineuse fourragère), plus trois essais de palatabilité en cafétéria simultanée (10 minutes) avec mesures répétées. Données confidentielles non publiées.

## Démarche statistique

1. Statistiques descriptives de biomasse par variété (moyenne, écart-type, CV, MS).
2. Pas d'inférence sur la biomasse : 3 quadrats = sous-échantillons d'une même parcelle (pseudo-réplication).
3. Indice de palatabilité (consommé/offert) et rang de préférence.
4. Friedman + post-hoc appariés, modèles mixtes (variété, jour, sexe ; aléatoire animal/bloc), Kenward-Roger.

## Résultats

- Biomasse fraîche PCF : ≈ 6,4 à 12,5 t/ha ; biomasse sèche resserrée (≈ 2,4 à 4,4 t/ha) selon la MS.
- Légumineuse fourragère (sec) : 3 variétés ≈ 2,6–3,2 t/ha, 2 plus faibles ≈ 0,6–1,2 t/ha.
- Palatabilité : une espèce domine en PCF frais/sec ; en foin de légumineuse, 4 variétés proches et 1 significativement moins appétée.
- Effet jour significatif ; effet sexe non significatif (exploratoire).

## Limites

- Pseudo-réplication biomasse (une parcelle par variété).
- Faible effectif animal et données manquantes non imputées.
- Restitution anonymisée.

## Interprétation

Le rendement ne se confond pas avec l'appétence : la recommandation fourragère doit croiser biomasse, matière sèche et palatabilité, avec une inférence prudente.
