# Guide d'utilisation

## Le menu

| Élément | Effet |
|---|---|
| **Graine** | Champ de saisie ; cliquer dedans sélectionne tout le texte. `Entrée` valide, `Échap` annule. |
| **Invoquer la graine** | Génère le donjon de la graine saisie (une graine vide en tire une au hasard). |
| **Copier la graine** | Place le code du donjon affiché dans le presse-papiers. |
| **Nouveau donjon** | Tire une nouvelle graine, avec l'algorithme et la taille en cours. |
| **+ Portion** | Génère une portion de donjon à placer soi-même : voir [ci-dessous](#construire-portion-par-portion). |
| **+ Salle**, **+ Couloir** | Ajoute une salle ou un couloir sur mesure : voir [ci-dessous](#salles-et-couloirs-sur-mesure). |
| **Carte vierge** | Part d'une carte sans rien, de la taille en cours. |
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

## Construire portion par portion
**+ Portion** (ou `P`) ouvre une fenêtre :

| Réglage | Effet |
|---|---|
| **Algorithme** | Un seul par portion |
| **Taille** | Petite, moyenne ou grande |
| **Salles** | Nombre souhaité, approché au mieux, ou automatique. Absent pour Cavernes, Bruit de Perlin, Bruit de Simplex, Diamond-Square et Fonction d'onde. |
| **Relancer** | Tire une autre portion avec les mêmes réglages |
| **Placer sur la carte** | Valide la portion |

L'aperçu se zoome à la molette et se déplace en glissant.

La portion validée suit ensuite la souris, dorée si elle peut être posée, rouge sinon :

| Commande | Effet |
|---|---|
| Clic gauche | Placer la portion |
| Clic droit (glisser), molette | Déplacer la carte, zoomer |
| `Échap` | Abandonner |

La carte s'agrandit du côté qu'il faut. Rien n'est relié automatiquement : une portion garde toujours au moins un mur entre elle et le reste.

Une portion ne reçoit une entrée ou une salle du trône que si la carte n'en a pas encore.

`Ctrl+Z` retire la portion en une fois, `Ctrl+Y` la remet. Après un nouveau donjon lancé par erreur, `Ctrl+Z` ramène aussi la carte construite à la main.

## Salles et couloirs sur mesure
**+ Salle** (ou `S`) et **+ Couloir** (ou `C`) ouvrent chacun leur fenêtre. Le placement se fait ensuite [comme pour une portion](#construire-portion-par-portion).

| Réglage | Salle | Couloir |
|---|---|---|
| **Type** | L'un des onze rôles | Taillé, arrondi ou naturel |
| **Forme** | L'une des douze formes, quel que soit le type | Droit, coude, baïonnette, té, croix ou sinueux |
| **Dimensions** | Largeur et hauteur, de 3 à 40 cases | Longueur jusqu'à 80 cases, largeur jusqu'à 5 |
| **Orientation** | Quarts de tour et miroir | Quarts de tour et miroir |

**Relancer** redessine ce qui est tiré au hasard : caverne, polygone, couloir sinueux, mobilier… Une salle trop petite pour sa forme devient un rectangle.

Un couloir peut ne mener nulle part. S'il touche une salle ou un autre couloir, il s'ouvre dessus : c'est ainsi que l'on relie soi-même les éléments. Aucune porte n'est ajoutée, et deux salles gardent toujours un mur entre elles.

## Raccourcis

| Commande | Effet |
|---|---|
| Molette | Zoom autour du curseur |
| Glisser | Déplacer la carte |
| `N` | Nouveau donjon |
| `P`, `S`, `C` | Ajouter une portion, une salle, un couloir |
| `Ctrl+Z`, `Ctrl+Y` | Annuler, rétablir |
| `E` | Exporter en JSON |
| `R` | Recentrer |
| `F11` | Plein écran |
| `Ctrl+A`, `Ctrl+C`, `Ctrl+V` | Dans le champ : tout sélectionner, copier, coller |

Les raccourcis `N`, `P`, `S`, `C`, `E`, `R`, `F11`, `Ctrl+Z` et `Ctrl+Y` sont inactifs pendant la saisie d'une graine.

## Limite connue
Sur un grand donjon vu en entier, certains noms de salles se chevauchent : il suffit de zoomer.
