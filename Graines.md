# Graines

Une même graine produit toujours le même donjon : plan, portes, mobilier, éclairage et nom.

## Le code

```
BM-K7RM2QXD
││ └─ texte de la graine
│└─── taille
└──── algorithme
```

| Lettre | Algorithme | | Lettre | Taille | Cases |
|---|---|---|---|---|---|
| `B` | Partition | | `P` | Petit | 60 × 42 |
| `D` | Dispersion | | `M` | Moyen | 92 × 64 |
| `C` | Cavernes | | `G` | Grand | 132 × 92 |
| `V` | Voronoï | | | | |
| `R` | Marche aléatoire | | | | |
| `L` | Labyrinthe de Prim | | | | |
| `N` | Bruit de Perlin | | | | |
| `W` | Fonction d'onde | | | | |
| `S` | L-système | | | | |
| `A` | Agrégation (DLA) | | | | |
| `G` | Grammaire générative | | | | |
| `X` | Bruit de Simplex | | | | |
| `T` | Backtracking récursif | | | | |
| `Q` | Diamond-Square | | | | |

Le code complet suffit donc à retrouver un donjon, quels que soient les réglages en cours.

## Le code d'un hybride

```
M+BGCP-K7RM2QXD
│ │ │  └─ texte de la graine
│ │ └──── Cavernes, en petit
│ └────── Partition, en grand
└──────── taille globale
```

Un [donjon hybride](Generation#donjons-hybrides) mélange plusieurs algorithmes : après le `+`, chacun est suivi de sa taille. Leur ordre ne compte pas, et un algorithme ne sert qu'une fois.

## Saisie libre
- Un texte sans préfixe (`BONJOUR`) prend les algorithmes et les tailles sélectionnés. Le code complet s'affiche ensuite.
- Les minuscules deviennent des majuscules ; seuls les caractères ASCII sont acceptés.
- Le texte est limité à 21 caractères, sans compter le préfixe.
- `BM-ABC` et `DM-ABC` sont deux donjons sans rapport : l'algorithme et la taille font partie de la graine.

## Comment ça marche
Le code complet est haché (FNV-1a), ce qui initialise un générateur SplitMix64 écrit dans le projet. Les distributions de la bibliothèque standard sont évitées, car leurs résultats changent d'un compilateur à l'autre.

Chaque étape (`layout`, `loops`, `corridors`, `doors`, `roles`, `furniture`, `name`) a sa propre suite de nombres : modifier les tirages du mobilier ne change pas le plan.

> **Attention :** modifier une étape de la génération change les donjons des graines existantes pour cette étape et, souvent, les suivantes.
