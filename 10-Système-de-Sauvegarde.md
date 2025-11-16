# 💾 Système de Sauvegarde

Cette page documente le système de sauvegarde d'OceanDepth, basé sur l'implémentation dans `sauvegarde.c` et `sauvegarde.h`.

## Table des matières

1. [Vue d'ensemble](#vue-densemble)
2. [Structure des données](#structure-des-données)
3. [Format de fichier](#format-de-fichier)
4. [Opérations principales](#opérations-principales)
5. [Mécanisme de sauvegarde](#mécanisme-de-sauvegarde)
6. [Mécanisme de chargement](#mécanisme-de-chargement)
7. [Gestion des erreurs](#gestion-des-erreurs)
8. [Sécurité et intégrité](#sécurité-et-intégrité)

---

## Vue d'ensemble

Le système de sauvegarde d'OceanDepth utilise un **format binaire** pour stocker l'état complet du jeu. Il permet de :

- **Sauvegarder** l'état complet d'une partie (plongeur, progression, combat en cours)
- **Charger** une partie existante
- **Lister** toutes les sauvegardes disponibles
- **Gérer** plusieurs fichiers de sauvegarde simultanément

Les fichiers de sauvegarde sont stockés dans le répertoire `save/` (défini par la constante `SAVE_DIR`).

---

## Structure des données

### Sauvegarde principale

```c
typedef struct {
    char *nom;                      // Nom du fichier de sauvegarde
    size_t derniere_modification;   // Timestamp (time(NULL))
    Plongeur *diver;                // État du plongeur
    PlayerProgress *player_progress; // Progression du joueur
    EtatCombat *etat_combat;        // Combat en cours (NULL si aucun)
} Sauvegarde;
```

### Liste de sauvegardes

```c
typedef struct {
    Sauvegarde **sauvegardes;
    size_t longueur_sauvegardes;
} ListeSauvegardes;
```

### Fichier temporaire de sauvegarde

```c
typedef struct {
    FILE *file;              // Pointeur vers le fichier temporaire
    char *tmp_filepath;      // Chemin du fichier temporaire
    char *final_filepath;    // Chemin du fichier final
} SaveTmpFile;
```

---

## Format de fichier

Le fichier de sauvegarde est organisé en **blocs binaires séquentiels** :

### 1. Bloc Info
- `size_t derniere_modification` : Timestamp de la dernière modification

### 2. Bloc Plongeur
Contient toutes les informations du plongeur :

#### Données scalaires
- Structure `Plongeur` (sans pointeurs)
- Statistiques : PV, oxygène, fatigue, attaque, défense, vitesse
- Niveau, perles, profondeur

#### Chaînes de caractères
- `size_t nom_len` + `char[] nom`

#### Listes d'états
- `size_t etats_len`
- Tableau de structures `Etat`

#### Compétences
- `size_t comp_len`
- Pour chaque compétence :
  - Structure `Competence` (sans pointeurs)
  - `size_t nom_len` + `char[] nom`
  - `size_t desc_len` + `char[] description`
  - Liste d'actions (voir format ci-dessous)

#### Inventaire
- **Consommables** : Liste d'objets
- **Bibelots** : Liste d'objets
- **Arsenal** : 
  - `size_t arsenal_size`
  - Pour chaque arme :
    - Structure `Arme` (sans pointeurs)
    - `size_t nom_len` + `char[] nom`
    - `size_t desc_len` + `char[] description`
    - Liste d'actions
  - `long id_arme_equipee` : ID de l'arme équipée (-1 si aucune)

#### Effets immunisés
- `size_t effets_len`
- Tableau de `Effet`

### 3. Bloc PlayerProgress
- Structure `PlayerProgress` (sans pointeurs)
- Position : tier, row, col
- Graines aléatoires : tier_seed, start_col
- Zone actuelle
- `size_t cleared_count`
- Tableau de `ClearedCell`

### 4. Bloc EtatCombat
- `int en_combat` : 0 si pas de combat, 1 si combat en cours
- Si en combat :
  - Structure `EtatCombat` (sans pointeurs)
  - `size_t longueur_creatures`
  - Pour chaque créature (voir format créature ci-dessous)

### Format Créature
- Structure `CreatureMarine` (sans pointeurs)
- `size_t nom_len` + `char[] nom`
- Liste d'états
- Liste de compétences (même format que pour le plongeur)
- Liste d'effets immunisés

### Format Action
- `size_t action_len` : Nombre d'actions
- Pour chaque action :
  - Structure `Action` (sans pointeurs)
  - `size_t action_params_len` : Nombre de paramètres
  - Pour chaque paramètre :
    - `size_t param_len` + `char[] param`

### Format Objet
- `size_t objets_len` : Nombre d'objets
- Pour chaque objet :
  - Structure `Objet` (sans pointeurs)
  - `size_t nom_len` + `char[] nom`
  - `size_t desc_len` + `char[] description`
  - Liste d'actions

---

## Opérations principales

### Création d'une nouvelle sauvegarde

```c
Sauvegarde *initSave();
int setNewSaveName(Sauvegarde *save, char *save_name);
```

- `initSave()` : Alloue et initialise une nouvelle sauvegarde vide
- `setNewSaveName()` : Définit le nom de la sauvegarde
  - Vérifie que le fichier n'existe pas déjà
  - Retourne `-1` si le fichier existe déjà
  - Retourne `EXIT_FAILURE` en cas d'erreur
  - Retourne `EXIT_SUCCESS` si succès

### Lister les sauvegardes

```c
ListeSauvegardes *preLoadListSaves(char *dir);
```

Cette fonction :
1. Liste tous les fichiers dans le répertoire spécifié
2. Charge uniquement le **bloc Info** de chaque sauvegarde (preload)
3. Trie les sauvegardes par date de modification (plus récente en premier)
4. Retourne une `ListeSauvegardes` contenant toutes les sauvegardes

**Mode preload** : Charge uniquement les métadonnées (nom, dernière modification) sans charger le plongeur, la progression, etc. Cela permet un affichage rapide de la liste des sauvegardes.

---

## Mécanisme de sauvegarde

### Fonction principale

```c
int saveGame(Sauvegarde *save);
```

Cette fonction orchestre toute la sauvegarde :

1. **Met à jour le timestamp** : `save->derniere_modification = time(NULL)`
2. **Crée un fichier temporaire** : `tmp_save.tmp`
3. **Écrit les blocs séquentiellement** :
   - Info
   - Plongeur
   - Progression
   - État de combat
4. **Finalise la sauvegarde** : Renomme le fichier temporaire

### Système de fichier temporaire

Le mécanisme utilise un fichier temporaire pour garantir la **sécurité** :

```c
SaveTmpFile *initTmpFile(char *dir, char *filename);
int addBlock(SaveTmpFile *save, void *data, size_t size);
int finalizeSave(SaveTmpFile *save);
```

**Workflow** :
1. Création d'un fichier `tmp_save.tmp`
2. Écriture de tous les blocs dans le fichier temporaire
3. Si tout réussit, renommage du fichier temporaire vers le fichier final
4. Si erreur, suppression du fichier temporaire

**Avantages** :
- Évite la corruption du fichier de sauvegarde en cas d'erreur
- L'ancienne sauvegarde reste intacte jusqu'à la finalisation complète
- La sauvegarde réussit complètement ou échoue sans laisser de traces

### Sauvegarde des structures avec pointeurs

Le système utilise une approche **copy-and-save** pour les structures contenant des pointeurs :

1. **Créer une copie "propre"** de la structure avec seulement les champs scalaires
2. **Sauvegarder la copie** (pas d'octets non initialisés)
3. **Sauvegarder séparément** chaque champ pointeur :
   - Taille du buffer
   - Contenu du buffer

**Exemple pour le Plongeur** :
```c
Plongeur diver_copy = {0};
diver_copy.pv = diver->pv;
diver_copy.pv_max = diver->pv_max;
// ... (autres champs scalaires)
// Les pointeurs sont laissés à NULL

addBlock(tmpSave, &diver_copy, sizeof(Plongeur));

// Puis sauvegarder séparément :
size_t nom_len = strlen(diver->nom) + 1;
addBlock(tmpSave, &nom_len, sizeof(size_t));
addBlock(tmpSave, diver->nom, nom_len);
```

### Fonctions de sauvegarde spécialisées

- `saveInfo()` : Sauvegarde les métadonnées
- `saveDiver()` : Sauvegarde le plongeur complet
- `savePlayerProgress()` : Sauvegarde la progression
- `saveEtatCombat()` : Sauvegarde l'état du combat
- `saveCreature()` : Sauvegarde une créature
- `saveListeActions()` : Sauvegarde une liste d'actions
- `saveListeCompetence()` : Sauvegarde les compétences
- `saveListeObjet()` : Sauvegarde les objets

---

## Mécanisme de chargement

### Fonction principale

```c
Sauvegarde *loadSave(char *save_name, short preLoad);
```

**Paramètres** :
- `save_name` : Nom du fichier de sauvegarde
- `preLoad` : 
  - `1` = Charge uniquement le bloc Info (rapide)
  - `0` = Charge toute la sauvegarde (complet)

**Workflow** :
1. Vérifier que le fichier existe
2. Ouvrir le fichier en mode lecture binaire (`"rb"`)
3. Charger le bloc Info
4. Si `preLoad == 1`, arrêter ici
5. Sinon, charger tous les blocs :
   - Plongeur
   - Progression
   - État de combat (si présent)
6. Fermer le fichier

### Chargement des structures avec pointeurs

Le chargement suit le processus inverse de la sauvegarde :

1. **Lire la structure** (avec des pointeurs garbage)
2. **Réinitialiser tous les pointeurs à NULL**
3. **Lire chaque champ pointeur** :
   - Lire la taille
   - Allouer la mémoire
   - Lire le contenu

**Exemple pour le Plongeur** :
```c
Plongeur *diver = calloc(1, sizeof(Plongeur));
fread(diver, sizeof(Plongeur), 1, file);

// Reset pointeurs (ils contiennent des valeurs garbage du fichier)
diver->nom = NULL;
diver->liste_etats.etats = NULL;
// ... (tous les pointeurs)

// Charger le nom
diver->nom = loadString(file);  // Lit size_t + char[]
```

### Fonctions de chargement spécialisées

- `loadInfo()` : Charge les métadonnées
- `loadDiver()` : Charge le plongeur complet
- `loadPlayerProgress()` : Charge la progression
- `loadEtatCombat()` : Charge l'état du combat
- `loadCreature()` : Charge une créature
- `loadListeAction()` : Charge une liste d'actions
- `loadListeObjet()` : Charge les objets
- `loadString()` : Utilitaire pour charger une chaîne (taille + buffer)
- `loadListeEffet()` : Charge une liste d'effets

### Rééquipement de l'arme

Lors du chargement du plongeur, le système :
1. Charge toutes les armes de l'arsenal
2. Lit l'**ID de l'arme équipée** (pas l'indice, car l'ordre peut changer)
3. Recherche l'arme par son ID
4. Équipe l'arme trouvée via `equiperArme()`

```c
long id_arme_equipee;
fread(&id_arme_equipee, sizeof(long), 1, file);

if (id_arme_equipee != -1) {
    for (size_t i = 0; i < diver->arsenal->longueur; i++) {
        if (diver->arsenal->armes[i]->id == id_arme_equipee) {
            equiperArme(diver, diver->arsenal->armes[i]);
            break;
        }
    }
}
```

---

## Gestion des erreurs

Le système de sauvegarde implémente une **gestion rigoureuse des erreurs** :

### Principes

1. **Vérification systématique** de tous les retours de fonctions
2. **Messages d'erreur détaillés** via `fprintf(stderr, ...)`
3. **Libération de la mémoire** en cas d'erreur (pas de fuites)
4. **Propagation des erreurs** vers les fonctions appelantes

### Codes de retour

- `EXIT_SUCCESS` (0) : Opération réussie
- `EXIT_FAILURE` (1) : Erreur générique
- `-1` : Retour spécifique (ex : fichier existe déjà dans `setNewSaveName`)
- `NULL` : Échec d'allocation ou de chargement

### Exemple de gestion d'erreur

```c
Plongeur *diver = calloc(1, sizeof(Plongeur));
if (!diver) {
    fprintf(stderr, "Erreur: loadDiver(): diver = calloc()\n");
    return NULL;
}

if (fread(diver, sizeof(Plongeur), 1, file) != 1) {
    fprintf(stderr, "loadDiver fread Plongeur");
    freeDiver(diver);  // Libération avant de retourner
    return NULL;
}
```

### Fichier temporaire et rollback

En cas d'erreur pendant la sauvegarde :
- Le fichier temporaire est supprimé automatiquement
- L'ancienne sauvegarde reste intacte
- Aucune corruption de données

---

## Sécurité et intégrité

### Protection contre la corruption

Le système de fichier temporaire garantit que :
- Une sauvegarde est soit **complète**, soit **absente**
- Pas d'état intermédiaire corrompu
- L'ancienne sauvegarde est préservée jusqu'au succès complet

### Pas d'octets non initialisés

Lors de la sauvegarde de structures :
```c
Plongeur diver_copy = {0};  // Initialisation à zéro
// Copier seulement les champs scalaires
diver_copy.pv = diver->pv;
// ... pointeurs laissés à NULL
```

Cela évite d'écrire des données aléatoires (garbage) dans le fichier.

### Vérifications au chargement

- Vérification de l'existence du fichier avant ouverture
- Vérification de chaque `fread()` (nombre d'octets lus)
- Vérification des tailles avant allocation
- Gestion des pointeurs NULL (combat optionnel, etc.)

### Tri par date

Les sauvegardes sont triées du **plus récent au plus ancien** :
```c
void sortByLastRun(Sauvegarde **saves, size_t len_saves);
```

Utilise un tri à bulles sur le champ `derniere_modification`.

---

## Fonctions de libération mémoire

Le système fournit des fonctions de nettoyage complètes :

```c
void freeSauvegarde(Sauvegarde *save);
void freeSauvegardes(ListeSauvegardes *saves);
void freeSauvegardeEtatCombat(Sauvegarde *save);
void freeSaveTmpFile(SaveTmpFile *save);
```

### `freeSauvegarde()`
Libère une sauvegarde complète :
- Nom de la sauvegarde
- Plongeur (via `freeDiver()`)
- Progression (via `free_player_progress()`)
- État de combat (via `freeEtatCombat()`)

### `freeSauvegardes()`
Libère une liste de sauvegardes :
- Chaque sauvegarde individuellement
- Le tableau de pointeurs
- La structure de liste

### `freeSaveTmpFile()`
Libère un fichier temporaire :
- Ferme le fichier si ouvert
- Supprime le fichier temporaire si existant
- Libère les chemins de fichiers
- Libère la structure

---

## Résumé des fonctionnalités

| Fonctionnalité | Fonction | Description |
|----------------|----------|-------------|
| Créer sauvegarde | `initSave()` | Nouvelle sauvegarde vierge |
| Nommer sauvegarde | `setNewSaveName()` | Définir le nom du fichier |
| Sauvegarder | `saveGame()` | Écrire tout l'état du jeu |
| Lister sauvegardes | `preLoadListSaves()` | Obtenir la liste (mode rapide) |
| Charger (léger) | `loadSave(..., 1)` | Charger métadonnées seulement |
| Charger (complet) | `loadSave(..., 0)` | Charger tout l'état du jeu |
| Libérer | `freeSauvegarde()` | Nettoyer la mémoire |

---

## Points clés de conception

1. **Format binaire** : Compact et rapide (vs texte/JSON)
2. **Fichier temporaire** : Évite la corruption des sauvegardes
3. **Préchargement** : Liste rapide des sauvegardes sans charger tout
4. **Gestion stricte de la mémoire** : Pas de fuites, libération en cas d'erreur
5. **Structures "propres"** : Pas d'octets non initialisés dans les fichiers
6. **ID vs indices** : Utilise les ID pour référencer les armes (stable)
7. **Combat optionnel** : `etat_combat` peut être NULL (pas en combat)
8. **Messages d'erreur détaillés** : Facilite le débogage

---

## Exemple d'utilisation

### Créer et sauvegarder une partie

```c
// Créer nouvelle sauvegarde
Sauvegarde *save = initSave();
if (setNewSaveName(save, "ma_partie") != EXIT_SUCCESS) {
    fprintf(stderr, "Nom déjà utilisé\n");
    freeSauvegarde(save);
    return;
}

// Initialiser plongeur, progression, etc.
save->diver = initPlongeur(...);
save->player_progress = initPlayerProgress(...);
save->etat_combat = NULL;  // Pas en combat

// Sauvegarder
if (saveGame(save) != EXIT_SUCCESS) {
    fprintf(stderr, "Erreur de sauvegarde\n");
}
```

### Lister les sauvegardes

```c
ListeSauvegardes *saves = preLoadListSaves(SAVE_DIR);
if (!saves) {
    fprintf(stderr, "Erreur chargement liste\n");
    return;
}

for (size_t i = 0; i < saves->longueur_sauvegardes; i++) {
    printf("Sauvegarde: %s\n", saves->sauvegardes[i]->nom);
    printf("Dernière modification: %zu\n", 
           saves->sauvegardes[i]->derniere_modification);
}

freeSauvegardes(saves);
```

### Charger une partie

```c
// Chargement complet
Sauvegarde *save = loadSave("ma_partie", 0);
if (!save || !save->nom) {
    fprintf(stderr, "Sauvegarde introuvable\n");
    freeSauvegarde(save);
    return;
}

// Utiliser save->diver, save->player_progress, etc.

freeSauvegarde(save);
```