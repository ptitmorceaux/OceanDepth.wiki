# 💻 Architecture du Code

Le projet **OceanDepth** est structuré de manière modulaire, chaque fonctionnalité majeure étant isolée dans son propre couple de fichiers (`.c` et `.h`). L'objectif principal de cette architecture est de faciliter la maintenance, la lisibilité et l'ajout de nouvelles fonctionnalités (scalabilité).

---

## 1. 📂 Structure des Répertoires

La structure du code respecte les conventions C/C++ :

| Répertoire | Rôle | Contenu Typique |
| :--- | :--- | :--- |
| **`code/src/`** | Contient toutes les implémentations des fonctions. | Fichiers `.c`. |
| **`code/include/`** | Contient tous les fichiers d'en-tête (headers) et les définitions de structures globales. | Fichiers `.h`. |
| **`code/output/config/`** | Centralise toutes les données du jeu (stats, créatures, compétences, etc.). | Fichiers `.conf` et documentation `.md`. |

---

## 2. 🧩 Modules du Projet et Rôles

Le cœur du jeu est divisé en plusieurs modules qui interagissent entre eux, basés sur le fichier d'en-tête central **`global.h`**.

| Fichier (`.c` / `.h`) | Description du Module | Dépendances Clés |
| :--- | :--- | :--- |
| **`main.c`** | Point d'entrée du programme. Gère le menu principal, le pré-chargement des sauvegardes et la boucle de jeu (`runGame`). | `jeu.h`, `sauvegarde.h`, `display.h`. |
| **`jeu.c`** | Contient la boucle principale d'exploration. Gère le mouvement du joueur, la vérification des zones (`ZONE_TREASURE`, `ZONE_MERCHANT`, `ZONE_MONSTER`, `ZONE_BOSS`), et le déclenchement des actions associées. | `zones.h`, `combat.h`, `joueur.h`, `objets.h`, `creatures.h`. |
| **`joueur.c`** | Initialisation et gestion des statistiques du plongeur (PV, Oxygène, Fatigue). Gère l'acquisition de butin (Perles, Consommables, Bibelots, Armes). | `competences.h`, `armes.h`, `objets.h`, `bibelots.h`, `effets.h`. |
| **`combat.c`** | Logique du combat au tour par tour. Gère l'ordre d'action (Vitesse), le calcul de la Fatigue et l'état de combat (`EtatCombat`). | `creatures.h`, `effets.h`, `competences.h`. |
| **`creatures.c`** | Gestion du `Bestiaire` et de la génération des créatures. Contient le système de tirage pondéré et le regroupement par `Dangerosité`. | `competences.h`, `conf.h`. |
| **`sauvegarde.c`** | Sérialisation et désérialisation binaire des données. Gère l'écriture sécurisée via fichier temporaire. | `repertoire.h`, `joueur.h`, `combat.h`, `zones.h`, `armes.h`. |
| **`actions.c`** | **API modulaire** gérant l'exécution de toutes les actions (dégâts fixes, scales, application d'effets, modification de stats). | `combat.h`, `effets.h`. |
| **`effets.c`** | Gestion des statuts (POISON, PARALYSIE, ETREINTE, etc.). Contient les fonctions pour vérifier l'immunité (`ajouterEffet`) et l'impact des effets (ex: dégâts subis au début du tour). | `global.h`. |
| **`armes.c`** | Gestion de l'acquisition, de l'équipement (`equiperArme`) et de l'application des actions spécifiques des armes (`appliquerActionsArme`). | `joueur.h`, `actions.h`. |
| **`bibelots.c`** | Gestion des équipements passifs (Bibelots). Les actions des bibelots sont appliquées ou inversées (`REVERSE`) à l'acquisition ou à la suppression. | `objets.h`. |
| **`repertoire.c`** | Fonctions utilitaires multiplateformes (Windows/Linux) pour la gestion du système de fichiers (création de dossiers `mkdir_p`, vérification d'existence `file_exists`, suppression `remove_file`). | `global.h`. |

---

## 3. 🛡️ Fichier d'En-tête Global (`global.h`)

Le fichier `global.h` définit tous les types de données fondamentaux du jeu (structures principales et `enum`) :

* **Structures** : `Plongeur`, `CreatureMarine`, `Sauvegarde`, `TierMap`, `EtatCombat`.
* **Enums** : `Rarete`, `Effet`, `ActionType`, `CiblageType`, `ZoneType`.

La majorité des fichiers `.c` n'incluent que leur propre `.h` et les en-têtes des modules dont ils dépendent, maintenant une faible dépendance croisée.

---

### Prochaine étape

Voulez-vous détailler l'**API des Actions** pour expliquer comment les actions sont lues et exécutées (Dégâts Scalés, Modification de Stats, etc.) ?