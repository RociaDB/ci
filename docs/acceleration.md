# Accélérer la CI et finir de la centraliser

> 19 décembre 2026 · conception validée avec Sébastien, point par point, le même
> jour. Ce document dit ce qui a été mesuré, ce qui a été décidé, et l'ordre des
> étapes. Il révise trois décisions de [`cadrage.md`](cadrage.md) : B1bis (un
> seul job par phase), C2/C3 (un seul runner) et D1 (couverture dans le gate).

## Pourquoi

Un job de compilation dure en moyenne 50 minutes, et `rocia-db-core` garde sa
propre CI alors que les sept autres dépôts appellent déjà les modèles d'ici.
Deux buts : que les jobs durent nettement moins, et que tous les dépôts
n'aient plus qu'un fichier d'appel.

## Ce qui a été mesuré

| Cause | Mesure | Où |
|---|---|---|
| Un seul job à la fois pour tous les dépôts | 32 à 36 min d'attente pour 1,5 à 6 min de travail ; jusqu'à 4 h 54 le 14 décembre, avec cinq PR Dependabot | tous |
| Les 12 jobs de core se suivent | 84 min de bout en bout pour `rocia-db-core#153` | core |
| L'exécution des tests | 3 506 tests en 32 min ; 942 tests de stockage en font 57 des 64 min cumulées (3,6 s par test) | orchestrator |
| Deux compilations complètes par job | 3 min 48 pour clippy, puis 15 min 23 pour tout recompiler avec la couverture | orchestrator, backoffice |
| Cache absent | « No cache found », puis 3,8 min pour le renvoyer | modèle Rust |
| `main` rejoue tout, puis construit l'image | 36 min de qualité, 22 min pour deux architectures | orchestrator |
| Quatre suites complètes par version publiée | dont deux sur une PR de version qui ne change que des numéros | orchestrator, backoffice |

