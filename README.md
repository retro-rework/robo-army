# Robo Army — Retro Rework v1.0

*[Français](#français) · [English](#english)*

---

## Français

Avec **Retro Rework**, je revisite Robo Army (Neo Geo, SNK, 1991). Je mène ce projet personnel avec l'aide d'outils d'intelligence artificielle. Le jeu existe en deux versions : **cartouche AES / MVS** et **Neo Geo CD**. C'est le même jeu sur les deux supports.

Ce que change cette version :
- **des décors en parallaxe** dans les six niveaux, créés à partir des décors d'origine ;
- **des combats revus** : des ennemis plus résistants, des enchaînements de quatre coups, plus de recul, des ennemis qu'on peut toucher pendant leur réaction, et un mid-boss de la grotte plus coriace ;
- **un coup de pied sur C**, avec un coup de pied avant en finisher (A, A, A, C) qui projette les ennemis en dominos et fait rouler les bidons ; les coups spéciaux POW passent sur A+B+C ;
- **des pneus à renvoyer** : ceux que lancent les boss des niveaux 2 et 6 repartent d'un coup de pied (dans l'original, seul le boss du niveau 6 en lançait) ;
- **des mines destructibles** aux niveaux 2 et 3, en 4 coups de pied ;
- **le choix du personnage** : le robot rouge ou le bleu, même en solo ;
- **un sélecteur de niveau** : dans le menu en AES, sur l'écran titre en MVS ;
- **6 crédits en AES** au lieu de 4, soit un par niveau ;
- **des descentes à la corde revues** : les bonus s'attrapent aussi en plein saut, et un blocage du jeu d'origine est corrigé ;
- **une étape de plus dans HOW TO PLAY**, pour la chope.

> Aucune ROM ni image de disque n'est fournie. Vous devez posséder le jeu original et en extraire votre propre copie.

### Le plus simple : le patcheur en ligne

[Patcheur en ligne](https://retro-rework.github.io/patcher/?game=robo-army&lang=fr). Votre fichier reste sur votre ordinateur. Choisissez votre version, puis donnez votre fichier :

| Version | Il vous faut | Vous obtenez | Pour |
|---|---|---|---|
| Cartouche AES / MVS | le jeu de ROM MAME `roboarmy.zip` (set 1) | un `.neo` et un dossier MAME | MiSTer (cœur Neo Geo), NeoSD sur console AES ou MVS, MAME |
| Neo Geo CD | `Robo Army (Japan) (En,Ja) (Track 01).bin` de l'image Redump `.cue/.bin` | la piste 1 Retro Rework et son `.cue` | CD gravé pour Neo Geo CD ou CDZ, MiSTer, MAME |

Chaque paquet contient un `Lisez-moi.txt` avec le mode d'emploi.

### Avec un outil BPS
Les patchs sont dans [patches](patches) ; les empreintes sont dans [CHECKSUMS.sha256](CHECKSUMS.sha256).
- **Neo Geo CD** : appliquez [Robo-Army-Retro-Rework-v1.0-NeoGeoCD.bps](patches/Robo-Army-Retro-Rework-v1.0-NeoGeoCD.bps) à la piste 1 Redump. Enregistrez le résultat sous `Robo Army Retro Rework (Track 01).bin`, à côté des pistes audio d'origine, avec [Robo Army Retro Rework.cue](patches/Robo%20Army%20Retro%20Rework.cue). Pour graver, utilisez ImgBurn en mode « Write image file to disc » avec ce `.cue` : il garde les sous-index de la piste 1, comme le disque d'origine.
- **Cartouche** : [Robo-Army-Retro-Rework-v1.0-AES-MVS.bps](patches/Robo-Army-Retro-Rework-v1.0-AES-MVS.bps) s'applique à un `.neo` de référence (SHA-256 dans CHECKSUMS.sha256), que le patcheur en ligne refait à partir de `roboarmy.zip`. Un `.neo` fait avec un autre outil peut avoir un en-tête différent : passez plutôt par le patcheur en ligne.

### Tests
Les deux versions ont été testées dans MAME, et le CD gravé sur une Neo Geo CDZ.

---

## English

With **Retro Rework**, I revisit Robo Army (Neo Geo, SNK, 1991). This is a personal project, made with the help of artificial intelligence tools. The game comes in two versions: **AES / MVS cartridge** and **Neo Geo CD**. It is the same game on both.

What this version changes:
- **parallax backgrounds** in all six stages, built from the original backgrounds;
- **reworked fights**: tougher enemies, four-hit chains, more knockback, enemies you can hit while they react, and a tougher cave mid-boss;
- **a kick on C**, with a front kick finisher (A, A, A, C) that sends enemies flying like dominoes and rolls barrels; the POW special moves move to A+B+C;
- **tires you can kick back**: the ones thrown by the stage 2 and stage 6 bosses (in the original, only the stage 6 boss threw them);
- **destructible mines** in stages 2 and 3, with 4 kicks;
- **a choice of hero**: the red or the blue robot, even in single player;
- **a stage select**: in the menu on AES, on the title screen on MVS;
- **6 credits on AES** instead of 4, one per stage;
- **improved rope descents**: bonuses can also be grabbed in mid-jump, and a freeze from the original game is fixed;
- **one more HOW TO PLAY step**, for the grab.

> No ROM or disc image is provided. You must own the original game and dump your own copy.

### The easy way: the online patcher

[Online patcher](https://retro-rework.github.io/patcher/?game=robo-army&lang=en). Your file stays on your computer. Choose your version, then give your file:

| Version | You need | You get | For |
|---|---|---|---|
| AES / MVS cartridge | the MAME ROM set `roboarmy.zip` (set 1) | a `.neo` and a MAME folder | MiSTer (Neo Geo core), NeoSD on an AES or MVS console, MAME |
| Neo Geo CD | `Robo Army (Japan) (En,Ja) (Track 01).bin` from the Redump `.cue/.bin` image | the Retro Rework track 1 and its `.cue` | burned CD for a Neo Geo CD or CDZ, MiSTer, MAME |

Each package holds a `Lisez-moi.txt` with instructions (French and English).

### With a BPS tool
The patches are in [patches](patches); the checksums are in [CHECKSUMS.sha256](CHECKSUMS.sha256).
- **Neo Geo CD**: apply [Robo-Army-Retro-Rework-v1.0-NeoGeoCD.bps](patches/Robo-Army-Retro-Rework-v1.0-NeoGeoCD.bps) to the Redump track 1. Save the result as `Robo Army Retro Rework (Track 01).bin`, next to the original audio tracks, with [Robo Army Retro Rework.cue](patches/Robo%20Army%20Retro%20Rework.cue). To burn it, use ImgBurn in "Write image file to disc" mode with this `.cue`: it keeps the track 1 sub-indexes, like the original disc.
- **Cartridge**: [Robo-Army-Retro-Rework-v1.0-AES-MVS.bps](patches/Robo-Army-Retro-Rework-v1.0-AES-MVS.bps) applies to a reference `.neo` (SHA-256 in CHECKSUMS.sha256), which the online patcher rebuilds from `roboarmy.zip`. A `.neo` made with another tool may have a different header: use the online patcher instead.

### Testing
Both versions were tested in MAME, and the burned CD on a Neo Geo CDZ.

---

See [CREDITS.md](CREDITS.md).
