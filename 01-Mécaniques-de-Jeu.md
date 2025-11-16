# ⚙️ Mécaniques de Jeu

Cette page décrit les règles fondamentales régissant l'exploration des profondeurs et le combat au tour par tour dans **OceanDepth**.

---

## 1. La Gestion des Ressources Vitales

Le plongeur doit constamment gérer trois ressources critiques : la Vie, l'Oxygène et la Fatigue.

### 1.1. Oxygène (O2) - La ressource critique

L'Oxygène est la ressource la plus volatile, car elle est consommée par la profondeur elle-même et par les actions du joueur.

| Action / Événement | Coût / Impact | Source |
| :--- | :--- | :--- |
| **Consommation passive** | L'Oxygène diminue d'une quantité aléatoire à chaque mouvement en exploration (entre 1 et 4 points). | `joueur.c` |
| **Attaque / Changement d'arme** | Coût variable défini par l'arme équipée (ex: Harpon Rouillé coûte 2 O2). | `armes.conf`, `combat.c` |
| **Compétence** | Coût fixe défini dans la configuration de la compétence (ex: "Décharge Électrique" coûte 15 O2). | `competences.conf` |
| **Conséquence O2 = 0** | Si l'Oxygène atteint `0`, le joueur subit une perte de **5% de ses PV Max** à chaque tour, jusqu'à l'utilisation d'un consommable (ex: Réservoir d'Oxygène) ou jusqu'à la mort. | `joueur.c` |

### 1.2. Fatigue

La Fatigue limite le nombre d'actions (attaques et compétences) que le plongeur peut effectuer par tour de combat.

* **Capacité Max** : 10 points (configurable via `fatigue_max` dans `stats.conf`).
* **Gain** : Augmente de `+1` par attaque ou compétence utilisée.
* **Perte (Repos)** : Diminue de **10% de la Fatigue Max** lorsque le joueur choisit l'action "Se reposer / Passer le tour".
* **Calcul des actions restantes** (`combat.c`):
    * **0% - 20% Fatigue** : 3 actions max
    * **21% - 60% Fatigue** : 2 actions max
    * **61% - 99% Fatigue** : 1 action max
    * **100% Fatigue** : 50% de chance d'avoir 0 ou 1 action.

---

## 2. Système de Combat

Le combat est un affrontement au tour par tour contre un groupe de créatures.

### 2.1. Ordre des Actions par Tour

1.  **Phase d'application des DoT** : Le joueur et les créatures subissent les dégâts des effets persistants (ex: **POISON**, **SAIGNEMENT**, **ETREINTE**).
2.  **Attaque des créatures les plus rapides** : Les créatures dont la `vitesse` est **supérieure ou égale** à celle du joueur attaquent.
3.  **Phase du Joueur** : Le joueur utilise ses actions jusqu'à épuisement de sa Fatigue.
4.  **Attaque des créatures les plus lentes** : Les créatures dont la `vitesse` est **strictement inférieure** à celle du joueur attaquent.
5.  **Nettoyage** : Décrémentation des durées des effets actifs et des Cooldowns de compétences pour toutes les entités.

### 2.2. Calcul des Dégâts

Le jeu utilise un système d'actions (basé sur l'`API des Actions`) qui permet de varier les formules de dégâts.

* **Dégâts de base (Attaque simple)** : `Dégâts = random_int(Attaque_Min, Attaque_Max) - Défense_Cible`.
    * Les dégâts sont toujours au minimum de **1** point.
* **Dégâts Scalés** : Les compétences et les armes utilisent souvent `DEGATS_SCALES` pour appliquer un multiplicateur à la stat d'attaque de base ou une autre stat (ex: `DEGATS_SCALES:attaque:120` pour 120% des dégâts).
* **Dégâts Perforants** : Utilisent `DEGATS_PERFORANTS` qui ignorent une partie de la défense de la cible (ex: Harpon Trident en Fer ignore 15 DEF).
* **Modificateurs par Effet** : Les effets de statut (ex: **MALEDICTION_OCEAN**) modifient le montant final des dégâts infligés ou subis.

