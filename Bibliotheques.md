# Bibliothèques

Le socle commun à Dungeon-Generator et aux autres éditeurs de donjons est réparti en cinq
bibliothèques C++20, chacune dans son propre dépôt, avec ses tests, son `README` et ses versions.
Elles ont été extraites de Dungeon-Generator (anciennement dans `libs/`) avec leur historique.

```
dungeon-core ─┬─ dungeon-algo
              └─ dungeon-map ── dungeon-render ── dungeon-ui
```

| Bibliothèque | Contenu | Dépend de | Version utilisée |
|---|---|---|---|
| [Dungeon-Core](https://github.com/christophedlr-ia/Dungeon-Core) | Points, grilles, nombres aléatoires | | v0.1.0 |
| [Dungeon-Algo](https://github.com/christophedlr-ia/Dungeon-Algo) | Algorithmes de génération, utilisables hors des donjons | `core` | v0.2.0 |
| [Dungeon-Map](https://github.com/christophedlr-ia/Dungeon-Map) | Carte, [format JSON](Format-JSON), couches, retouches de la structure et anomalies | `core`, nlohmann/json | v0.2.0 |
| [Dungeon-Render](https://github.com/christophedlr-ia/Dungeon-Render) | [Affichage de la carte](Rendu) | `map`, SFML | v0.2.0 |
| [Dungeon-UI](https://github.com/christophedlr-ia/Dungeon-UI) | Fenêtre, menu, boîtes de dialogue, barre d'outils, tracé à la souris et document modifiable, base commune des éditeurs | `render` | v0.2.0 |

## À la compilation

CMake les télécharge depuis GitHub, à la version fixée dans `CMakeLists.txt` :

```cmake
include(cmake/DungeonLibs.cmake)
dg_use_library(Core v0.1.0)
dg_use_library(Algo v0.2.0)
dg_use_library(Map v0.2.0)
dg_use_library(Render v0.2.0)
dg_use_library(UI v0.2.0)
```

Quand plusieurs bibliothèques demandent la même, la première demande l'emporte : un programme les
demande donc toutes lui-même, de `Core` à `UI`, pour choisir leurs versions.
`cmake/DungeonLibs.cmake` est le même fichier dans tous les dépôts qui en ont besoin.

Pour travailler sur leurs sources en même temps que sur Dungeon-Generator, il suffit de les
cloner côte à côte et de donner leur dossier :

```
travail/
├── Dungeon-Core/
├── Dungeon-Algo/
├── Dungeon-Map/
├── Dungeon-Render/
├── Dungeon-UI/
└── Dungeon-Generator/
```

```sh
cmake -S . -B build -DDG_LIBS_DIR=..
cmake -S . -B build -DFETCHCONTENT_SOURCE_DIR_DUNGEON_MAP=../Dungeon-Map   # une seule
```

`-DDG_LIBS_URL=…` les télécharge depuis un autre endroit, par exemple un miroir.

## Faire évoluer une bibliothèque

1. Modifier la bibliothèque dans son dépôt, avec ses tests (`ctest` dans son propre dossier de
   compilation), en travaillant avec `-DDG_LIBS_DIR=..` depuis le programme qui en a besoin.
2. Augmenter sa version dans son `CMakeLists.txt` (`project(... VERSION ...)`) et dans l'exemple de
   son `README`, et décrire les changements dans la section *Versions* du `README`.
3. Si elle dépend d'une bibliothèque qui a changé, mettre à jour son `dg_use_library`.
4. Étiqueter la version (`git tag -a v0.3.0`) et la publier, branche et étiquette.
5. Mettre à jour les `dg_use_library` des programmes qui l'utilisent, puis vérifier qu'ils se
   compilent sans `DG_LIBS_DIR`.

Tant que la version est en `0.x`, une nouvelle version mineure peut demander des adaptations ;
elles sont signalées dans la section *Versions* du `README`. Une version publiée n'est jamais
déplacée.

Une graine doit toujours redonner le même donjon : les tirages de `dungeon-core` et l'ordre des
tirages des algorithmes de `dungeon-algo` ne changent jamais.

## Les programmes

| Programme | Rôle |
|---|---|
| [Dungeon-Generator](https://github.com/christophedlr-ia/Dungeon-Generator) | crée les donjons et leur structure, les retouche à la main, les exporte |
| [Dungeon-Furniture](https://github.com/christophedlr-ia/Dungeon-Furniture) | meuble et décore un donjon exporté, dans la couche `furniture` |
