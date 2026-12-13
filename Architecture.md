# Architecture

| Dossier | Contenu |
|---|---|
| `src/gen` | Génération du donjon, **sans dépendance à SFML** (bibliothèque `dungeon-gen`) |
| `src/ui` | Menu du générateur |
| `src/app` | Fenêtre du générateur et enchaînement des générations |
| `tests` | Tests de la génération |

Dans `src/gen`, `Hybrid.cpp` assemble les donjons hybrides, `Portion.cpp` génère les portions et les place, `Element.cpp` dessine les salles et les couloirs sur mesure, `Edit.cpp` applique les outils de retouche (tracés, sélections, portes) et range le décor des cases touchées, et `Generator.cpp` enchaîne les étapes déclarées dans `Steps.hpp` : `Layout.cpp` (salles), `Corridors.cpp` (couloirs et portes), `Furnish.cpp` (rôles, mobilier et nom).

## Bibliothèques
Le socle commun aux éditeurs est réparti en cinq bibliothèques, chacune dans son propre dépôt, que CMake télécharge à une version fixe : voir [Bibliothèques](Bibliotheques).

| Bibliothèque | Contenu | Dépend de |
|---|---|---|
| [`dungeon-core`](https://github.com/christophedlr-ia/Dungeon-Core) | Points, grilles, nombres aléatoires | |
| [`dungeon-algo`](https://github.com/christophedlr-ia/Dungeon-Algo) | Algorithmes de génération, utilisables hors des donjons | `core` |
| [`dungeon-map`](https://github.com/christophedlr-ia/Dungeon-Map) | Carte, [format JSON](Format-JSON), couches, retouches de la structure et anomalies | `core` |
| [`dungeon-render`](https://github.com/christophedlr-ia/Dungeon-Render) | [Affichage de la carte](Rendu) | `map`, SFML |
| [`dungeon-ui`](https://github.com/christophedlr-ia/Dungeon-UI) | Fenêtre, menu, boîtes de dialogue, barre d'outils, tracé à la souris et document modifiable, base commune des éditeurs | `render` |

L'interface est en français ; le code, les commentaires et les commits sont en anglais.

## Génération en arrière-plan
`Application::request()` enregistre la demande. La génération et le dessin tournent dans un `std::async` pendant que la carte se voile ; seul l'envoi à la carte graphique se fait dans le fil principal. Si une nouvelle demande arrive entre-temps, le résultat devenu inutile est jeté.

Placer une portion, annuler et rétablir passent par le même chemin, mais sans voile : l'ancienne carte reste affichée jusqu'à ce que la nouvelle soit prête.

Les trois fenêtres d'ajout (`src/ui`) dérivent de `ElementDialog`, qui gère l'aperçu et la validation ; ce qu'elles produisent est placé de la même façon.

## Retouches
`StructureEditor` (`src/app`) gère la barre d'outils, l'aperçu et les anomalies. Chaque retouche passe par `Application`, qui la garde pour l'annulation avec la zone touchée. Elle s'applique directement, sans arrière-plan : seules les cases de cette zone sont redessinées (`Scene::refresh`) et ré-éclairées (`LightMap::refresh`), en quelques millisecondes même sur une grande carte, contre près de deux secondes pour tout redessiner.

Dans [`dungeon-map`](https://github.com/christophedlr-ia/Dungeon-Map), `Edit.hpp` modifie les cases (`setFloor`, `setRock`, `removeWall`, `openingAt`), les portes (`addDoor`, `fitDoor`) et agrandit la carte (`growToHold`). `tidy` met ensuite à jour ce qui découle des cases (salles, tracés des couloirs) sans rien relier ni créer. `findMapAnomalies` relève les incohérences, que l'éditeur affiche sans les corriger.

## Tests
Le test génère 1 295 donjons et vérifie pour chacun que :
- le code de la graine redonne le même donjon ;
- toutes les cases de sol sont accessibles ;
- il y a une entrée, une salle du trône et au moins un trésor.

Il vérifie aussi environ 350 donjons hybrides, dont toutes les paires d'algorithmes. Pour une partie des donjons, il relit le JSON exporté.

Un second test vérifie plus de mille portions : d'un seul tenant, avec le bon nombre de salles, et placées sans rien perdre ni relier. Il vérifie aussi les salles et les couloirs sur mesure, dans toutes leurs formes.

Un troisième test applique chaque outil de retouche à des donjons de tous les algorithmes et à des cartes vierges : identifiants fixes et jamais redonnés, agrandissement, export relu à l'identique, anomalies signalées.

Enfin, le premier vérifie que toutes les formes et toutes les largeurs de couloir apparaissent. Chaque bibliothèque a ses propres tests, dans son dépôt. Pour voir un plan en texte :

```sh
./build/generator-test --show BM-ABC
```

## Étendre

**Une forme de salle**
1. L'ajouter à `Shape`, mettre à jour `ShapeCount`, son nom et son identifiant JSON (`Map.hpp` et `Map.cpp`, dans [`dungeon-map`](https://github.com/christophedlr-ia/Dungeon-Map)), puis publier une nouvelle version de la bibliothèque (voir [Bibliothèques](Bibliotheques#faire-évoluer-une-bibliothèque)).
2. La dessiner dans `buildShape()` et la rendre possible dans `randomShape()` (`Shapes.cpp`).
3. Si ses murs sont courbes, l'ajouter au lissage dans `addRoom()` (`Layout.cpp`).

**Un algorithme**
1. L'ajouter à `Algorithm` et sa lettre à `AlgorithmLetters`, et mettre à jour `AlgorithmCount` (`Seed.hpp`, `Seed.cpp`), ainsi que son nom et son identifiant JSON (`Dungeon.cpp`).
2. Écrire une fonction `layout…`, à partir des algorithmes de [`dungeon-algo`](https://github.com/christophedlr-ia/Dungeon-Algo), qui pose les salles et renvoie de quoi toutes les relier, et l'appeler dans `generate()`.
3. Ajouter sa description dans `Panel.cpp` ; le bouton et les tests suivent tout seuls.

**Un meuble**
1. L'ajouter **à la fin** de `PropKind`, mettre à jour `PropKindCount`, et lui donner un identifiant et un nom (`Decor.hpp` et `Decor.cpp`, dans [`dungeon-map`](https://github.com/christophedlr-ia/Dungeon-Map)).
2. Le peindre dans `paintProp()` (`Props.cpp`, dans [`dungeon-render`](https://github.com/christophedlr-ia/Dungeon-Render)), publier les deux bibliothèques et mettre à jour les versions dans `CMakeLists.txt` (voir [Bibliothèques](Bibliotheques#faire-évoluer-une-bibliothèque)).
3. Le placer dans `Furnisher` (`Furnish.cpp`). Un objet est placé au centre de sa case ; `prop()` décale de lui-même la table, qui tient sur deux cases, au milieu des deux, là où `dungeon-render` la dessine.
4. Pour qu'on puisse aussi le poser dans [Dungeon-Furniture](https://github.com/christophedlr-ia/Dungeon-Furniture), l'ajouter à son catalogue.

Ces changements modifient les donjons des graines existantes : voir [Graines](Graines).
