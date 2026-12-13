# Format JSON

Le format `dungeon-map` sert à importer un donjon dans un jeu, ou à le faire enrichir par d'autres générateurs. Il est décrit par un [schéma JSON](https://github.com/christophedlr-ia/Dungeon-Generator/blob/main/schema/dungeon-map.schema.json), utilisable pour valider un fichier.

## Exporter
Bouton **Exporter** ou touche `E` : le fichier va dans `~/Dungeon-Generator`. En ligne de commande, sans fenêtre :

```sh
dungeon-generator --export donjon.json BM-ABC
dungeon-generator --export - BM-ABC | autre-generateur
```

Un fichier existant n'est jamais écrasé, car il peut contenir le travail d'autres générateurs.

## Principe

```json
{
  "format": "dungeon-map",
  "version": 1,
  "base": { },
  "layers": {
    "exemple.monstres": { },
    "exemple.serrures": { }
  }
}
```

- `base` : le donjon, écrit par Dungeon-Generator. C'est le point de départ obligatoire.
- `layers` : une couche par générateur qui passe ensuite, dans n'importe quel ordre.

## Règles pour un générateur
1. **Ne jamais modifier `base`.**
2. **N'écrire que dans sa couche**, sous une clé unique et stable (`auteur.nom`, en minuscules, chiffres, points et tirets). Relancé, il remplace sa propre couche.
3. **Recopier le reste tel quel**, y compris les champs et les couches inconnus.
4. **N'exiger aucune autre couche.** Il peut en lire une, par exemple pour accrocher une lumière à une torche, mais doit fonctionner sans elle : c'est ce qui rend l'ordre indifférent.
5. **Désigner les éléments par leur `id`**, qui ne change jamais. Un objet peut disparaître de sa couche : un lien vers lui est alors une anomalie à signaler, pas une erreur.

Deux couches peuvent donc poser un objet sur la même case, ou donner une même propriété à une salle : c'est le jeu qui choisit.

## Repère
L'origine est en haut à gauche, `x` va vers la droite et `y` vers le bas. L'unité est la case : la case `[3, 5]` couvre `x` de 3 à 4 et `y` de 5 à 6, son centre est `(3.5, 5.5)`.

## La base

