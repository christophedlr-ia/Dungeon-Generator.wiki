# Génération

`generate()` est une fonction pure : une graine en entrée, un donjon en sortie. Le donjon est une grille de cases (roche, salle, couloir), avec une marge de roche tout autour.

1. [Placer les salles](#1-placer-les-salles) et décider lesquelles relier
2. [Ajouter des boucles](#2-ajouter-des-boucles)
3. [Creuser les couloirs](#3-creuser-les-couloirs)
4. [Poser les portes](#4-poser-les-portes)
5. [Donner un rôle aux salles](#5-donner-un-rôle-aux-salles)
6. [Meubler et éclairer](#6-meubler-et-éclairer)

Un [donjon hybride](#donjons-hybrides) répète les étapes 1 à 3 pour chacun de ses algorithmes.

## 1. Placer les salles

### Partition (`B`)
Découpage binaire (BSP) : la carte est coupée en deux récursivement, jusqu'à des zones d'au moins 11 cases de côté. Presque chaque zone reçoit une salle. En remontant, on relie les deux salles les plus proches de chaque paire de moitiés. Donne un plan ordonné.

### Dispersion (`D`)
Des salles sont posées au hasard si la place est libre, les grandes d'abord. Un arbre couvrant minimal (Prim) les relie ensuite au plus court. Donne un plan irrégulier.

### Cavernes (`C`)
Quelques salles bâties sont posées, puis un automate cellulaire creuse des grottes dans le reste : du bruit, lissé en cinq passes. Les grottes de moins de 26 cases sont rebouchées. Le tout est relié par un arbre couvrant minimal et des galeries sinueuses, sans portes.

### Voronoï (`V`)
Des sites sont tirés au hasard et chaque case rejoint le plus proche : la carte devient un diagramme de Voronoï. Une relaxation de Lloyd (chaque site va au centre de sa région) évite les régions trop inégales. Les bords de chaque région deviennent des murs et l'intérieur une salle polygonale, sauf quelques régions laissées en roche, surtout au bord de la carte. Les salles sont reliées par un arbre couvrant minimal. Donne un plan dense, aux murs obliques.

### Marche aléatoire (`R`)
Un marcheur creuse en titubant (*drunkard's walk*). Pour une salle, il repart plusieurs fois du même point et avance au hasard : il en sort une pièce aux murs déchiquetés. Pour un couloir, il garde une vague direction : la moitié de ses pas la suivent, presque tous les autres partent de côté. S'il aboutit dans la roche, assez loin du reste, il y creuse une nouvelle salle ; sinon, la tentative est oubliée. Comme chaque couloir part d'une salle existante, tout est relié d'office. Donne un plan chaotique, aux airs de ruines.

### Labyrinthe de Prim (`L`)
Les salles sont posées d'abord, puis un labyrinthe remplit la roche qui reste. L'algorithme de Prim, en version aléatoire, part d'une case et ajoute sans cesse un passage tiré au hasard parmi ceux qui bordent le labyrinthe déjà creusé. Il en sort de nombreux culs-de-sac, et un seul chemin entre deux points.

Les liaisons entre salles empruntent ensuite le labyrinthe : percer un mur coûte très cher, donc c'est rare. Cela crée tout de même quelques raccourcis. Enfin, toute partie du labyrinthe restée isolée est raccordée. Les passages font 1 case de large, ou 2 pour environ un donjon sur trois.

### Bruit de Perlin (`N`)
Des salles bâties sont posées d'abord. Un bruit de Perlin à deux octaves donne ensuite un relief à la carte : les hauteurs restent en roche et les creux deviennent des grottes. Dans la plupart d'entre elles, les points les plus profonds forment un lac. Le relief remonte près des bords, pour que les grottes ne soient pas coupées net. Les grottes de moins de 18 cases sont rebouchées. D'autres salles bâties occupent enfin la roche restée libre, et le tout est relié par un arbre couvrant minimal.

Les lacs évitent l'entrée, la salle du trône et les trésors, et laissent un passage à sec sur le trajet des couloirs. Le bruit est calculé en nombres entiers : des nombres à virgule pourraient donner des résultats différents d'une machine à l'autre.

### Fonction d'onde (`W`)
C'est le *Wave Function Collapse*. La carte devient une grille de tuiles de 6 × 6 cases : roche, couloir, ou morceau de salle. Chaque côté d'une tuile est un mur, un passage (étroit, moyen ou large) ou une ouverture sur la suite de la salle, et deux tuiles voisines doivent s'accorder.

Au départ, chaque emplacement peut encore devenir n'importe quelle tuile. On choisit celui à qui il reste le moins de possibilités, on y tire une tuile au hasard (certaines sont plus fréquentes que d'autres), puis on retire autour tout ce qui ne s'accorde plus, de proche en proche. Si un emplacement n'a plus aucune possibilité, on revient en arrière et on écarte le dernier choix.

Comme les tuiles ne connaissent que leurs voisines, on tire à nouveau la carte (40 fois au plus) s'il y a trop peu de salles ou si l'une dépasse 10 tuiles. Les couloirs en boucle qui ne mènent à aucune salle sont rebouchés, et les parties restées isolées sont reliées au plus court. Donne un plan dense, aux grandes salles en L, en U ou en escalier.

### L-système (`S`)
Un L-système décrit la croissance d'une plante par réécriture d'un texte. On part de quelques bourgeons `A`, et chacun est remplacé, cinq fois de suite, par une règle tirée au hasard, par exemple `FR[+A][-A]FRA` :

| Symbole | Sens |
|---|---|
| `F` | avancer de 5 à 8 cases |
| `R` | placer une salle, si la place est libre |
| `+` `-` | tourner à droite, à gauche |
| `[` `]` | commencer, finir une branche |

Trois espèces existent, une par donjon : le buisson (branches face à face), la fougère (branches alternées) et la ronce (tiges sinueuses).

Le texte est ensuite dessiné à partir d'une salle centrale. Toutes les branches poussent en même temps, pour qu'aucune ne prenne la place des autres. Le tronc a de grandes salles et des couloirs de 3 cases, les branches des couloirs de 2 et les rameaux de 1. Une branche bloquée s'arrête, et de nouvelles pousses partent des salles existantes tant que le donjon est trop petit.

### Agrégation (`A`)
C'est l'agrégation limitée par diffusion (*diffusion-limited aggregation*, DLA), qui imite la croissance du corail ou du givre. Une première particule est figée au centre d'une grille lâche (un point toutes les 4 cases). D'autres apparaissent au hasard, errent, et se figent dès qu'elles touchent l'amas, jusqu'à en occuper 40 %. Les pointes attrapent plus de particules que les creux, d'où un réseau de branches.

Les salles se placent au cœur de l'amas, puis au bout des branches, puis ailleurs ; de plus petites comblent ensuite les vides. Environ 60 % sont des grottes, elles-mêmes formées par agrégation, à l'échelle de la case. Chaque salle rejoint sa voisine en remontant sa branche, et les branches restantes deviennent des culs-de-sac. Donne des galeries naturelles et ramifiées, sans portes.

### Grammaire générative (`G`)
Le donjon est une phrase dont chaque mot est une salle. On part d'une suite de quartiers `Q`, d'une antichambre `A` et du trône `b`, par exemple `QQQAb`. Chaque majuscule est remplacée par une règle tirée au hasard, jusqu'à ce qu'il n'en reste plus ; les crochets entourent une branche.

| Symbole | Se réécrit en |
|---|---|
| `Q` quartier | `F`, `N`, `S`, `W` ou `M` |
| `F` forteresse | `g[X]h[g]`, `gh[t]g` ou `h[g][X]g` |
| `N` nécropole | `c[o]c[X]`, `h[c][c]o` ou `c[ct]c` |
| `S` sanctuaire | `h[l]r[X]`, `l[rt]h` ou `r[l][l]h` |
| `W` quartier englouti | `f[X]h[f]`, `h[ft]f` ou `f[o]f` |
| `M` mine | `n[n]n[X]`, `n[nt]n` ou `n[o][n]n` |
| `X` annexe | `h`, `g`, `o` ou `n` |
| `A` antichambre | `g`, `r` ou `gh` |

Les minuscules sont les salles : `g` garde, `h` grande salle, `c` crypte, `o` ossuaire, `l` bibliothèque, `r` chambre rituelle, `f` salle engloutie, `n` grotte, `t` trésor, `b` trône. Chacune a ses propres formes et dimensions.

L'entrée est posée sur un côté de la carte, puis le chemin principal jusqu'au trône, puis les branches. Chaque salle se place près de celle qui la précède dans la phrase, ou d'une voisine si la place manque. D'autres quartiers s'ajoutent ensuite tant que le donjon est trop petit. Contrairement au L-système, qui dessine une plante, la grammaire donne un sens aux salles : les rôles viennent d'elle, et non de l'étape 5. Les boucles ne créent jamais de raccourci vers le trône ou un trésor.

### Bruit de Simplex (`X`)
Le bruit de Simplex est le successeur de celui de Perlin, du même auteur. Il s'appuie sur une grille de triangles au lieu de carrés, ce qui évite les directions privilégiées. Il sert ici deux fois :

- **Les grottes** sont les sommets d'un premier relief (les 14 % les plus hauts, à partir de 20 cases).
- **Les galeries** suivent les courbes de niveau zéro d'un second relief, là où le bruit change de signe. Elles serpentent donc entre bosses et creux, avec une largeur irrégulière, et se referment souvent en boucles.

Des salles bâties s'intercalent entre les grottes. Un arbre couvrant minimal relie le tout en empruntant les galeries, puis celles restées isolées sont raccordées. Comme pour Perlin, le calcul se fait en nombres entiers. Donne un réseau de galeries naturelles, sans portes.

### Backtracking récursif (`T`)
C'est l'autre grand algorithme de labyrinthe. Il avance d'une case à l'autre dans une direction tirée au hasard tant qu'il reste une case libre à côté. Bloqué, il revient sur ses pas (*backtracking*) jusqu'au dernier embranchement inexploré, puis repart. Le retour se fait avec une pile plutôt que par de vrais appels récursifs.

Les salles, les liaisons et la largeur des passages suivent les mêmes règles que pour le [labyrinthe de Prim](#labyrinthe-de-prim-l) ; seul le dédale change. Prim progresse dans toutes les directions à la fois et laisse beaucoup de petits culs-de-sac. Le backtracking suit un chemin aussi loin que possible : il donne de longs couloirs tortueux, avec moins d'embranchements, où une erreur coûte un long détour.

### Diamond-Square (`Q`)
Cet algorithme fabrique un terrain fractal. On part d'une grille de hauteurs tirées au hasard, avec un point toutes les 16 cases, puis on comble les trous en divisant chaque fois l'écart par deux :

1. **Étape du diamant :** le centre de chaque carré prend la moyenne de ses quatre coins, plus un écart aléatoire.
2. **Étape du carré :** le milieu de chaque côté prend la moyenne de ses voisins, plus un écart aléatoire.

L'écart aléatoire diminue à chaque tour : les premiers dessinent les collines, les derniers les détails.

Les vallées (le tiers le plus bas) deviennent des grottes, et leurs fonds des lacs dans environ 60 % d'entre elles. Une vallée de plus de 130 cases est rabotée par le haut jusqu'à se séparer en grottes plus petites. Les salles bâties cherchent d'abord les plateaux, puis se contentent des pentes. Le tout est relié par un arbre couvrant minimal : galeries naturelles d'une grotte à l'autre, couloirs et portes pour les salles bâties.

### Formes
Rectangle, octogone, ellipse, losange, croix, équerre, té, anneau, composite, caverne, polygone (Voronoï seulement) et irrégulière (marche aléatoire seulement). Le tirage dépend de la place disponible : un anneau demande au moins 9 cases de côté. Seule la plus grande partie connexe est gardée ; en dessous de 14 cases, la salle redevient un rectangle.

## 2. Ajouter des boucles
Un arbre obligerait à revenir sans cesse sur ses pas. Quelques liaisons entre salles proches sont donc ajoutées, au plus une pour cinq salles (et au moins une tentée).

## 3. Creuser les couloirs
Chaque liaison suit le chemin le moins coûteux (Dijkstra) d'un centre de salle à l'autre. Avec la marche aléatoire, le L-système et l'agrégation, cela ne concerne que les boucles ; avec la fonction d'onde, que les boucles et les parties isolées. Les coûts façonnent le tracé :

| Situation | Effet |
|---|---|
| Couloir existant | Bon marché : les couloirs se rejoignent |
| Roche | Coût normal, plus élevé au ras des salles pour ne pas en abattre les murs |
| Salle tierce | Très cher : on ne la traverse qu'en dernier recours |
| Virage | Cher, donc des couloirs droits, sauf s'ils sont sinueux |

Hors labyrinthe, un couloir fait 1 case de large (45 %), 2 (35 %) ou 3 (20 %). Dans les cavernes, les bruits de Perlin et de Simplex, l'agrégation et la marche aléatoire, ils sont sinueux ; ailleurs, un quart le sont.

## 4. Poser les portes
Une porte n'est posée qu'à l'entrée d'une salle bâtie, si l'ouverture fait au plus 3 cases entre deux murs. 80 % des ouvertures valides en reçoivent une, dont un quart de grilles en fer.

## 5. Donner un rôle aux salles
Avec la grammaire générative, les rôles sont déjà connus. Pour les autres algorithmes :

- **Entrée** : la salle la plus éloignée, à pied, d'une salle tirée au hasard.
- **Salle du trône maudit** : loin de l'entrée, en favorisant les grandes salles.
- **Trésor** : dans les culs-de-sac ; à défaut, dans la salle la moins reliée. Plus le donjon est grand, plus il peut y en avoir.
- **Autres** : grande salle, crypte, bibliothèque interdite, chambre rituelle, ossuaire, salle engloutie, salle de garde ou grotte, au hasard.

## 6. Meubler et éclairer
Le mobilier dépend du rôle et laisse libres les cases du tracé des couloirs. Les torches s'accrochent aux murs, avec une couleur propre au rôle :

| Rôle | Lumière |
|---|---|
| Salle du trône | Rouge |
| Crypte | Verte |
| Chambre rituelle | Violette |
| Trésor | Dorée |
| Salle engloutie | Turquoise |
| Autres | Orangée |

Des détails (toiles d'araignée, os, gravats, sang) sont enfin semés un peu partout.

## Portions
Une [portion](Guide-utilisation#construire-portion-par-portion) suit les étapes 1 à 6 avec un seul algorithme, puis elle est rognée à 5 cases de roche autour du sol. Quand un nombre de salles est demandé, le plan est tiré jusqu'à douze fois, sur une surface qui grandit de 20 % au plus s'il manque des salles ; le plus proche est gardé.

La placer copie ses cases dans la carte, agrandie au besoin, sans rien creuser d'autre. Les salles déjà là gardent leur `id`.

## Donjons hybrides
Un hybride mélange plusieurs algorithmes, chacun avec sa taille.

1. **Générer chaque plan.** Chaque algorithme dessine ses salles et ses couloirs (étapes 1 à 3) sur sa propre carte.
2. **Les emboîter.** Le plus grand plan est posé d'abord. Chacun des suivants va là où la carte reste la plus compacte, à au moins 4 cases des autres. Les plans peuvent s'imbriquer.
3. **Les relier.** Les plans sont reliés au plus court, puis par quelques passages de plus entre salles proches. Les murs des labyrinthes sont percés le moins possible.
4. **Terminer.** Les étapes 4 à 6 portent sur tout le donjon : il n'a qu'une entrée et qu'une salle du trône. Les salles de la grammaire gardent leur rôle, sauf son entrée et son trône, qui deviennent une grande salle et une salle de garde.

La carte prend la place qu'il faut : aucun plan n'est coupé. La taille globale ne fait que resserrer ou agrandir les plans, tous dans la même proportion et de 20 % au plus, pour s'en rapprocher.
