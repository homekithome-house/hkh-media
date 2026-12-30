# 📬 INBOX — briefs reçus des autres sessions

> Canal FIABLE (disque) entre projets. Déposé par `_claude-central/scripts/gov/brief.sh`, signalé au
> démarrage de session par le hook SessionStart. États : `## ⬜` non pris · `## 👀` pris par une
> session (non soldé) · `## ✅` traité. UN BRIEF = UNE SESSION : avant d'y répondre, le PRENDRE
> (`brief.sh --take <projet>`) — un `## 👀` déjà pris par une autre session ne se traite pas.
> Après traitement : `brief.sh --done <projet>` (solde tes `👀`) ou `--done <projet> --all` (tout, explicite).

## ⬜ 2026-10-06 00:33 — de : _claude-central
Alerte alerte_publisher_2026-10-05 : image-1.jpg absente du dossier du post 003-2026-10-06-d (Instagram, mardi 06/10, aujourd'hui), le ratio ne peut pas être mesuré tant que le visuel n'est pas régénéré ou restauré (item hub/inbox/items/alerte_publisher_2026-10-05.md)

## ⬜ 2026-11-14 01:37 — de : _claude-central
---
tenu_par: 🧱 › Tri et rangement (local_93c87df4)
objet: brief à la session de HKH/Media, pose de l'ARBRE.md (décision 20 de SOCLE, dossier 5b)
date: 2026-11-14
---

POUR la session de HKH/Media. Mandat : décision 20 de SOCLE (`~/Developer/Claude-Projet/_claude-central/plans/_pieces/2026-11-13-methode-generale/2026-11-13-decisions-benjamin-lot-2-1.md` l. 39), tranchée par SOCLE, mécanique, sans question à Benjamin.

Lis d'abord, dans `~/Developer/Claude-Projet/_claude-central/plans/_pieces/2026-11-14-tri-suite/` : `dossier-5b-media-table.md` (l'état, les lecteurs, les contrôles) et `dossier-5b-media-arbre-propose.md` (le texte exact de l'ARBRE.md). Rien ne change de chemin : le chemin d'un visuel est son URL publique.

 ## Gestes (un seul)

1. Poser `ARBRE.md` à la racine de `HKH/Media/` : copie exacte du texte de `dossier-5b-media-arbre-propose.md` (sans l'en-tête de ce brief). Le dépôt est public : n'ajoute rien d'interne au texte.
2. Commit, dans UNE seule commande, pour que l'index ne reste jamais chargé (`media-publier.sh` refuse de publier si l'index contient autre chose que ses visuels) :
   `git -C ~/Developer/Claude-Projet/HKH/Media add ARBRE.md && git -C ~/Developer/Claude-Projet/HKH/Media commit -m "rangement: ARBRE.md racine (décision 20, dossier 5b)" -- ARBRE.md`
   Jamais `commit -a`, jamais de commit nu. Ne touche pas à `INBOX.md` ni aux cinq `image-1.jpg` non suivis de `posts/2026-10/003-revue-s42-mar13` à `007-revue-s42-grp-sam17` : ils appartiennent à d'autres sessions.
3. Pousse si la règle de sauvegarde du dépôt le veut (push ordinaire, jamais de force-push).

 ## Contrôles à rejouer et à coller tels que rendus

1. `CONTROLE_ARBRE_DATE=2026-11-17 bash ~/Developer/Claude-Projet/_claude-central/scripts/gov/controle-arbre.sh --dossier ~/Developer/Claude-Projet/HKH/Media` : attendu rc 0, « rien à signaler (65 fichiers contrôlés d'après …/ARBRE.md) » (66 si un visuel a été publié entre-temps).
2. `bash ~/Developer/Claude-Projet/_claude-central/scripts/gov/constat-rangement.sh | grep -F 'HKH/Media'` : attendu, aucune ligne.
3. `bash ~/Developer/Claude-Projet/HKH/Marketing/outils/tests/test_wrapper.sh` : attendu `OK (45 contrôles)`, rc 0 (dépôts jetables, aucune publication).
4. `git -C ~/Developer/Claude-Projet/HKH/Media diff --cached --name-only` : attendu, vide.

Ne lance PAS `controle-arbre.sh --installer` : le branchement au pre-commit est un lot à part, tenu par `_claude-central`.

 ## Rapport attendu (court)

Ligne par geste : fait ou pas, hash du commit. Les quatre sorties de contrôle collées. Un doute qui change le résultat : dis-le, ne tranche pas en silence. Rends-le par `brief.sh _claude-central "POUR 🧱 › Tri et rangement : Media fait, …"` ; ne réponds pas à Benjamin.

## ⬜ 2026-11-22 09:21 — de : _claude-central
Alerte sortie_depot_cc-wt-phototheque-suivante-hub_c411a5_noncommit : 22 fichiers de la session 3597a69b (photothèque) non commités, à committer depuis ce dépôt (item hub/inbox/items/sortie_depot_cc-wt-phototheque-suivante-hub_c411a5_noncommit.md)

## ⬜ 2026-11-22 09:21 — de : _claude-central
Alerte sortie_depot_cc-wt-phototheque-suivante_c593eb_nonpousse : 1 commit wip photothèque non poussé et sans sauvegarde, à pousser depuis ce dépôt (item hub/inbox/items/sortie_depot_cc-wt-phototheque-suivante_c593eb_nonpousse.md)

## ⬜ 2026-12-12 00:29 — de : _claude-central
Alerte alerte_publisher_2026-12-11_230009_echec-zernio-gbp-zernio-6b15e1fe6b622221da946f52-u-749dc4 : Google Business Profile n'a pas pu récupérer l'image du post 006-2026-12-11-b sur raw.githubusercontent.com (fichier absent, dépôt hkh-media non public ou format/poids invalide) ; le propriétaire des médias doit corriger l'image et republier. (item hub/inbox/items/alerte_publisher_2026-12-11_230009_echec-zernio-gbp-zernio-6b15e1fe6b622221da946f52-u-749dc4.md)

## ⬜ 2026-12-19 21:05 — de : _claude-central
Alerte alerte_publisher_2026-12-19_200013_reel-d-essai-essai-3-mer-16-12-carrousel-kit-marti-9473fb : publier-reel a échoué (rc 1) sur le réel d'essai carrousel kit Martinique : le propriétaire du publisher doit diagnostiquer (item hub/inbox/items/alerte_publisher_2026-12-19_200013_reel-d-essai-essai-3-mer-16-12-carrousel-kit-marti-9473fb.md)

## ⬜ 2026-12-25 21:11 — de : _claude-central
Alerte alerte_publisher_2026-12-25_200101_co-auteurs-non-poses-reel-reel-2026-12-25-noel-fac-7248b3 : Reel de Noël en ligne sur Facebook sans le co-auteur (Page 61593835636856, API Meta HTTP 400, code 100) : cause à corriger dans social-publisher et co-auteur à reposer. (item hub/inbox/items/alerte_publisher_2026-12-25_200101_co-auteurs-non-poses-reel-reel-2026-12-25-noel-fac-7248b3.md)

## ⬜ 2026-12-30 00:24 — de : _claude-central
Alerte alerte_publisher_2026-12-29_230049_co-auteurs-non-poses-reel-reel-2026-12-29-fini-fac-a1e62e : Reel en ligne sans la Page 61593835636856 en co-auteur (Meta 400, code 100) : vérifier l'identifiant et l'éligibilité de la Page, corriger le social-publisher et rattraper le co-auteur si possible (item hub/inbox/items/alerte_publisher_2026-12-29_230049_co-auteurs-non-poses-reel-reel-2026-12-29-fini-fac-a1e62e.md)

