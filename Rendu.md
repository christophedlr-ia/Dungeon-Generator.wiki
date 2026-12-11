# Rendu

Aucune image n'est chargée : seules deux polices libres (*Pirata One* et *Almendra*, licence OFL) sont fournies.

Le rendu se trouve dans la bibliothèque [`render`](https://github.com/christophedlr-ia/Dungeon-Generator/tree/main/libs/render), commune à tous les éditeurs. Elle demande une carte graphique gérant les shaders.

## Préparer les images
Le processeur prépare les images sur plusieurs fils d'exécution et sans bloquer la fenêtre (`dg::render`). Une case fait 32 pixels, moins si la carte graphique limite la taille des textures.

1. **Murs** (`Walls`) : chaque point est sol ou roche. Les murs sont droits, arrondis ou déchiquetés selon la salle.
2. **Sol et murs** (`Ground`) : les distances au mur et au sol le plus proche donnent les ombres au pied des murs et le fondu de la roche vers le noir. Dalles, pavés, planches, terre, briques, mousse, fissures et eau sont faits de bruit et de cellules de Voronoï.
3. **Lumière** (`LightMap`) : pour chaque flamme, des rayons vérifient que rien ne la masque. Les murs arrêtent donc la lumière. Une carte sans aucune lumière s'affiche en plein jour.
4. **Mobilier et portes** (`Sprite`) : une image par objet, peinte par `Painter` à partir de formes simples anticrénelées.

## Assembler à l'écran
À chaque image, la carte graphique superpose le sol, les portes et les objets, applique la lumière, puis ajoute ce qui brille de soi-même (cercle de runes, champignons, or). C'est le rôle de `Scene` (`dg::scene`).

Une modification ne redessine que ce qu'elle concerne : déplacer un objet ne recalcule aucune image, déplacer une lumière ne recalcule que ses environs, et retoucher un mur ne redessine que les cases autour. Une carte retouchée garde son dessin : les murs naturels restent tirés de la graine d'origine, sans l'`*` final. Les portes sont gardées en mémoire, et seules les portes nouvelles ou modifiées sont repeintes.

## Les animations
`Effects` dessine par-dessus, à chaque image : flammes, halos, brume, braises et assombrissement des bords. Elles sont décoratives et ne dépendent pas de la graine.
