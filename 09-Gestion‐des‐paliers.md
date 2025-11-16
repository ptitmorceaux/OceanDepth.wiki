<html>
<body>
<h1>1. Structure générale d’un palier</h1>
<p>Un palier (« Tier ») est une grille verticale composée de <strong>3 colonnes fixes</strong> et d’une hauteur variable.</p>
<ul>
<li>
<p>La hauteur augmente avec la profondeur.</p>
</li>
<li>
<p>Chaque case peut être : chemin, obstacle, trésor, monstre, boss, marchand, zone de bulles…</p>
</li>
<li>
<p>Une graine RNG propre au palier permet de reconstruire exactement la même carte à partir d’une sauvegarde.</p>
</li>
</ul>
<hr>
<h1>2. Processus de génération d’un palier</h1>
<h3>2.1 Détermination de la hauteur</h3>
<p>Plus le joueur descend, plus les paliers deviennent longs.<br>
La hauteur minimale est 6, puis elle s’étire automatiquement selon la difficulté.</p>
<hr>
<h3>2.2 RNG locale &amp; Seed</h3>
<p>Chaque palier utilise une <strong>graine dédiée</strong>, enregistrée dans la sauvegarde.</p>
<ul>
<li>
<p>Même seed → même carte</p>
</li>
<li>
<p>Sauvegarde cohérente même après redémarrage</p>
</li>
<li>
<p>Nouveau palier → nouveau seed</p>
</li>
</ul>
<p>C’est ce qui permet au jeu d’être procédural <strong>mais reproductible</strong>.</p>
<hr>
<h3>2.3 Remplissage brut de la carte</h3>
<p>Chaque case est d’abord remplie aléatoirement avec un type de zone.</p>
<p>Les pourcentages évoluent avec la profondeur :</p>

Zone | Effet de la profondeur
-- | --
Obstacles | augmentent
Trésors | diminuent
Marchands | augmentent légèrement
Bulles | augmentent
Chemins | comblent le reste


