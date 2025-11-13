# 🔱 Compétences du Plongeur et des Créatures

Le système de compétences est modulaire : les actions des compétences sont entièrement définies dans des fichiers de configuration (`.conf`) grâce à l'[API des Actions](.../API-des-Actions).

---

## 1. ⚙️ Mécaniques des Compétences

Chaque compétence est un ensemble d'**Actions** exécutées par le lanceur sur une cible désignée.

### Coûts et Cooldowns

| Mécanique | Description | Source |
| :--- | :--- | :--- |
| **Coût en Oxygène** | Coût en points d'Oxygène du plongeur pour lancer la compétence. | `cout_oxygene` |
| **Coût en PV** | Coût en points de vie (PV) du lanceur pour lancer la compétence. | `cout_pv` |
| **Cooldown** | Temps de rechargement en tours de combat. Une compétence ne peut être relancée tant que le `cooldown_restant` n'est pas à zéro. | `cooldown_max` |
| **Décrémentation** | Le Cooldown restant est décrémenté d'une unité à la fin de chaque tour (joueur et créature). | `decrementerCooldownsCompetences` |

### Ciblage

Le champ `ciblage` détermine l'entité ou le groupe sur lequel la compétence s'applique.

| Type de Ciblage | Cible | Implémentation |
| :--- | :--- | :--- |
| `ENNEMI_UNIQUE` | Une seule créature ennemie (ou le plongeur). | **Implémenté** (utilisé pour les attaques et debuffs). |
| `SOI_MEME` | Le lanceur de la compétence. | **Implémenté** (utilisé pour les buffs/soins/sacrifices). |
| `GROUPE_ALLIE` | Cible un allié aléatoire dans le groupe (incluant le lanceur). | **Implémenté** (uniquement côté créature pour l'instant). |
| `GROUPE_ENNEMI` | Cible tous les ennemis du groupe. | **Non Implémenté** (mentionné dans la liste des types de ciblage). |

---

## 2. 🤿 Compétences du Plongeur

Les compétences de base du joueur sont chargées depuis `plongeur/competences.conf`.

| Nom (ID) | Description | Coût O2 / PV | Cooldown | Actions Clés |
| :--- | :--- | :--- | :--- | :--- |
| **Décharge Électrique** (0) | Dégâts (100% ATK) et 25% de chance de paralyser. | 15 O2 | 3 tours | `DEGATS_SCALES`, `APPLIQUER_EFFET:PARALYSIE` |
| **Communication Marine** (1) | Apaise une créature, l'empêchant d'attaquer (Pacification). **Ne fonctionne pas sur les Boss.** | 12 O2 | 4 tours | `APPLIQUER_EFFET:PACIFICATION` |
| **Tourbillon Aquatique** (2) | Inflige 15 dégâts fixes et réduit la vitesse de la cible de 10. | 18 O2 | 4 tours | `DEGATS_FIXES:15`, `MODIFIER_STAT:vitesse:-10` |
| **Concentration** (3) | Sacrifie 10 PV pour regagner 30 points d'oxygène. | 10 PV | 3 tours | `MODIFIER_STAT:oxygene:30` (Le coût en PV est géré avant l'exécution des actions) |
| **Second Souffle** (4) | Soin d'urgence, restaure 50 PV. | 15 PV, 10 O2 | 6 tours | `MODIFIER_STAT:pv:50` |

---

## 3. 🦑 Compétences des Créatures (Extraits)

Les créatures utilisent des compétences pour appliquer des effets stratégiques sur le joueur (débuffs, dégâts sur la durée).

| Créature | Nom de la Compétence | Ciblage | Cooldown | Actions Clés |
| :--- | :--- | :--- | :--- | :--- |
| **Requin** | **Morsure Hémorragique** | `ENNEMI_UNIQUE` | 2 tours | `DEGATS_SCALES`, `APPLIQUER_EFFET:SAIGNEMENT:3:50` (50% chance) |
| **Méduse** | **Dard Paralysant** | `ENNEMI_UNIQUE` | 3 tours | `DEGATS_SCALES`, `APPLIQUER_EFFET:PARALYSIE:1:30` (30% chance) |
| **Crabe Géant** | **Garde Crabe** | `SOI_MEME` | 4 tours | `APPLIQUER_EFFET:DEFENSE_AUGMENTEE:3:100` (Augmente la DEF de 50%) |
| **Kraken Ancien** | **Étreinte Tentaculaire** | `ENNEMI_UNIQUE` | 4 tours | `DEGATS_SCALES:attaque:150`, `APPLIQUER_EFFET:ETREINTE:2:60` |
| **Reine Abyssale** | **Soin Régénérateur** | `GROUPE_ALLIE` | 4 tours | `MODIFIER_STAT:pv:50` (Soin ciblé aléatoire sur un allié) |