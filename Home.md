# 🌊 OceanDepth 🤿🪙🐙 : L'Exploration Abyssale (Projet C)

[![Build MultiArch64 C/C++ Project](https://github.com/ptitmorceaux/OceanDepth/actions/workflows/build.yml/badge.svg)](https://github.com/ptitmorceaux/OceanDepth/actions/workflows/build.yml)

## 📖 Introduction

OceanDepth est un jeu d'aventure textuel en langage C où le joueur incarne un plongeur explorant les abysses en quête de trésors et de survie. Le projet met l'accent sur une gestion rigoureuse de ressources vitales (Vie, Oxygène, Fatigue) et un système de combat tactique au tour par tour contre des créatures marines hostiles.

Ce projet a été réalisé par le **Groupe 2** de l'ESGI (3ESGI IABD CL B ALT RO), composé de FUGON Sofiane, HADDAD Thinina et JAIEL FERRO Milhane.

---

## 🎯 Statut du Projet

Le projet a couvert toutes les étapes initialement demandées par les consignes.

| Étape | Description | Statut |
| :--- | :--- | :---: |
| **Étape 1** : Génération Créatures | Système de génération de créatures marines (Kraken, Requin, etc.) avec rareté pondérée et groupes de monstres. | ✅ |
| **Étape 2 & 3** : Combat | Système de combat au tour par tour, gestion de la Fatigue et consommation d'Oxygène, et attaques des créatures (Compétences/Effets). | ✅ |
| **Étape 4** : Récompenses | Attribution de Perles, de consommables, d'armes et de bibelots via un système de rareté dynamique. | ✅ |
| **Étape 5** : Sauvegarde/Chargement | Sérialisation et désérialisation sécurisée des données de jeu (binaire) pour l'état du plongeur, l'inventaire, état de la carte, état d'un combat (+ état groupe de créatures). | ✅ |
| **Étape 6** : Compétences | Gestion des Compétences du Joueur et des Créatures avec coûts (PV/Oxygène), Cooldowns et ciblage. | ✅ |
| **Étape 7** : Cartographie | Génération procédurale des paliers (tiers) en exploration avec zones spéciales (Boss, Trésors, Marchands). | ✅ |

---

## ✨ Aperçu des Fonctionnalités Clés

* **Système de Sauvegarde Binaire** : Stockage sécurisé des données du joueur, de l'inventaire et de l'état de combat dans un format binaire optimisé, incluant un pré-chargement pour le menu.
* **Moteur d'Actions Modulaire** : Le cœur du jeu repose sur une API d'actions configurable (Degâts fixes, scalés, perforation, modification de stats, application d'effets, immunité), utilisée par les armes, les objets, et les compétences.
* **Inventaire Détaillé** : Distinction entre les consommables (à usage unique) et les **Bibelots** (équipement passif conférant des bonus et des immunités).
* **Équipements avec Effets** : Les armes peuvent être équipées et déséquipées, modifiant les statistiques de base du joueur et appliquant des actions spécifiques pendant le combat (ex: perforation, paralysie).
* **Gestion des Effets de Statut** : Implémentation complète d'effets (POISON, SAIGNEMENT, PARALYSIE, ÉTREINTE, etc.) avec calculs de dégâts sur la durée et gestion des immunités.

---

## 🚀 Démarrer le Jeu

### Prérequis
Le projet requiert un environnement de compilation C/C++ (GCC) et l'outil `make`.

* **Linux** : Installer `build-essential` et `valgrind` (`sudo apt install build-essential valgrind -y`).
* **Windows** : L'environnement est recommandé via [MSYS2](https://github.com/ptitmorceaux/OceanDepth/blob/main/documentation/setup_windows_msys2.md).

### Commandes de Lancement

Depuis le dossier racine du projet (`OceanDepth/`) :

| Commande | Description |
| :--- | :--- |
| `make -C code/ clean` | Nettoyage des fichiers compilés |
| `make -C code/ run` | Compilation et lancement du jeu |
| `make -C code/ debug` | Compilation en mode debug |
| `make -C code/ valgrind` | Compilation en mode debug et vérification des fuites mémoire (Linux) |

---

## 🧭 Navigation du Wiki

Explorez la documentation détaillée du jeu :

### 🎮 Gameplay

* **[Mécaniques de Jeu](01-Mécaniques-de-Jeu)** : Description du système de combat, des ressources (Oxygène/Fatigue) et du calcul des dégâts.
* **[Créatures Marines](02-Créatures-Marines)** : Détail des créatures et de leurs comportements (basé sur `creatures.conf`).
* **[Gestion des Paliers](03-Gestion‐des‐Paliers)** : Génération procédurale des paliers, chemins garantis, zones spéciales et système de seed.
* **[Inventaire & Équipement](04-Inventaire-&-Équipement)** : Fonctionnement des Consommables et des **Bibelots** (basé sur `bibelots.conf`).
* **[Compétences](05-Compétences)** : Coûts, Cooldowns et types de ciblage des compétences du joueur et des créatures (basé sur `plongeur/competences.conf` et `bestiaire/competences.conf`).

### 💻 Architecture & Configuration

* **[Architecture du Code](06-Architecture-du-Code)** : Structure des fichiers et rôles des modules C (`joueur.c`, `creatures.c`, `sauvegarde.c`, etc.).
* **[API des Actions](07-API-des-Actions)** : Documentation complète des types d'actions (`DEGATS_SCALES`, `MODIFIER_STAT`, `APPLIQUER_EFFET`, etc.) disponibles dans les fichiers de configuration.
* **[Système de Rareté](08-Système-de-Rareté)** : Explication du tirage pondéré et des poids appliqués aux différentes raretés (Commun, Abérant).
* **[Effets de Statut](09-Effets-de-Statut)** : Liste et impact précis de tous les effets (POISON, PARALYSIE, DEFENSE\_AUGMENTEE, etc.).
* **[Système de Sauvegarde](10-Système-de-Sauvegarde)** : Format binaire, fichier temporaire et mécanismes de sauvegarde/chargement sécurisés. 