Le harnais des tests de stockage rejoue toutes les migrations à chaque test.
Son commentaire les donnait à « moins de deux cents millisecondes » : il date de
7 migrations, il y en a 110. Mesuré sur un PostgreSQL 18 à part : 2,4 s pour une
base migrée fichier par fichier (1,1 à 1,5 s d'un seul trait), contre 80 à
140 ms pour une base clonée depuis un gabarit.

Le rapport de couverture, lui, n'a pas de lecteur : `sonar` est à `false`
partout, aucun script de contrôle ne lit `coverage.lcov`, et l'artefact
s'efface au bout de sept jours.

## Buts, et ce qu'on ne fait pas

- **Buts** : moins d'attente en file ; une seule compilation par job, et qui
  retrouve son cache ; des tests de stockage qui ne rejouent plus les
  migrations ; plus de suite complète sur une PR de version ; core sur le
  modèle commun.
- **Hors périmètre** : les modèles Node, Python et Helm (leurs jobs durent
  quelques minutes) ; un seuil de couverture ; SonarQube lui-même.
- **Ce qui serait un échec** : un contrôle obligatoire qui passe au vert sans
  avoir rien vérifié, hors du seul cas voulu (la PR de version) ; un cache
  partagé qui rend un job dépendant d'un autre.

## Les décisions

### 1 · Les runners : jetables, sur de gros nœuds qui s'éteignent

Fait le 19 décembre 2026, sur le cluster Kubernetes OVH des runners (ARC,
`gha-runner-scale-set` 0.15.1, jeu `rocia2`).

- **Deux groupes de nœuds.** `ci-systeme` : un petit nœud fixe (2 cœurs, 4 Go)
  pour le contrôleur ARC, l'écouteur et les services du cluster. `ci-runners` :
  de 0 à 4 gros nœuds (8 cœurs, 32 Go), créés à la demande, marqués d'un taint
  que seuls les runners acceptent, et supprimés cinq minutes après s'être vidés.
- **Un runner par nœud**, donc jusqu'à quatre jobs de front.
- **Rien ne survit à un job** : ni le dossier de travail, ni le stockage de
  Docker. Tout cache posé sur le disque du runner est donc perdu — c'est ce qui
  impose la décision 2.
- Le premier job après un temps mort attend la création d'un nœud, environ
  quatre minutes (mesuré).

Les fichiers (`values.yaml`, les deux groupes de nœuds) sont chez Sébastien,
hors de ce dépôt : ils nomment le cluster.

### 2 · Le cache de compilation : `sccache` sur un stockage objet

- `sccache` range ce qu'il compile dans un stockage objet OVH (S3). Les quatre
  runners y lisent et y écrivent en même temps sans se gêner, et il couvre
  aussi le C++ (RocksDB, chez core).
- L'adresse du stockage et ses identifiants arrivent par l'environnement du
  runner (`SCCACHE_BUCKET`, `SCCACHE_ENDPOINT`, `SCCACHE_REGION`, et les deux
  clés lues d'un secret Kubernetes). **Rien de cela n'est écrit ici** : ce dépôt
  est public (A1).
- Le modèle Rust active `sccache` quand il trouve `SCCACHE_BUCKET` et les
  identifiants ; sinon — un runner GitHub, un dépôt public — il garde
  `Swatinem/rust-cache`, comme avant.
- L'image du runner (`runner/Dockerfile`) embarque Rust, les outils cargo et
  `sccache`, pour ne plus les télécharger à chaque job.
- **Écarté** : un volume partagé entre runners. Le stockage du cluster ne se
  monte que sur un nœud à la fois, et deux jobs de front se marcheraient dessus
  dans un même `target/`.
- **Limite connue** : `sccache` épargne les dépendances, pas l'édition de liens
  ni les crates que la PR modifie.
- **Pas encore pour la publication** : le job `docker` de `_rust-main.yml`
  compile par zig pour deux architectures. L'accord de `sccache` avec ce
  compilateur n'a pas été éprouvé, et un job de publication ne sert pas
  d'essai : il garde `Swatinem/rust-cache` pour l'instant.

### 3 · La couverture : éteinte par défaut

Input `coverage` sur `_rust-quality.yml` et `_rust-main.yml`, `false` par
défaut. Les tests passent alors par `cargo nextest run`, sans instrumentation :
une seule compilation. `sonar: true` rallume la couverture de lui-même, puisque
Sonar lit `coverage.lcov`.

### 4 · La PR de version : un raccourci

Quand une PR, ou la fusion qui la suit, ne change que des fichiers de version —
`CHANGELOG.md`, `.release-please-manifest.json`, et dans `Cargo.toml` et
`Cargo.lock` des lignes `version = "…"` seulement — le job `quality` se termine
sans compiler ni tester : le code est celui que la fusion précédente a testé.
Le job garde son nom et passe au vert, donc la protection de branche ne bouge
pas ; sur `main`, la publication des images suit aussitôt.

Une ligne de `Cargo.toml` qui n'est pas une ligne de version (une dépendance,
une feature) fait rejouer toute la suite.

Conséquence : sur la fusion d'une PR de version, il n'y a pas de rapport de
tests dans l'exécution. Le jour où `squash_tm` passe à `true`, ce job devra lire
le rapport de la fusion d'avant (F3 est à revoir à ce moment-là).

### 5 · Le harnais des tests de stockage : un gabarit qu'on clone

Dans `orchestrator` et `backoffice` (pas ici) : la première demande joue les
migrations une fois dans une base gabarit, nommée d'après l'empreinte des
migrations ; chaque test clone ensuite ce gabarit (`CREATE DATABASE … TEMPLATE`).
Un verrou PostgreSQL protège la création, parce que sous nextest chaque test est
un processus. Un test dédié continue de jouer toutes les migrations sur une
base vide : c'est ce que le harnais d'origine voulait garantir.

Mesuré ensuite sur 110 tests de stockage d'`orchestrator`, quatre de front :
le gabarit seul ne suffit pas, parce que le reste du temps part dans les
écritures disque de PostgreSQL. Le PostgreSQL de test du modèle démarre donc
sans synchronisation disque (`fsync`, `synchronous_commit` et
`full_page_writes` éteints) : cette base ne vit que le temps du job.

| Harnais | Serveur | Durée |
|---|---|---|
| migrations à chaque test | sans synchronisation | 74 s |
| gabarit cloné | ordinaire | 75 s |
| gabarit cloné | sans synchronisation | 42 s |

### 6 · `rocia-db-core` sur le modèle commun : des jobs en plus

Le modèle Rust gagne un input `extra_jobs` : une liste de `{name, run}`, chacun
lancé dans son propre job, sur son propre runner, avec la même mise en place
(chaîne Rust, cache, protoc). Core appelle le modèle en y listant ses scripts —
profils réduits, BDD, montée de version, images, TiKV, Valkey — qui restent
chez lui, dans son dossier `ci/`.

Deux autres inputs servent ce que core a de particulier, et restent utiles aux
autres : `setup_script`, un script du dépôt lancé avant toute compilation
(chez core : clang et les options C++ de RocksDB), et `test_args`, ce que
`cargo nextest` reçoit (chez core `--workspace --lib --bins`, parce que sa
suite BDD est un binaire cucumber que nextest ne sait pas lister).

- **Écarté, A** : un modèle réservé à core. C'est un déménagement, pas une mise
  en commun.
- **Écarté, B** : tout dans `scripts/ci-gates.sh`. Un seul job, donc plus de
  parallélisme, et un échec TiKV noyé dans le reste.
- Les noms des contrôles de core changent : sa protection de branche est à
  reprendre avec Sébastien au moment de la bascule.
- Sa publication au tag (binaires et images) ne suit pas release-please : elle
  reste un modèle à part.

## L'ordre

| Étape | Où | Dépend de |
|---|---|---|
| a. Les runners et les groupes de nœuds | cluster | fait |
| b. Ce document, `runner/Dockerfile`, les inputs `coverage` et `extra_jobs`, `sccache`, le raccourci | `ci` | — |
| c. L'image du runner publiée, puis posée dans `values.yaml` | Sébastien | b |
| d. Le tag `v1` déplacé | `ci`, avec Sébastien | b, essayé sur une PR d'`orchestrator` qui pointe la branche |
| e. Le harnais | `orchestrator`, `backoffice` | — |
| f. Core sur le modèle | `rocia-db-core` | d |

## Ce qui reste au choix de celui qui construit

Le détail des étapes YAML, le nom du verrou PostgreSQL, la forme exacte du
calcul d'empreinte des migrations. Tout le reste est décidé ci-dessus.
