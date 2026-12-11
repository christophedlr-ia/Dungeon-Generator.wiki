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
| **Carte vierge** | Part d'une carte sans rien, de la taille en cours, à remplir [à la main](#retoucher-la-carte-à-la-main) ou par portions. |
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

## Retoucher la carte à la main
La barre en haut de la carte donne cinq modes d'édition, aussi accessibles par les touches `1` à `5` ; `0` revient à la navigation. Les chiffres se lisent par leur place sur le clavier : sur un clavier AZERTY, inutile d'appuyer sur `Maj`.

| Mode | Outils |
|---|---|
| `1` Sols | Sol de salle (rejoint la salle touchée, sinon en crée une), sol de couloir (chaque tracé devient un couloir), effacer |
| `2` Murs | Ajouter un mur, retirer un mur (il devient le sol voisin), ouvrir un passage à travers un mur de 3 cases au plus |
| `3` Portes | Porte en bois ou en fer (elle s'ajuste au passage), retirer, modifier : matière, sens, largeur |
| `4` Nature | Inonder, assécher, murs taillés, arrondis ou naturels |
| `5` Sélection | Un rectangle à effacer, à remplir de sol de salle ou de couloir, à transformer en nouvelle salle, à inonder… et le rôle de la salle sélectionnée |

| Commande | Effet |
|---|---|
| Clic gauche maintenu | Dessiner plusieurs cases d'un coup ; le tracé compte pour une seule retouche |
| Clic droit (glisser), molette | Déplacer la carte, zoomer, comme hors édition |
| `Tab` | Outil suivant du mode |
| `Suppr` | Effacer la sélection, ou retirer la porte en cours de modification |
| `Échap` | Abandonner le tracé, la sélection ou la porte, puis quitter le mode |

Chaque outil montre ce qu'il va faire avant d'agir. Construire au-delà des bords agrandit la carte, sans que la vue bouge. Toutes les retouches s'annulent avec `Ctrl+Z` ; seules les cases touchées sont redessinées et ré-éclairées. En mode édition, la carte est un peu plus éclairée, pour que les zones sans torche restent visibles.

### Les murs
Un mur n'est pas enregistré à part : c'est une case de roche qui touche un sol, même par un coin. Ajouter un mur rend donc un sol à la roche, et en retirer un en fait un sol. Ouvrir un passage creuse tout droit à travers le mur jusqu'au sol d'en face : le passage fait partie de la salle si elle est des deux côtés, sinon c'est un couloir. Murs et sols ne peuvent ainsi jamais se contredire. Il n'existe pas de mur « mince » entre deux cases de sol voisines.

### Anomalies
Rien n'est relié ni corrigé à votre place : salles condamnées, passages secrets, impasses et zones isolées sont permis. Un couloir muré ou raccourci reste un couloir, qui mène nulle part de ce côté ; rouvert, il redevient le couloir d'origine. Ce qui semble incohérent est encadré de rouge et expliqué au survol, ou dans la ligne d'édition de la porte :

| Anomalie | Cause |
|---|---|
| Salle coupée | Une salle est coupée en plusieurs morceaux sans passage entre eux |
| Case égarée | Une case de salle n'appartient à aucune salle, ou une case de couloir à une salle |
| Porte dans la roche | Une porte est en tout ou partie dans la roche |
| Porte ouverte | Une porte ne ferme aucun passage : un sol la borde au lieu d'un mur |
| Portes superposées | Deux portes se chevauchent |
| Couloir interrompu | Le tracé d'un couloir est coupé, ou passe dans la roche |
| Salle disparue | Un couloir mène à une salle qui n'existe plus |

Le compteur de la barre donne leur nombre ; un clic dessus masque ou montre les cadres. Elles n'empêchent pas d'exporter.

## Raccourcis

| Commande | Effet |
|---|---|
| Molette | Zoom autour du curseur |
| Glisser | Déplacer la carte |
| `N` | Nouveau donjon |
| `P`, `S`, `C` | Ajouter une portion, une salle, un couloir |
| `1` à `5`, `0` | Mode d'édition : sols, murs, portes, nature, sélection ; navigation |
| `Tab`, `Suppr` | En édition : outil suivant ; effacer la sélection |
| `Ctrl+Z`, `Ctrl+Y` | Annuler, rétablir |
| `E` | Exporter en JSON |
| `R` | Recentrer |
| `F11` | Plein écran |
| `Ctrl+A`, `Ctrl+C`, `Ctrl+V` | Dans le champ : tout sélectionner, copier, coller |

Les raccourcis `N`, `P`, `S`, `C`, `E`, `R`, `F11`, `Ctrl+Z`, `Ctrl+Y` et ceux de l'édition sont inactifs pendant la saisie d'une graine.

## Limite connue
Sur un grand donjon vu en entier, certains noms de salles se chevauchent : il suffit de zoomer.
