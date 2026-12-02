# HACKER-OS : le terminal de hacker de cinéma sur ta NumWorks

**HACKER-OS remplace l'écran d'accueil de la calculatrice NumWorks (n0110,
n0115 ou n0120) par un terminal de hacker comme dans les films** : écran
noir, texte phosphore, pluie de code, `sudo`, barres de progression et
« ACCES AUTORISE » en grand. En cinq couleurs : vert, ambre, cyan, rouge et
blanc.

![Aperçu de HACKER-OS](docs/accueil.png)

<p align="center"><img src="docs/hacker.gif" alt="Le démarrage de HACKER-OS" width="480"></p>

> Au démarrage, l'écran se remplit de pluie de code, le noyau se charge, le
> pare-feu est contourné… puis : « ACCES AUTORISE ».

## Ce que fait HACKER-OS

### Le terminal (touche 1)

- **Chaque appli est un fichier** de `/bin` : `calculs.exe`,
  `grapheur.exe`, `python.exe`… et **tes jeux `.nwa`** en plus clair.
- À droite, la **cible** : l'icône de l'appli dessinée en phosphore (avec
  les lignes de balayage), son nom, sa description et son PID.
- En bas, l'invite `root@numworks:~# ./python.exe` avec le curseur qui
  clignote ; en haut, le temps de connexion et la batterie.
- **OK** : la commande `sudo ./python.exe` se tape toute seule, le mot de
  passe s'écrit en étoiles, le pare-feu est contourné (barre de
  progression)… « ACCES AUTORISE », et l'appli s'ouvre.

<p align="center"><img src="docs/term.gif" alt="Ouvrir une appli dans HACKER-OS" width="480"></p>

### La pluie de code (touche 2)

Des colonnes de caractères qui tombent, et un **message caché** au milieu de
l'écran qui s'allume quand la pluie passe dessus (indice : il commence par
3,14).

### Le casseur de mot de passe (touche 3)

Huit cases qui défilent et se bloquent une par une, des millions d'essais…
et les mots de passe trouvés sont des blagues de maths : `31415926` (« Les
décimales de pi, classique. »), `12345678` (« Sérieusement ? »), `EULER271`…
OK pour casser un autre coffre.

<p align="center"><img src="docs/crack.gif" alt="Le casseur de mot de passe" width="480"></p>

### Le traçage IP (touche 4)

