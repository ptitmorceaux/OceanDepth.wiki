# 🎲 Système de Rareté

Le système de rareté est un mécanisme central d'OceanDepth, utilisé pour déterminer la probabilité d'apparition des créatures, des objets, des armes et des bibelots.

Il est basé sur un **tirage pondéré** : chaque niveau de rareté se voit attribuer un "poids". Un poids élevé rend l'objet plus probable à être tiré au sort.

## 1. Niveaux de Rareté

Le jeu définit 5 niveaux de rareté actifs, de `COMMUN` (1) à `ABERANT` (5).

| `rarete=` (ID) | Nommage |
| :--- | :--- |
| 0 | `DESACTIVE` |
| 1 | `COMMUN` |
| 2 | `PEU_COMMUN` |
| 3 | `RARE` |
| 4 | `TRES_RARE` |
| 5 | `ABERANT` |

## 2. Calcul des Poids (Tirage Pondéré)

Pour éviter une répartition linéaire (ex: 50% commun, 10% rare), le projet utilise une **décroissance exponentielle**. Les objets communs sont beaucoup plus fréquents, et la probabilité chute rapidement à mesure que la rareté augmente.

La fonction (`conf.c`) utilise les constantes `RARETE_POIDS_MAX = 100` et `RARETE_EXP = 1.2`.

**Formule :** `Poids = 100 / (niveau_de_rarete ^ 1.2)`

*[Voir sa representation graphique sur desmos.com](https://www.desmos.com/calculator/srums3bofj)*

### Poids et Probabilités Résultantes

Voici les poids calculés par `rareteToPoids(Rarete r)` :

| Rareté (r) | Calcul | Poids (f(r)) | Probabilité (sur 204) |
| :--- | :--- | :--- | :--- |
| 1 (COMMUN) | `100 / (1 ^ 1.2)` | **100** | ~49.0% |
| 2 (PEU_COMMUN) | `100 / (2 ^ 1.2)` | **44** | ~21.6% |
| 3 (RARE) | `100 / (3 ^ 1.2)` | **27** | ~13.2% |
| 4 (TRES_RARE) | `100 / (4 ^ 1.2)` | **19** | ~9.3% |
| 5 (ABERANT) | `100 / (5 ^ 1.2)` | **14** | ~6.9% |
| **Total** | | **204** | **100%** |

*(Note : Les probabilités sont une approximation si tous les niveaux de rareté sont en compétition. Le jeu filtre souvent les tirages par rareté maximale.)*

## 3. Application en Jeu

Ce système de poids est utilisé à plusieurs endroits clés :

* **Loot de Trésor et de Monstre** : Les fonctions comme `joueurGagneConsommableViaRareteMax` (`joueur.c`) ou `getRandomObjectIdWithRareteMax` (`objets.c`) effectuent un tirage pondéré sur tous les objets dont la rareté est **inférieure ou égale** à la `rarete_max` autorisée (souvent basée sur le palier).
* **Génération de Créatures** : `generateCreatureInBestiary` (`creatures.c`) utilise ce même tirage pondéré pour sélectionner les créatures à ajouter dans un combat, favorisant les Requins et Méduses (COMMUN) par rapport aux Calmards Géants (RARE).