# 🧪 Effets de Statut (Buffs & Debuffs)

Les effets de statut sont des modificateurs temporaires (ou permanents) qui affectent le plongeur et les créatures pendant le combat ou l'exploration. Leur logique est gérée par `effets.c` et `effets.h`.

## 1. Mécaniques Principales

* **Application** : Les effets sont appliqués via l'action `APPLIQUER_EFFET`. La fonction `ajouterEffet` gère l'ajout à la `ListeEtat` d'une entité.
* **Durée** : Un effet a une `duree_combat` (en tours). À la fin de chaque tour de combat, `decrementerDureesEtNettoyer` est appelée pour réduire la durée et supprimer les effets expirés.
* **Rafraîchissement** : Si un effet déjà actif est ré-appliqué, sa durée est rafraîchie (la durée la plus longue est conservée).
* **Immunité** : Chaque entité possède une `ListeEffet *effets_immunises`. Si un effet est dans cette liste, `ajouterEffet` échouera. Les Boss, par exemple, sont immunisés à `PACIFICATION`. Les Bibelots accordent des immunités via l'action `AJOUTER_IMMUNITE_EFFET`.

## 2. Liste des Effets Implémentés

Voici les effets de statut actifs dans le jeu, leur code (`enum Effect`) et leur impact mécanique.

### Effets de Dégâts sur la Durée (DoT)

Ces effets s'appliquent au début du tour de l'entité affectée (`appliquerDegatsAvantTour`).

| Code (Effet) | Nom | Impact Mécanique |
| :--- | :--- | :--- |
| `SAIGNEMENT` | Saignement | PV `-= 5%` des PV Max. |
| `POISON` | Poison | PV `-= 5%` des PV Max **ET** Oxygène `-= 5%` de l'Oxygène Max. |
| `ETREINTE` | Étreinte | PV `-= 2%` de (`PV_Max` + `Défense`). (S'ajoute à l'effet de contrôle). |

### Effets de Contrôle (CC)

Ces effets sont vérifiés par `peutAgir` avant le tour d'une entité.

| Code (Effet) | Nom | Impact Mécanique |
| :--- | :--- | :--- |
| `PARALYSIE` | Paralysie | Empêche l'entité d'agir. |
| `ETREINTE` | Étreinte | Empêche l'entité d'agir. (Double effet : DoT + CC). |
| `PACIFICATION` | Pacification | Empêche l'entité d'agir. (N'affecte pas les Boss). |

### Effets de Modification de Stat (Buffs/Debuffs)

| Code (Effet) | Nom | Impact Mécanique |
| :--- | :--- | :--- |
| `DEFENSE_AUGMENTEE` | Défense Augmentée | La Défense de base est multipliée par **1.5** (soit +50%) lors du calcul des dégâts. |
| `PRECISION_REDUITE` | Précision Réduite | Donne **30% de chance** de rater une attaque (`calculerDegatsInfligesEtatsLanceur` retourne 0). |
| `BENEDICTION_OCEAN` | Bénédiction | Dégâts subis **-10%** / Dégâts infligés **+10%**. |
| `MALEDICTION_OCEAN` | Malédiction | Dégâts subis **+10%** / Dégâts infligés **-10%**. |