Un `traceroute` animé : le paquet saute de nœud en nœud, et les adresses
sont des constantes (`3.14.159.26` pour pi.maths, `2.71.82.81` pour e,
`1.61.80.33` pour le nombre d'or, `6.02.214.76` pour Avogadro)… jusqu'à la
cible : **ta trousse**.

### Les couleurs (touche 5)

Vert, ambre, cyan, rouge ou blanc : tout le terminal change de phosphore,
icônes comprises.

<p align="center"><img src="docs/matrix.gif" alt="La pluie de code" width="480"></p>

## Images

| | | |
| --- | --- | --- |
| ![Démarrage](docs/demarrage.png) | ![Chargement](docs/chargement.png) | ![Accès autorisé](docs/acces.png) |
| ![Terminal](docs/selection.png) | ![Jeux](docs/jeux.png) | ![sudo](docs/lancement.png) |
| ![Ouverture](docs/acces_autorise.png) | ![Pluie de code](docs/matrix.png) | ![Message caché](docs/matrix_message.png) |
| ![Casseur](docs/crack.png) | ![Trouvé](docs/crack_trouve.png) | ![Traçage](docs/trace.png) |
| ![Cible localisée](docs/trace_fin.png) | ![Ambre](docs/couleur_ambre.png) | ![Cyan](docs/couleur_cyan.png) |

## Touches

| Touche | Action |
| --- | --- |
| ▲ ▼ | choisir un fichier (◀ ▶ : page précédente / suivante) |
| OK ou EXE | lancer l'appli (`sudo`), ou recommencer le casseur et le traçage |
| 1, 2, 3, 4 | Terminal, Pluie de code, Casseur, Traçage |
| 5 | changer la couleur du phosphore |
| Retour | revenir au terminal |

## Installation

### 1. Obtenir HACKER-OS

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. HACKER-OS ne publie donc **aucun code ni aucun firmware
de NumWorks** : seulement un **patch** (`patches/hacker-os-epsilon.patch`) et
son propre code. Le firmware se compile à partir des sources officielles de
NumWorks, dans ton compte GitHub ou sur ton Mac.

**Sans rien compiler (Mac ou Windows)**

1. En haut de cette page : **Use this template** > **Create a new
   repository**, coche **Private** (obligatoire : la compilation refuse de
   tourner dans un dépôt public, pour que le firmware ne soit pas
   téléchargeable par tous).
2. Facultatif : ajoute tes jeux `.nwa` dans le dossier `games/` de ta copie
   privée (*Add file* > *Upload files*). Chaque jeu apparaît sur
   l'accueil.
3. Dans ta copie : onglet **Actions** > **Build HACKER-OS** > **Run
   workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page
   de la compilation, télécharge **HACKER-OS-Mac** ou **HACKER-OS-Windows**
   et décompresse-le (deux fois pour la version Mac : GitHub met le zip dans
   un zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/hacker-os.git && cd hacker-os
./scripts/build-firmware.sh
```

Le script télécharge Epsilon au commit indiqué dans `EPSILON_COMMIT`,
applique le patch, compile, prépare les jeux de `games/` et remplit le
dossier `installer/`.

### 2. Installer sur la calculatrice

**Sur Mac**

1. Une seule fois : `brew install libusb dfu-util` (et
   `brew install --cask gcc-arm-embedded` pour ajouter d'autres jeux).
2. Double-clique sur **`Installer HACKER-OS.command`** (la première fois :
   clic droit > **Ouvrir**). La page de l'installateur s'ouvre
   (http://127.0.0.1:8790).

**Sur Windows** (rien à installer : ni Python, ni pilote)

1. Décompresse **HACKER-OS-Windows** (clic droit > *Extraire tout*).
2. Double-clique sur **`Installer HACKER-OS.exe`** (si SmartScreen
   s'affiche : *Informations complémentaires* > *Exécuter quand même*).
   Laisse la fenêtre noire ouverte, ferme-la à la fin pour quitter.

**Ensuite, sur les deux**

3. Branche la calculatrice en USB et appuie sur **Reset** au dos : elle
   redémarre sur le système officiel.
4. Quand le voyant passe au vert, glisse tes jeux `.nwa` dans la page si tu
   veux, puis clique sur **Installer HACKER-OS**.

Seul le **slot B** est écrit : le système officiel (slot A) n'est jamais
modifié.

## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, logiciel
  officiel **26.4.1** dans le slot A. L'installateur choisit tout seul le
  firmware du modèle branché.
- **Un seul système dans le slot B** : HACKER-OS remplace TEL AVIV OS, AERO-OS,
  PS5-OS… (et inversement). Les installateurs peuvent tourner en même temps
  (HACKER-OS utilise le port 8790).
- **Piratage** : tout est faux, rien ne sort de la calculatrice. HACKER-OS ne fait que l'imiter (comme au cinéma).
- **Mode examen** : les jeux sont refusés, et Python, Éléments ou Équations
  suivent les règles de l'examen comme d'habitude.
- **Accents** : la police de la NumWorks n'a pas de lettres accentuées ; les
  textes s'affichent sans accents.
- **Home et On/Off** : le correctif du plantage Home / On-Off de Windows-OS
  est repris. Home ramène toujours à l'accueil.
- **Jeux** : seulement des applis `.nwa` dont tu as le droit de te servir, et
  uniquement dans ta copie privée : jamais dans un dépôt public.

## Comment c'est fait

| Fichier (dans le patch) | Rôle |
| --- | --- |
| `apps/home/ds/shell.cpp` | tout le terminal : pluie de code au démarrage, liste des fichiers, sudo et ACCES AUTORISE, pluie de code à message caché, casseur de mot de passe, traçage IP, cinq couleurs |
| `apps/home/ds/base.inc` | la liste des applis et des jeux, l'horloge, les petits outils communs |
| `apps/home/ds/gfx.cpp` | rendu par bandes en RAM (repris de mes autres systèmes), images avec transparence, texte, formes arrondies, traits antialiasés |
| `apps/home/ds/gen_icons.py` + `iconlib.py` | dessine les icônes des applis et leurs versions phosphore (lignes de balayage) dans `ds_icons.h` |
| `apps/home/controller.cpp` | relie l'accueil à Escher et dessine les animations directement à l'écran |
| `escher/include/escher/palette.h`, `theme/light_theme.h` | la couleur de toute la calculatrice |
| `escher/src/run_loop.cpp` | animations : l'appli d'accueil peut demander une image toutes les 40 ms |
| `scripts/photos.py` | transforme la séance photo du simulateur (`DS_SHOTS=dossier`) en PNG et GIF |

## Licence

Le code de HACKER-OS est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
Les icônes, les logos et les images sont des dessins originaux. HACKER-OS est un projet de fan non officiel, sans lien avec NumWorks ni avec aucun film : il imite seulement le style des terminaux de hacker de cinéma.