### 2.3. Effets de Statut (Effets)

Les effets de statut sont ajoutés ou retirés via les actions, les objets ou les attaques de créatures.

| Effet | Impact | Mécanique (Code) |
| :--- | :--- | :--- |
| **POISON** | Dégâts sur la durée (DoT) et perte d'Oxygène. | PV -= 5% `pv_max` **ET** Oxygène -= 5% `oxygene_max` à chaque tour du porteur. |
| **SAIGNEMENT** | Dégâts sur la durée (DoT). | PV -= 5% `pv_max` à chaque tour du porteur. |
| **PARALYSIE** | Empêche d'attaquer. | Le `peutAgir` est mis à faux, annulant le tour de l'entité. |
| **ETREINTE** | Empêche d'attaquer ET inflige des dégâts. | Empêche d'agir ET PV -= 2% des `(PV_max + Défense)` à chaque tour du porteur. |
| **DEFENSE_AUGMENTEE** | Augmente la défense. | Défense effective multipliée par 1,5 (soit +50%). |

---

## 3. Exploration et Cartographie

L'exploration se déroule sur une carte de **paliers** (`TierMap`), structurée en rangées et colonnes (`TIER_LANES = 5`).

### 3.1. Structure et Types de Zones

La carte est générée de manière procédurale (via `build_tier`) à partir d'une `seed` (graine) unique pour chaque palier, garantissant qu'un palier rechargé ou régénéré sera toujours le même.

| Symbole | Type de Zone | Description |
| :--- | :--- | :--- |
| (vide par défaut) | `ZONE_PATH` | Chemin d'exploration sûr. |
| **🪨** | `ZONE_BLOCKED` | Passage bloqué (ne peut être traversé). |
| **🪙** | `ZONE_TREASURE` | Contient un trésor aléatoire (Perles, Consommables, Bibelots, Armes). |
| **👹** | `ZONE_BOSS` | Contient le monstre Boss de fin de palier (Dangerosité = 5). |
| **🐙** | `ZONE_MONSTER` | Contient un groupe de créatures marines (Dangerosité de 1 à 4). Plus la dangerosité est haute plus elle est rare. |
| **🧐** | `ZONE_MERCHANT` | Zone du marchand permettant d'acheter des objets contre des perles. |
| **🫧** | `ZONE_BUBBLE` | Régénère tout l'oxygène, réduit la fatigue de moitié et restaure 10% des PV max. |
| **🤿** | `(Joueur)` | Représente la position actuelle du plongeur. |

### 3.2. Mouvements et Progression

* **Mouvement** : Les déplacements sont effectués avec les touches **Z, Q, S, D** et consomment de l'Oxygène.
* **Nettoyage de Zone** : Après avoir vaincu un monstre ou découvert un trésor/marchand, la zone redevient un `ZONE_PATH` (chemin sûr) et est marquée comme **nettoyée** (`cleared_cells`) pour empêcher de ré-interagir avec elle au cours du même palier.
* **Palier Suivant** : Vaincre le `ZONE_BOSS` permet de progresser au palier suivant (`tier++`), réinitialisant la carte et la Fatigue du joueur.

### 3.3. Utilisation des Compétences en Exploration

En phase d'exploration (hors combat), seules les **compétences de ciblage `SOI_MEME`** peuvent être utilisées via la touche **C**.

* **Limitation** : Les compétences ciblant des ennemis (`ENNEMI_UNIQUE`, `GROUPE_ENNEMI`) ou des alliés (`GROUPE_ALLIE`) ne sont **pas** disponibles en exploration.
* **Avantage** : L'utilisation de compétences en exploration **ne consomme pas** d'actions (pas d'impact sur la Fatigue), mais consomme toujours leur coût en Oxygène et/ou PV.
* **Exemples** : Les compétences comme **Concentration** (sacrifie PV pour regagner de l'O2) ou **Second Souffle** (soin d'urgence) sont particulièrement utiles pour gérer les ressources entre les combats.