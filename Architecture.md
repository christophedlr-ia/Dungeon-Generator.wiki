# Architecture

| Dossier | Contenu |
|---|---|
| `src/core` | Générateur de nombres aléatoires et hachage |
| `src/gen` | Génération du donjon, **sans dépendance à SFML** (bibliothèque `dungeon-gen`) |
| `src/render` | Dessin du donjon et animations |
| `src/ui` | Thème, champ de saisie et menu |
| `src/app` | Fenêtre, caméra et enchaînement des générations |
| `tests` | Tests de la génération |

Dans `src/gen`, `Generator.cpp` enchaîne les étapes déclarées dans `Steps.hpp` : `Layout.cpp` (salles), `Corridors.cpp` (couloirs et portes), `Furnish.cpp` (rôles, mobilier et nom). `Export.cpp` écrit le donjon au [format JSON](Format-JSON), décrit par `schema/dungeon-map.schema.json`.

L'interface est en français ; le code, les commentaires et les commits sont en anglais.

## Génération en arrière-plan
`Application::request()` enregistre la demande. La génération et le dessin tournent dans un `std::async` pendant que la carte se voile ; seul l'envoi de la texture se fait dans le fil principal. Si une nouvelle demande arrive entre-temps, le résultat devenu inutile est jeté.

## Tests
Le test génère 1 295 donjons et vérifie pour chacun que :
- le code de la graine redonne le même donjon ;
- toutes les cases de sol sont accessibles ;
- il y a une entrée, une salle du trône et au moins un trésor.

Il vérifie aussi que toutes les formes et toutes les largeurs de couloir apparaissent. Pour voir un plan en texte :

```sh
./build/generator-test --show BM-ABC
```

## Étendre

**Une forme de salle**
1. L'ajouter à `Shape`, mettre à jour `ShapeCount` (`Dungeon.hpp`) et son nom (`Dungeon.cpp`).
2. La dessiner dans `buildShape()` et la rendre possible dans `randomShape()` (`Shapes.cpp`).
3. Si ses murs sont courbes, l'ajouter au lissage dans `addRoom()` (`Layout.cpp`).

**Un algorithme**
1. L'ajouter à `Algorithm` et sa lettre à `AlgorithmLetters`, et mettre à jour `AlgorithmCount` (`Seed.hpp`, `Seed.cpp`), ainsi que son nom (`Dungeon.cpp`).
2. Écrire une fonction `layout…` qui pose les salles et renvoie de quoi toutes les relier, et l'appeler dans `generate()`.
3. Ajouter sa description dans `Panel.cpp` ; le bouton et les tests suivent tout seuls.

**Un meuble**
1. L'ajouter à `PropKind` et le placer dans `Furnisher` (`Furnish.cpp`).
2. Le peindre dans `paintProp()` (`Props.cpp`).
3. Lui donner un identifiant JSON dans `id()` et, s'il arrête les personnages, l'ajouter à `isSolid()` (`Export.cpp`).

Formes, rôles et algorithmes ont aussi leur identifiant dans `Export.cpp`.

Ces changements modifient les donjons des graines existantes : voir [Graines](Graines).
