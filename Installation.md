# Installation

## Prérequis
- CMake 3.24 ou plus, Git et un compilateur C++20
- Une connexion Internet à la première configuration : SFML 3.1 et ses dépendances (FreeType, HarfBuzz…), nlohmann/json et les [bibliothèques de donjon](Bibliotheques) sont téléchargées puis compilées
- Sous Debian/Ubuntu, les bibliothèques de fenêtrage :

```sh
sudo apt install libx11-dev libxrandr-dev libxcursor-dev libxi-dev libudev-dev libgl1-mesa-dev
```

## Compiler et lancer

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/dungeon-generator           # donjon au hasard
./build/dungeon-generator BM-ABC    # donjon d'une graine précise
```

La première compilation est longue à cause de SFML. Les polices sont copiées dans `build/assets`.

Seul Linux a été essayé.

## Tests

```sh
ctest --test-dir build
```

Ce sont les tests de la génération ; chaque bibliothèque a les siens, dans son dépôt.

## Travailler aussi sur les bibliothèques

Les cloner à côté de Dungeon-Generator, puis :

```sh
cmake -S . -B build -DDG_LIBS_DIR=..
```

Voir [Bibliothèques](Bibliotheques).

## Mettre à jour un ancien dossier de compilation

Avant la version qui a déplacé les bibliothèques dans leurs propres dépôts, elles se trouvaient dans
`libs/`. Un dossier `build` configuré à cette époque y fait encore référence : il faut le
recréer.

```sh
rm -rf build
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
```