| Champ | Contenu |
|---|---|
| `generator`, `name` | Générateur et version ; nom du donjon |
| `seed` | Graine : `code` complet, `algorithm` (plusieurs, séparés par `+`, pour un hybride), `size`, `text` ; voir [Cartes faites à la main](#cartes-faites-à-la-main) |
| `entrance`, `boss` | Salle et case de l'entrée (le point de départ) et de la salle du trône ; `null` s'il n'y en a pas |
| `grid` | La carte, case par case |
| `rooms`, `corridors`, `doors` | Salles, couloirs et portes |

La base se limite à la structure du donjon. Le mobilier, la décoration et les lumières visibles à l'écran ne sont **pas** exportés : ils ne servent qu'à l'aperçu, et meubler le donjon revient aux générateurs suivants.

### `grid`
`tiles[y][x]` donne la nature de la case, dont `legend` précise le type et si l'on peut y marcher :

| Caractère | Type | Praticable |
|---|---|---|
| espace | `rock` : roche pleine | non |
| `#` | `wall` : roche au contact du sol | non |
| `.` | `room` : sol de salle | oui |
| `:` | `corridor` : sol de couloir | oui |
| `~` | `water` : eau peu profonde, sur un sol de salle | oui |
| `=` | `water` : eau peu profonde, sur un sol de couloir | oui |

Le caractère `=` et sa légende, `{"type": "water", "walkable": true, "floor": "corridor"}`, n'apparaissent que dans les cartes qui ont un couloir inondé, ce qui n'arrive qu'en [retouchant la carte](Guide-utilisation#retoucher-la-carte-à-la-main). Le champ `floor` (`room` ou `corridor`) précise la nature du sol sous l'eau ; sans lui, l'eau est sur un sol de salle. Un lecteur qui ne connaît pas `floor` peut traiter `=` comme `~`.

Les murs ne sont pas décrits à part : `#` est simplement de la roche qui touche un sol, même par un coin.

Toutes les cases praticables sont reliées entre elles, sauf sur une [carte faite à la main](#cartes-faites-à-la-main). `rooms[y][x]` donne l'`id` de la salle, ou `-1`.

`smoothness`, facultatif, décrit l'aspect des murs autour de chaque case, un caractère par case : `0` droits, `1` arrondis, `2` grotte naturelle.

### Cartes faites à la main
Une carte peut contenir des éléments (portions, salles, couloirs) [placés par l'utilisateur](Guide-utilisation#construire-portion-par-portion), ou avoir été [retouchée case par case](Guide-utilisation#retoucher-la-carte-à-la-main) :
- sa graine ne suffit plus à la refaire : `code` finit par `*` (`BM-ABC*`) et `algorithm` par `+manual`. Partie d'une carte vierge, elle a pour `code` `MANUEL` et pour `algorithm` `manual` ;
- ces éléments ne sont pas forcément reliés au reste : certaines salles peuvent être inaccessibles depuis l'entrée, et des couloirs ne mener nulle part ;
- les `id` des salles, couloirs et portes peuvent avoir des trous : un `id` supprimé n'est jamais redonné. Seuls comptent leur unicité et leur stabilité ;
- elle peut contenir des incohérences laissées par l'utilisateur, par exemple une porte qui ne ferme aucun passage ou une salle coupée en deux. L'éditeur les signale sans les corriger : un jeu doit les tolérer.

### `rooms`
`id`, `role`, `label` (nom français), `shape`, `bounds`, `center` (case de sol la plus proche du milieu) et `area` (nombre de cases). Une salle peut aussi avoir `key` et `name`, l'identifiant et le nom choisis par l'utilisateur.

- Rôles : `entrance`, `boss`, `treasure`, `hall`, `crypt`, `library`, `ritual`, `ossuary`, `flooded`, `guard`, `grotto`.
- Formes : `rectangle`, `octagon`, `ellipse`, `diamond`, `cross`, `corner`, `tee`, `ring`, `composite`, `cave`, `polygon`, `ragged`.

### `corridors`
`from` ou `to` vaut `null` quand ce bout ne mène à aucune salle connue. C'est le cas des couloirs [ajoutés sur mesure](Guide-utilisation#salles-et-couloirs-sur-mesure), même s'ils touchent une salle : seule `grid` dit alors où ils mènent. Un couloir [dessiné case par case](Guide-utilisation#retoucher-la-carte-à-la-main) a pour bouts la salle qu'il touche à chaque extrémité, s'il y en a une ; sa salle supprimée, le bout passe à `null`. Un couloir coupé par une retouche (muré, raccourci) devient un ou plusieurs couloirs dont le bout coupé vaut `null` ; rouvert, il redevient le couloir d'origine. `path` suit donc toujours le sol : il est d'un seul tenant et ne passe jamais dans la roche. Un té ou une croix compte pour deux couloirs.

`id`, `from` et `to` (salles reliées), `width` et `path` (cases, du centre d'une salle à l'autre). Les passages secondaires d'un labyrinthe ne figurent que dans `grid`.

### `doors`
`id`, `type` (`wood` ou `iron`), `axis` (axe de l'ouverture), `cells` (cases occupées) et `rooms` (salles voisines).

## Une couche

| Champ | Contenu |
|---|---|
| `generator` | `name` et `version`, obligatoire |
| `seed` | Graine de ce générateur, facultative |
| `nextId` | Prochain `id` à donner : un `id` n'est jamais réutilisé, même après une suppression |
| `entities` | Objets posés sur la carte (monstres, meubles, lumières…) |
| `annotations` | Propriétés ajoutées aux éléments de la base : `rooms`, `corridors` ou `doors`, par `id` |
| `data` | Tout ce qui n'entre pas dans les autres champs |

Chaque objet de `entities` a un `id`, entier unique dans la couche, un `type`, et un centre `x`, `y`. Il peut aussi avoir `key` et `name` (identifiant et nom choisis par l'utilisateur), `source` (objet d'une autre couche dont il provient : `layer` et `id`), `cell` (case de sol), `room` (salle, ou `null`), `solid` (arrête les personnages), `size`, `rotation` (degrés, sens horaire) et `properties`, libre.

```json
"layers": {
  "exemple.monstres": {
    "generator": {"name": "Bestiaire", "version": "1.0"},
    "seed": "GOULES",
    "entities": [
      {"id": 0, "type": "ghoul", "x": 23.5, "y": 11.5, "room": 1, "properties": {"hp": 12}}
    ]
  },
  "exemple.serrures": {
    "generator": {"name": "Serrurier", "version": "1.0"},
    "annotations": {"doors": {"4": {"locked": true}}}
  }
}
```

### Couches connues

| Couche | Écrite par | Description |
|---|---|---|
| `furniture` | [Dungeon-Furniture](https://github.com/christophedlr-ia/Dungeon-Furniture) | mobilier et décoration : [format de la couche](https://github.com/christophedlr-ia/Dungeon-Furniture/blob/main/docs/couche-furniture.md) |

La bibliothèque [`dungeon-map`](https://github.com/christophedlr-ia/Dungeon-Map) lit et écrit ce format en C++, en respectant ces règles : `readMap` lit tout, `saveLayer` n'écrit qu'une couche.

## Lire le fichier dans un jeu
1. Vérifier `format` et `version`.
2. Construire la carte avec `base.grid`, puis placer les portes.
3. Appliquer les couches connues et ignorer les autres, ainsi que les champs et types inconnus.

## Versions
Un ajout (champ, rôle, forme…) garde le même numéro de `version`. Il n'augmente que si un lecteur existant ne peut plus lire le fichier.
