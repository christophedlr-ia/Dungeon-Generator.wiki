# Rendu

Aucune image n'est chargée : seules deux polices libres (*Pirata One* et *Almendra*, licence OFL) sont fournies.

## L'image du donjon
Le donjon est dessiné une fois pour toutes par le processeur (`Baker`), sur plusieurs fils d'exécution et sans bloquer la fenêtre. Une case fait 32 pixels, moins si la carte graphique limite la taille des textures.

1. **Masque** : chaque pixel est sol ou roche. Les murs sont droits, arrondis ou déchiquetés selon la salle.
2. **Distances** au mur et au sol le plus proche, pour les ombres au pied des murs et le fondu de la roche vers le noir.
3. **Lumière** : pour chaque flamme, des rayons vérifient que rien ne la masque. Les murs arrêtent donc la lumière.
4. **Surfaces** : dalles, pavés, planches, terre, briques, mousse, fissures et eau, à base de bruit et de cellules de Voronoï.
5. **Mobilier et portes** : peints par `Painter` à partir de formes simples anticrénelées.
6. **Éclairage**, puis ajout de ce qui brille de soi-même (cercle de runes, champignons, or).

## Les animations
`Effects` dessine par-dessus, à chaque image : flammes, halos, brume, braises et assombrissement des bords. Elles sont décoratives et ne dépendent pas de la graine.
