# Installation

## Prérequis
- CMake 3.24 ou plus, Git et un compilateur C++20
- Une connexion Internet à la première configuration : SFML 3.1 et ses dépendances (FreeType, HarfBuzz…) sont téléchargées puis compilées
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
