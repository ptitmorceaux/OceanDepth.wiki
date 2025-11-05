## Anciens Problèmes de Génération et Solutions

Résumé des bugs / corrections apportés

---

### 1. Bug : Le chemin était parfois bloqué (diagonales)

*J'ai encore un peu de mal à bien capter la logique aled*

**Problème :**
C'est le bug que j'ai eu au "[Palier #2 bloqué](https://discord.com/channels/@me/1421570598055972935/1435375177868378203)".
L'ancienne fonction `Carve un chemin garanti` ne creusait qu'**une seule** case par rangée (`AT(m,r,c)`). Si le chemin généré aléatoirement partait en diagonale (par exemple de `(r, c)` à `(r+1, c+1)`), il ne garantissait pas que les cases "pont" `(r, c+1)` ou `(r+1, c)` soient ouvertes. Le joueur se retrouvait donc bloqué par un mur (`X`) qui avait été placé lors de la première étape de remplissage.

**Solution :**
La nouvelle logique (votre correctif) est bien plus robuste. Pour chaque étape `r` du chemin, elle ouvre 3 cases au lieu d'une :
1.  La case actuelle `(r, c)`.
2.  La case de destination sur la rangée suivante `(r+1, nc)`.
3.  Un "pont" aléatoire pour s'y rendre : soit `(r+1, c)` (Bas puis Côté) **OU** `(r, nc)` (Côté puis Bas).

Cela garantit à 100% que le joueur peut suivre le chemin, même s'il zigzague.

---

### 2. Bug : La carte changeait en fonction de la position du joueur `player.col` et non de `start_col` comme souhaité

**Problème :**
La fonction `build_tier` était appelée comme ceci :
`build_tier(player.tier, player.tier_seed, &map, player.col);`

Le problème est que la valeur de `player.col` (la position *actuelle* du joueur) pouvait changer entre le moment où le palier était créé et le moment où il était rechargé.

Si vous battiez le boss en `col=3` (générant le Palier 2 avec `start_col=3`), puis que vous bougiez en `col=1` avant de sauvegarder, au rechargement, le jeu tentait de régénérer le Palier 2 avec `start_col=1`. Ce simple changement de paramètre désynchronisait toute la séquence de génération aléatoire, car `trnd_int()` n'était pas appelé le même nombre de fois ou dans le même ordre.

**Solution :**
Le point de départ du palier ne doit pas être une donnée volatile.
- Un attribut `int start_col` a été rajouté à la structure `PlayerProgress`.
- Cette `start_col` est maintenant générée **une seule fois** (avec `trnd_int`) lors de la création du palier (quand on bat un boss) et est **sauvegardée** avec la `tier_seed`.
- `build_tier` reçoit maintenant cette `start_col` sauvegardée, garantissant une génération 100% identique à chaque chargement.

---

### 3. Bug : Les monstres/coffres réapparaissaient au chargement (`load()`)

**Problème :**
L'ancienne fonction `load()` ne chargeait que la position du joueur et la graine. Elle ne se souvenait pas des monstres tués ou des coffres ouverts. Au rechargement, `build_tier` régénérait la carte à l'identique, ce qui incluait de replacer tous les monstres et coffres à leur emplacement d'origine.

**Solution :**
Une "liste de changements" a été implémentée :
- **Structure :** Une `ClearedCell { int row; int col; }` a été créée pour stocker les coordonnées des cases vidées.
- **Stockage :** Un tableau `ClearedCell *cleared_cells` avec un compteur `cleared_count` a été ajouté à la structure `TierMap`.
- **Action :** Quand le joueur vide une case (monstre ou coffre), la fonction `mark_cell_as_cleared(&map, new_row, new_col)` est appelée pour ajouter ses coordonnées à cette liste.
- **Sauvegarde :** `savePlayerProgress` écrit maintenant `PlayerProgress`, puis le `cleared_count`, puis toutes les `cleared_cells` dans `save.dat`.
- **Chargement :** `loadPlayerProgress` lit tout : `PlayerProgress`, le `cleared_count`, puis alloue et remplit le tableau `cleared_cells` de la carte.
- **Reconstruction :** À la fin de `build_tier`, une nouvelle Étape 5 parcourt la liste `cleared_cells` chargée et force le type de ces cases à `ZONE_PATH`, garantissant qu'elles restent vides.