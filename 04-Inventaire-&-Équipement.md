# 🎒 Inventaire & Équipement

Le plongeur dispose de trois catégories principales d'objets : les Consommables, les Bibelots (équipements passifs) et l'Arsenal (Armes). Tous ces objets sont définis de manière modulaire via des fichiers de configuration (`.conf`) et agissent via l'**[API des Actions](.../API-des-Actions)**.

---

## 1. 🪙 La Monnaie : Les Perles

Les Perles (`perles`) sont la monnaie principale du jeu.

| Caractéristique | Détail |
| :--- | :--- |
| **Acquisition** | Vaincre des créatures, trouver des trésors, ou vaincre des Boss (donnent le double de perles). |
| **Utilisation** | Achat d'objets rares, d'armes, de bibelots ou de consommables auprès du Marchand (`ZONE_MERCHANT`). |
| **Montant** | Les gains sont basés sur le `Palier` (`tier`) actuel (plus la profondeur est grande, plus le gain est élevé). |

---

## 2. 🥐 Consommables (Objets à usage unique)

Les consommables (`liste_consommables`) sont des objets utilisables pour des effets immédiats sur le joueur, principalement pour la survie et la modification de statut.

* **Mécanique** : L'action de l'objet est exécutée via `consommerObjet()`, et sa quantité (`quantite`) est décrémentée. Si la quantité atteint 0, l'objet est retiré de l'inventaire.
* **Utilisation en combat** : Consommer un objet coûte **1 action** de combat.

| Objet (ID) | Rareté | Description / Effet Principal | Actions Appliquées |
| :--- | :--- | :--- | :--- |
| **Réservoir d'Oxygène** (0) | COMMUN (1) | Restaure **+40 Oxygène** (vital si O2 = 0). | `MODIFIER_STAT:oxygene:40` |
| **Kit de Soins** (1) | COMMUN (1) | Restaure **+40 PV**. | `MODIFIER_STAT:pv:40` |
| **Stimulant** (2) | PEU\_COMMUN (2) | Réduit la Fatigue de 3. Peut infliger `SAIGNEMENT`. | `MODIFIER_STAT:fatigue:-3;MODIFIER_STAT:pv:-10;APPLIQUER_EFFET:SAIGNEMENT:3:30` |
| **Antidote** (3) | PEU\_COMMUN (2) | Retire les effets de `POISON` et `SAIGNEMENT`. | `RETIRER_EFFET:POISON;RETIRER_EFFET:SAIGNEMENT` |

---

## 3. 💎 Bibelots (Ornements Passifs)

Les Bibelots (`liste_bibelots`) sont des équipements passifs qui confèrent des bonus permanents ou des immunités tant qu'ils sont possédés.

* **Mécanique d'application** : À l'acquisition (`ajouterBibelot`), l'objet applique immédiatement ses actions au plongeur.
* **Mécanique de désapplication** : Si le Bibelot est retiré (par exemple pour un système de limite), toutes ses actions sont inversées (via `REVERSE` dans `appliquerActionsObjet`). Ceci est crucial pour les modificateurs de stats et les immunités.
* **Effets cumulatifs et progression** : Si le joueur acquiert plusieurs fois le même bibelot, les effets se cumulent. Par exemple, posséder deux **Bagues en Corail** donne **+10 Défense** au total (+5 par bague). Cette mécanique permet d'amplifier les bonus en collectant des doublons, et **c'est ainsi que le joueur évolue** dans le jeu (il n'y a pas de système de niveaux). La progression se fait donc par l'accumulation d'armes, de bibelots et de compétences (grâce à l'exploration). Les immunités ne se cumulent pas (une seule instance suffit pour être immunisé à un effet).

| Bibelot (ID) | Rareté | Effet Passif / Immunité | Actions Appliquées |
| :--- | :--- | :--- | :--- |
| **Bague en Corail** (0) | RARE (3) | **+5 Défense** permanente. | `MODIFIER_STAT:defense:5` |
| **Perle des Abysses** (1) | RARE (3) | **+15 Oxygène Max**. | `MODIFIER_STAT:oxygene_max:15` |
| **Filtre à branchies** (5) | TRÈS\_RARE (4) | Immunité contre l'effet **POISON**. | `AJOUTER_IMMUNITE_EFFET:POISON` |
| **Stabilisateur Gyroscopique** (6) | COMMUN (1) | Immunité contre l'effet **PARALYSIE**. | `AJOUTER_IMMUNITE_EFFET:PARALYSIE` |

---

## 4. ⚔️ Armes (Arsenal)

Le plongeur peut posséder plusieurs armes (Harpons, Tridents) dans son Arsenal (`arsenal`) mais n'en équiper qu'une seule (`arme_equipee`).

### Mécaniques d'Équipement

1.  **Changement de Stats** : L'action d'équiper une arme (`equiperArme`) applique directement son `attaque_min`, `attaque_max` et son `bonus_defense` aux statistiques de base du plongeur.
2.  **Coût en Oxygène** : Chaque attaque avec l'arme consomme le `cout_oxygene` spécifié par cette arme (par défaut 2 O2).
3.  **Actions Spéciales** : Les actions définies dans l'arme sont exécutées *après* le calcul des dégâts de base, permettant d'ajouter des effets (perforation, paralysie, etc.) à la cible.

### Exemples d'Armes

| Arme (ID) | Rareté | ATK Min/Max | Coût O2 | Bonus DEF | Effet Spécial (Action) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Harpon Rouillé** (0) | COMMUN (1) | 8-12 | 2 | 0 | **Aucun** (`DEGAT_DEFAUT` de base). |
| **Trident en Fer** (1) | PEU\_COMMUN (2) | 10-15 | 3 | 2 | **Perforation** (Ignore 15 DEF de la cible). |
| **Harpon Électrique** (2) | RARE (3) | 18-25 | 4 | 0 | **Paralysie** (30% de chance d'appliquer `PARALYSIE` pour 1 tour). |
| **Trident de Titanium** (3) | TRÈS\_RARE (4) | 30-40 | 5 | 4 | **Dégâts Amplifiés** (Dégâts Scalés à 125% de l'Attaque). |

---

## 5. 🎁 Acquisition (Loot)

L'acquisition de butin (`joueurGagne...`) est un processus aléatoire reposant sur la **Rareté** du Palier actuel et sur un **Tirage Pondéré** qui favorise les objets les plus communs.

* La rareté maximale des objets/armes/bibelots que le joueur peut obtenir est déterminée par le niveau du palier (`tier`).
    * **Tier 1-2** : Rareté Max = `COMMUN` ou `PEU_COMMUN`.
    * **Tier 3-4** : Rareté Max = `RARE`.
    * **Tier 5+** : Rareté Max = `TRÈS_RARE` ou `ABÉRANT`.
* Lors d'une découverte (trésor ou victoire de combat), le jeu procède à un tirage au sort parmi les objets dont la rareté est inférieure ou égale au maximum autorisé, en donnant plus de poids aux objets les plus communs (Ex: Rareté 1 a un poids de 100, Rareté 5 a un poids de 14).