<p>Ainsi, plus on descend, plus les cartes sont dangereuses.</p>
<hr>
<h3>2.4 Création d’un « chemin garanti »</h3>
<p>Pour éviter les cartes impossibles, le jeu crée <strong>un chemin obligatoire</strong> du haut jusqu’au boss.</p>
<p>Logique :</p>
<ul>
<li>
<p>On part de la colonne de départ du joueur.</p>
</li>
<li>
<p>À chaque ligne :</p>
<ul>
<li>
<p>la case actuelle est forcée en « chemin » ;</p>
</li>
<li>
<p>une case en dessous est forcée en chemin ;</p>
</li>
<li>
<p>une case diagonale est aussi ouverte.</p>
</li>
</ul>
</li>
</ul>
<p>Résultat :</p>
<ul>
<li>
<p>Le joueur ne peut jamais se retrouver bloqué.</p>
</li>
<li>
<p>Le reste de la carte reste aléatoire.</p>
</li>
</ul>
<hr>
<h3>2.5 Placement du Boss</h3>
<p>La dernière ligne du chemin garanti contient toujours <strong>un boss</strong>.</p>
<p>Le boss apparaît dans la colonne que le chemin final a atteinte.</p>
<hr>
<h3>2.6 Apparition des monstres</h3>
<p>Après avoir sculpté le chemin :</p>
<ul>
<li>
<p>Le jeu parcourt toutes les cases « Chemin »</p>
</li>
<li>
<p>Une partie est transformée en « Monstre »</p>
</li>
<li>
<p>Le pourcentage augmente fortement avec la profondeur</p>
</li>
</ul>
<p>Plus on descend, plus les monstres deviennent fréquents.</p>
<hr>
<h3>2.7 Gestion des cases déjà nettoyées</h3>
<p>Le jeu garde une liste des cases déjà vidées (monstre tué, trésor pris, marchand parlé…).</p>
<p>Lorsqu’on recharge un palier :</p>
<ul>
<li>
<p>toutes les cases nettoyées redeviennent <strong>Chemin</strong> ;</p>
</li>
<li>
<p>elles ne redonnent jamais de loot une seconde fois.</p>
</li>
</ul>
<p>Cela rend chaque palier persistant et cohérent entre deux sessions.</p>
<hr>
<h1>3. Interaction du joueur avec les zones</h1>
<p>Quand le joueur entre dans une cellule, la zone s’active une seule fois.</p>
<hr>
<h3>3.1 Trésor</h3>
<p>Un trésor donne :</p>
<ul>
<li>
<p>perles (le plus courant)</p>
</li>
<li>
<p>un consommable</p>
</li>
<li>
<p>une arme</p>
</li>
<li>
<p>ou un bibelot (rare)</p>
</li>
</ul>
<p>La probabilité dépend de la profondeur.</p>
<p>Après ouverture :</p>
<ul>
<li>
<p>la case devient un chemin,</p>
</li>
<li>
<p>elle est marquée comme « nettoyée ».</p>
</li>
</ul>
<hr>
<h3>3.2 Bulles</h3>
<p>Les bulles sont une zone de récupération :</p>
<ul>
<li>
<p>oxygène restauré à 100%</p>
</li>
<li>
<p>fatigue légèrement augmentée mais plafonnée</p>
</li>
</ul>
<p>Case ensuite vidée.</p>
<hr>
<h3>3.3 Marchand</h3>
<p>Un marchand offre 3 achats :</p>
<ul>
<li>
<p>consommable (peu cher)</p>
</li>
<li>
<p>arme</p>
</li>
<li>
<p>bibelot (cher)</p>
</li>
</ul>
<p>La rareté maximale dépend de la profondeur du joueur.</p>
<p>Le marchand disparaît après interaction et ne réapparaît pas.</p>
<hr>
<h3>3.4 Monstres</h3>
<p>Quand on entre sur une case « Monstre » :</p>
<ul>
<li>
<p>un combat démarre,</p>
</li>
<li>
<p>les créatures sont générées selon un niveau de dangerosité dédié,</p>
</li>
<li>
<p>après la victoire, le joueur gagne :</p>
<ul>
<li>
<p>perles (selon profondeur),</p>
</li>
<li>
<p>un consommable.</p>
</li>
</ul>
</li>
</ul>
<p>La case est ensuite marquée nettoyée.</p>
<hr>
<h3>3.5 Boss</h3>
<p>Le boss fonctionne comme un monstre, mais avec :</p>
<ul>
<li>
<p>dangerosité max,</p>
</li>
<li>
<p>perles doublées,</p>
</li>
<li>
<p>un consommable,</p>
</li>
<li>
<p>un bibelot garanti.</p>
</li>
</ul>
<p>Après victoire :</p>
<ul>
<li>
<p>le palier suivant est généré,</p>
</li>
<li>
<p>fatigue remise à zéro,</p>
</li>
<li>
<p>le joueur réapparaît en haut,</p>
</li>
<li>
<p>un nouveau seed est assigné.</p>
</li>
</ul>
<hr>
<h1>4. Affichage de la carte (logique)</h1>
<p>L’affichage montre :</p>
<ul>
<li>
<p>l’emplacement du joueur,</p>
</li>
<li>
<p>les icônes des zones :</p>
<ul>
<li>
<p>boss, trésor, monstre, bulles, marchand, rochers…</p>
</li>
</ul>
</li>
<li>
<p>un biome aléatoire (purement cosmétique)</p>
</li>
<li>
<p>un niveau de danger (progressif avec la profondeur)</p>
</li>
</ul>
<p>Cet affichage est réactif :<br>
il se met à jour après chaque action du joueur.</p>
<hr>
<h1>5. Initialisation depuis la sauvegarde</h1>
<p>Lorsque la partie reprends :</p>
<ul>
<li>
<p>la graine du palier est rechargée → la carte est recréée identiquement,</p>
</li>
<li>
<p>les cases nettoyées sont remises en chemin,</p>
</li>
<li>
<p>la position du joueur est restaurée.</p>
</li>
</ul>
<p>Si un combat était en cours, le jeu relance directement le combat sans repasser par l’exploration.</p>
<hr>
<h1>6. Cycle complet d’un palier</h1>
<ol>
<li>
<p>Génération selon seed, difficulté, hauteur.</p>
</li>
<li>
<p>Création du chemin garanti.</p>
</li>
<li>
<p>Placement du boss.</p>
</li>
<li>
<p>Spawn des monstres.</p>
</li>
<li>
<p>Application des cases nettoyées.</p>
</li>
<li>
<p>Exploration par le joueur.</p>
</li>
<li>
<p>Zones déclenchées au passage.</p>
</li>
<li>
<p>Boss vaincu → nouveau palier.</p>
</li>
</ol>
</html>