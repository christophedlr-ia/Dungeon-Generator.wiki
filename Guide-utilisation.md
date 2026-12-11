# Guide d'utilisation

## Le menu

| Élément | Effet |
|---|---|
| **Graine** | Champ de saisie ; cliquer dedans sélectionne tout le texte. `Entrée` valide, `Échap` annule. |
| **Invoquer la graine** | Génère le donjon de la graine saisie (une graine vide en tire une au hasard). |
| **Copier la graine** | Place le code du donjon affiché dans le presse-papiers. |
| **Nouveau donjon** | Tire une nouvelle graine, avec l'algorithme et la taille en cours. |
| **Algorithme**, **Taille** | Régénèrent aussitôt, avec le même texte de graine. |
| **Hybride** | Mélange plusieurs algorithmes : voir [ci-dessous](#donjons-hybrides). |
| **Registre** | Dimensions de la carte, nombre de salles, de formes, de couloirs (par largeur), de portes et de trésors. |
| **Noms** | Affiche ou masque les noms sur la carte. |
| **Recentrer** | Montre tout le donjon. |
| **Exporter** | Enregistre la structure du donjon affiché (sans mobilier ni lumières) en JSON dans `~/Dungeon-Generator`, sans jamais écraser un fichier : voir [Format JSON](Format-JSON). |

Survoler une salle affiche son nom, sa forme et ses dimensions en cases.

## Donjons hybrides
Le bouton **Hybride** permet de choisir plusieurs algorithmes, chacun avec sa taille :

| Action sur un algorithme | Effet |
|---|---|
| Clic | Petit, puis moyen, puis grand, puis retiré |
| Clic droit | Retiré |

La lettre `P`, `M` ou `G` sur le bouton rappelle la taille choisie. Il reste toujours au moins un algorithme.

La **taille globale** n'est pas une limite : la carte s'agrandit autant qu'il le faut. Elle ne fait que resserrer ou agrandir un peu chaque plan ([détails](Generation#donjons-hybrides)).

## Raccourcis

| Commande | Effet |
|---|---|
| Molette | Zoom autour du curseur |
| Glisser | Déplacer la carte |
| `N` | Nouveau donjon |
| `E` | Exporter en JSON |
| `R` | Recentrer |
| `F11` | Plein écran |
| `Ctrl+A`, `Ctrl+C`, `Ctrl+V` | Dans le champ : tout sélectionner, copier, coller |

Les raccourcis `N`, `E`, `R` et `F11` sont inactifs pendant la saisie d'une graine.

## Limite connue
Sur un grand donjon vu en entier, certains noms de salles se chevauchent : il suffit de zoomer.
