# Media : arbre et noms

> Norme : `~/.claude/shared/convention-rangement.md`. Écrit le 2026-11-14 (suite du tri de SOCLE, décision 20, dossier 5b). La table du § 3 est lue par `controle-arbre.sh` : toute ligne ajoutée ici vaut règle. Ce dépôt est public (URLs raw servies à Meta et aux plateformes) : rien de confidentiel ne s'écrit dans ce fichier.

## 1. La règle, en une phrase
Media a un seul objet, les visuels publiés (`posts/AAAA-MM/NNN-<slug>/`, copies de publication posées par l'outil de publication) ; le chemin d'un visuel est son URL publique, il ne change jamais ; tout le reste est du pilotage.

## 2. L'arbre
```
Media/
├── README.md PERIMETRE.md RESTE-A-FAIRE.md INBOX.md ARBRE.md   pilotage
├── .gitignore                                                  admis à la racine
├── posts/AAAA-MM/NNN-<slug>/   image-N.jpg, vue-NN.jpg et .mp4 : un dossier par publication, noms imposés par le script de publication
├── reels/essai-<slug>/          réel d'essai tiré d'un carrousel (mp4)
└── _archive/AAAA/              avec README (rien archivé à ce jour)
```

## 3. La table (lue par la machine)
| Dossier | Contenu | Nom | Types | Lecteurs de chemins |
|---|---|---|---|---|
| `./` | pilotage seulement | pilotage | | motifs outil admis : `.gitignore` |
| `posts/` | visuels publiés, un dossier par publication ; le chemin est l'URL raw publique, donc jamais renommé ni déplacé | outil | | outil de publication et publications planifiées (dépôt privé ; liste tenue hors de ce dépôt public, `_claude-central/plans/_pieces/2026-11-14-tri-suite/dossier-5b-media-table.md`) |
| `stories/` | stories du jour (reprises du feed), un dossier par jour ; URL raw publique, retirées du dépôt au-delà de 2 jours | outil | | `HKH/Marketing/outils/stories/reprise_du_jour.py` (`GARDE_DEPOT_JOURS`), `publier-story.py` ; déclaré au rangement du 12/12 |
| `reels/` | réels d'essai tirés d'un carrousel publié, un dossier par réel ; URL publique figée sur un commit, jamais renommée | outil | | `HKH/Marketing/outils/reel-carrousel/carrousel_en_reel.py`, `publier-reel.py --essai` ; déclaré le 14/12 |
| `_archive/AAAA/` | mort, avec README | outil | | |

## 4. Les états
Aucun fichier `.md` de contenu ici. Un visuel est « publié » par le seul fait d'être dans `posts/` (copie de publication) ; son rendu source et son verdict vivent dans le dépôt privé du pipeline visuel.

## 5. Décisions
- 2026-11-14 : ARBRE racine posé (décision 20 de SOCLE, dossier 5b). Aucun chemin ne change : `posts/` est en `outil` parce que le chemin d'un visuel est son URL publique et que les dossiers `AAAA-MM/` et `NNN-slug/` sont imposés par l'outil de publication.

## 6. Lecteurs hors dépôt
Voir la colonne « Lecteurs ». Aucun déplacement prévu : un visuel déplacé casse son URL raw déjà donnée à Meta.
