# 🔗 API des Actions (Actions Configurables)

L'API des Actions est le moteur central qui rend OceanDepth modulaire. Elle permet de définir des comportements complexes pour les [Armes](.../Inventaire-&-Équipement), les [Compétences](.../Compétences), les Consommables et les Bibelots directement dans les fichiers `.conf`, sans avoir à recompiler le code.

Toute la logique d'exécution est gérée par `actions.c`.

## 1. Syntaxe et Structure

### Chaîne d'Actions

Dans les fichiers de configuration, plusieurs actions peuvent être définies pour un seul objet (arme, compétence, etc.) en les séparant par un point-virgule (`;`).

**Exemple (`bestiaire/competences.conf`) :**
```
actions=DEGATS_SCALES:attaque:120;APPLIQUER_EFFET:SAIGNEMENT:3:50
```

*Cette compétence inflige 120% des dégâts d'attaque, PUIS tente d'appliquer l'effet SAIGNEMENT pour 3 tours avec 50% de chance*.

### Structure d'une Action

Chaque action individuelle suit le format : `TYPE:param1:param2:param3...`
* **TYPE** : Le type d'action (ex: `DEGATS_FIXES`).
* **param...** : Les arguments nécessaires pour cette action.

Le parsing est géré par `parseActions` dans `actions.c`.

## 2. Liste des Actions Implémentées

### 2.1. Actions de Dégâts

Ces actions sont affectées par la défense de la cible et les modificateurs d'effets (comme `BENEDICTION_OCEAN`).

| Type | Syntaxe et Paramètres | Description |
| :--- | :--- | :--- |
| `DEGAT_DEFAUT` | `DEGAT_DEFAUT` | Dégâts standards basés sur `attaque_min` et `attaque_max` du lanceur. |
| `DEGATS_FIXES` | `DEGATS_FIXES:<montant>` | Inflige un montant de dégâts fixe (avant calcul de la défense). |
| `DEGATS_SCALES` | `DEGATS_SCALES:<stat>:<multiplicateur_pc>` | Inflige des dégâts basés sur une stat du lanceur, multipliée par un pourcentage. Stats valides : `attaque`, `pv_max`, `pv`, `defense`. |
| `DEGATS_PERFORANTS` | `DEGATS_PERFORANTS:<multiplicateur_pc>:<valeur_perforation>` | Inflige des dégâts (scalés ou non) en ignorant une `valeur_perforation` fixe de la défense de la cible. |

### 2.2. Actions de Modification de Statistique

| Type | Syntaxe et Paramètres | Description |
| :--- | :--- | :--- |
| `MODIFIER_STAT` | `MODIFIER_STAT:<stat>:<valeur>` | Modifie une statistique de la cible. Une valeur négative la réduit. **Stats valides** : `pv`, `pv_max`, `oxygene`, `oxygene_max`, `fatigue`, `fatigue_max`, `attaque_max`, `attaque_min`, `defense`, `vitesse`. |

### 2.3. Actions d'Effet et d'Immunité

| Type | Syntaxe et Paramètres | Description |
| :--- | :--- | :--- |
| `APPLIQUER_EFFET` | `APPLIQUER_EFFET:<nom_effet>:<duree_tours>:<chance_pc>` | Tente d'appliquer un [effet de statut](.../Effets-de-Statut) à la cible. Échoue si la cible est immunisée. |
| `RETIRER_EFFET` | `RETIRER_EFFET:<nom_effet>` | Retire un effet de statut spécifique de la cible. Utilisé par l'Antidote. |
| `AJOUTER_IMMUNITE_EFFET` | `AJOUTER_IMMUNITE_EFFET:<nom_effet>` | Ajoute une immunité à un effet pour la cible. Retire également l'effet s'il est déjà actif. C'est la mécanique principale des Bibelots. |

## 3. Mécanique Spéciale : L'Inversion d'Action (`REVERSE`)

Une fonctionnalité technique clé de l'API est le `ActionReverseType` (défini dans `global.h`).

La fonction `executerAction` peut être appelée avec le mode `REVERSE`. Cela est essentiel pour les **Bibelots** (équipements passifs).

* Lorsque `ajouterBibelot` est appelé, il exécute les actions en mode `NO_REVERSE` (normal).
* Lorsque `supprimerBibelot` est appelé, il exécute les *mêmes* actions en mode `REVERSE` pour annuler leurs effets.

### Comportement en Mode `REVERSE`

* **`MODIFIER_STAT`** : La valeur est inversée.
    * `MODIFIER_STAT:defense:5` devient `MODIFIER_STAT:defense:-5`.
* **`AJOUTER_IMMUNITE_EFFET`** : L'immunité est retirée.
    * `AJOUTER_IMMUNITE_EFFET:POISON` appelle `retirerEffetImmunise(..., POISON)`.
* Les autres actions (comme `DEGATS_FIXES`) ne sont pas affectées par le mode `REVERSE`.