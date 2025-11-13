# 🦑 Créatures Marines et Bestiaire

Le système de créatures d'OceanDepth est entièrement basé sur des modèles de données (fichiers `.conf`) et utilise la rareté et la dangerosité pour déterminer les rencontres et les défis.

---

## 1. 🔍 Système de Rareté et Génération

Chaque créature est associée à un niveau de rareté (1=COMMUN à 5=ABÉRANT) qui contrôle sa probabilité d'apparition.

### Tirage Pondéré

Le jeu utilise un système de **tirage pondéré** (basé sur une décroissance exponentielle) : plus la rareté est faible (proche de 1), plus la créature a de chances d'être sélectionnée pour un combat aléatoire ou pour former un groupe.

| Rareté (ID) | Nom | Poids (Exemple) |
| :--- | :--- | :--- |
| **1** | COMMUN | Élevé (100) |
| **2** | PEU\_COMMUN | Moyen (44) |
| **3** | RARE | Faible (27) |
| **4** | TRÈS\_RARE | Très Faible (19) |
| **5** | ABÉRANT (BOSS) | Extrêmement Faible (14) |

### Groupes de Créatures

Les créatures apparaissent toujours en groupes pré-configurés, classés par niveau de **Dangerosité** (de 1 à 5). Le niveau de Dangerosité est généralement lié à la profondeur du palier (Tier) et au type de zone :

* **Dangerosité 1-3** : Rencontres standards.
* **Dangerosité 5** : Rencontres de Boss (`ZONE_BOSS`).

---

## 2. 📊 Statistiques du Bestiaire (Modèle de Base)

Le jeu contient 9 types de créatures, y compris 3 Boss.

| Nom (ID) | PV Max | ATK Min/Max | DEF | Vitesse | Rareté | Compétences Spéciales |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Requin** (0) | 60 | 8-12 | 0 | 20 | COMMUN | Morsure Hémorragique |
| **Méduse** (1) | 25 | 5-10 | 0 | 15 | COMMUN | Dard Paralysant |
| **Crabe Géant** (2) | 100 | 10-18 | 40 | 10 | PEU\_COMMUN | Garde Crabe |
| **Murène Abyssale** (3) | 60 | 10-16 | 5 | 18 | PEU\_COMMUN | Morsure Toxique |
| **Vipère des Fosses** (4) | 15 | 4-6 | 0 | 25 | COMMUN | Aucune (Très Rapide) |
| **Calmar Géant** (5) | 140 | 20-30 | 20 | 12 | RARE | Jet d'Encre |
| **Kraken Ancien** (6) | 250 | 30-45 | 25 | 10 | ABÉRANT (BOSS) | Étreinte Tentaculaire, Vague Sismique |
| **Reine Abyssale** (7) | 200 | 15-20 | 15 | 22 | ABÉRANT (BOSS) | Soin Régénérateur, Cri Strident, Venin Corrosif |
| **Léviathan** (8) | 400 | 40-60 | 40 | 8 | ABÉRANT (BOSS) | Charge Colossale, Peau d'Acier |

---

## 3. 🛡️ Attaques et Effets Spéciaux des Créatures

Les créatures utilisent leurs `competences` configurées pour appliquer des actions (dégâts, modification de stats, application d'effets).

### Effets Offensifs Courants

| Compétence | Effet Appliqué | Chance/Durée | Description de l'Effet sur la Cible |
| :--- | :--- | :--- | :--- |
| **Morsure Hémorragique** | `SAIGNEMENT` | 50% chance, 3 tours | Perte de 5% des PV Max au début de chaque tour. |
| **Morsure Toxique** | `POISON` | 50% chance, 3 tours | Perte de 5% des PV Max **ET** 5% de l'Oxygène Max au début de chaque tour. |
| **Dard Paralysant** | `PARALYSIE` | 30% chance, 1 tour | Empêche la cible d'agir lors de son prochain tour. |
| **Jet d'Encre** | `PRÉCISION_RÉDUITE` | 100% chance, 2 tours | 30% de chance de rater la prochaine attaque. |

### Compétences de Boss (ABÉRANT)

| Boss | Compétence | Type d'Action | Impact |
| :--- | :--- | :--- | :--- |
| **Kraken Ancien** | **Étreinte Tentaculaire** (ID 6) | Dégâts Scalés + Effet | Dégâts de 150% de l'ATK, avec 60% de chance d'appliquer **ETREINTE** (dégâts et empêche d'agir). |
| **Crabe Géant** | **Garde Crabe** (ID 4) | Buff `SOI_MEME` | Applique **DÉFENSE\_AUGMENTÉE** (défense x1.5) pendant 2 tours effectifs. |
| **Reine Abyssale** | **Soin Régénérateur** (ID 8) | Soin `GROUPE_ALLIE` | Restaure 50 PV à une cible alliée (y compris elle-même). |
| **Léviathan** | **Peau d'Acier** (ID 12) | Buff `SOI_MEME` | Applique **DÉFENSE\_AUGMENTÉE** pendant 3 tours effectifs. |

### Ordre d'Action et Immunité

* **Ordre** : L'ordre d'attaque est strictement basé sur la statistique de `Vitesse` (le plus rapide agit en premier).
* **Immunité Boss** : Tous les Boss sont immunisés contre l'effet `PACIFICATION`, ce qui garantit qu'ils ne peuvent pas être calmés par la compétence joueur **Communication Marine**.