# ⚙️ Mécaniques de Jeu

Cette page détaille les règles fondamentales régissant la survie, les déplacements et les affrontements dans **OceanDepth**.

---

## 1. La Gestion des Ressources Vitales

La survie du plongeur repose sur la gestion de trois statistiques essentielles, dont deux sont des ressources critiques qui diminuent avec le temps et les actions.

| Ressource | Rôle | Consommation / Gestion | Effet Critique | Fichier de Configuration |
| :--- | :--- | :--- | :--- | :--- |
| **Vie (HP)** | Santé du plongeur. | Diminue suite aux dégâts. Restaurée par les consommables (Trousse de soin) ou les actions de soutien. | **Mort du plongeur** (Game Over). | `plongeur/stats.conf` |
| **Oxygène (O2)** | L'énergie du plongeur. | Diminue passivement à chaque tour d'exploration et à chaque action spéciale (Compétence). | **Oxygène critique** : Le plongeur reçoit un effet de statut **SUFFOCATION** (`CODE: SUF`) qui lui inflige des dégâts massifs à chaque tour. | `plongeur/stats.conf` |
| **Fatigue** | Limite des actions par combat. | S'accumule après chaque tour de combat. | Une fois la limite maximale atteinte, le plongeur subit un malus aux statistiques temporaire (Malus de l'effet **ÉPUISÉ**). | `plongeur/stats.conf` |

### **Règle de l'Oxygène**

* **Déplacement** : Chaque déplacement entre les zones consomme une quantité fixe d'Oxygène (configurable).
* **Compétences** : L'utilisation des [Compétences](.../Compétences) du plongeur a un coût en O2 défini dans `plongeur/competences.conf`.

---

## 2. Le Système de Combat (Tour par Tour)

Les rencontres avec les créatures marines se résolvent via un système de combat au tour par tour.

### 2.1 Déclenchement du Combat

Le combat se lance lorsque le plongeur choisit d'**attaquer** un groupe de créatures dans une zone ou est **pris en embuscade**. Le plongeur affronte un groupe de **1 à N** créatures (la composition du groupe est définie dans `bestiaire/groupes.conf`).

### 2.2 Ordre des Tours

L'ordre des actions est déterministe et s'effectue selon la séquence suivante :

1.  **Phase Plongeur** : Le joueur choisit une action (Attaque simple, Compétence, Utiliser un objet, Fuir).
    * Si une **Compétence** est utilisée, son **Cooldown** est déclenché.
    * Si la **Fuite** échoue, elle consomme tout de même le tour du joueur.
2.  **Phase Créatures** : Chaque créature survivante du groupe effectue son action. Le choix de l'action est **conditionnel** (ex: attaque simple par défaut, compétence spéciale si PV bas, utilisation d'effet si Cooldown terminé).
3.  **Phase de Fin de Tour** :
    * Les **Effets de Statut** actifs sur le plongeur et les créatures sont traités (dégâts de **POISON**, vérification d'expiration de **PARALYSIE**, etc.).
    * Les **Cooldowns** sont réduits.
    * La **Fatigue** du plongeur est incrémentée.

### 2.3 Calcul des Dégâts

Le calcul des dégâts repose sur l'[API des Actions](.../API-des-Actions), qui permet une grande modularité.

La formule est encapsulée, mais les types de dégâts incluent :

* **Dégâts fixes** : Simples valeurs définies dans la configuration (utilisé par les objets).
* **Dégâts scalés** : Basés sur les statistiques du plongeur (ATK, DEF) et celles de la cible.
* **Dégâts de perforation** : Ignorent une partie ou la totalité de la défense de la cible.
* **Dégâts par Effet** : Dégâts réguliers (DoT - Damage over Time) infligés par des effets comme le **POISON** ou le **SAIGNEMENT**.

---

## 3. Exploration et Structure de la Carte

Le jeu se déroule par paliers de profondeur.

### 3.1 Paliers de Profondeur

* La carte est structurée en **paliers** (ou *tiers*).
* Chaque palier possède une difficulté croissante et introduit de nouvelles créatures et récompenses de rareté supérieure.
* Le joueur doit trouver la zone de **Passage** pour descendre au palier suivant.

### 3.2 Zones Spéciales

L'exploration d'un palier implique de se déplacer entre différentes zones générées aléatoirement (`zones.c`).

* **Zone de Combat** : Contient un groupe de créatures.
* **Épave / Trésor** : Permet de trouver des objets rares ou des consommables (taux de chance basé sur la rareté).
* **Boss** : Contient une créature unique extrêmement puissante, nécessaire pour terminer un palier.
* **Zone de Repos / Marchand** : Point sûr où le joueur peut restaurer son O2, sa Vie ou acheter des consommables.

---

## 4. Les Effets de Statut (Buffs & Debuffs)

Le combat est grandement influencé par les effets de statut, appliqués par les [Compétences](.../Compétences) des créatures, les armes du plongeur ou les objets.

### 4.1 Types d'Effets

Les effets sont divisés en deux catégories :

1.  **Effets Persistants (DoT/CC)** : Infligent des dégâts ou empêchent d'agir.
    * Exemples : `POISON` (dégâts sur la durée), `PARALYSIE` (perte de tour), `ETREINTE` (réduction de dégâts).
2.  **Effets Modificateurs (Buff/Debuff)** : Modifient les statistiques du plongeur ou de la créature pour une durée limitée.
    * Exemples : `DEFENSE_AUGMENTEE` (augmente la DEF), `ATK_DIMINUEE` (réduit l'ATK).

### 4.2 Application et Immunité

* Chaque effet possède une **durée** limitée (en nombre de tours de combat) et une **puissance** (pour les DoT).
* Les créatures et le plongeur peuvent posséder des **Immunités** passives (via les [Bibelots](.../Inventaire-&-Équipement) ou leur nature) qui empêchent l'application de certains effets (ex: Immunité au `POISON`).

Pour une liste complète des effets et de leurs codes, consultez la page dédiée : **[Effets de Statut](.../Effets-de-Statut)**.