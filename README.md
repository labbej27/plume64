# Plume

**Un traitement de texte graphique pour Commodore 64, écrit de zéro et libre.** Souris ou joystick, menus, gras, italique, souligné, accents français, et impression sur une Commodore MPS-803, le tout sur une cartouche qui démarre directement.

*English version below.*

| Édition française | Menu Édition |
|---|---|
| ![Plume en français](docs/images/plume-fr.png) | ![Menu Édition](docs/images/plume-fr-menu.png) |

## Fonctions

- **Écran graphique** façon GEOS : police proportionnelle, texte affiché tel qu'il sera imprimé.
- **Souris 1351** sur le port 1 (une souris USB sur le C64 Ultimate) **ou joystick** sur le port 1 ou 2, menus déroulants, boîtes de dialogue.
- **Gras, italique, souligné**, à la frappe ou sur une sélection.
- **Accents français**, æ ø å danois et á é í ó ö ő ú ü ű hongrois, à l'écran, dans le texte et sur papier.
- **Sélection à la souris, couper, copier, coller, rechercher.**
- **Documents jusqu'à 20 000 caractères**, enregistrés sur le lecteur 8. La liste *Ouvrir* défile par pages de 15 documents (*Suite…* / *Début*).
- **Enregistrer en texte** : un fichier `.TXT` en UTF-8, lisible sur un PC ; la mise en forme est perdue (Plume prévient avant).
- **Quatre thèmes de couleurs** : *Style → Thèmes* ou `CTRL` + `←`.
- **Impression sur Commodore MPS-803 / MPS-801** (périphérique 4), marges A4 de 3 cm :
  - *Graphique* : exactement ce qui est à l'écran, accents et styles compris ;
  - *Texte* : les caractères de l'imprimante, plus rapide, sans accents ;
  - *Texte large* : double largeur.
- **Le papier s'arrête après la dernière ligne** pour pouvoir déchirer un court message.

## Utilisation

1. Copiez [`dist/plume-fr.crt`](dist/plume-fr.crt) (ou [`plume-en.crt`](dist/plume-en.crt)) sur votre carte SD ou votre cartouche flash.
2. Montez une disquette ou un `.d64` sur le lecteur 8 pour vos documents. [`dist/plume.d64`](dist/plume.d64) est un disque vierge.
3. Lancez la cartouche.

### Clavier

| Touches | Effet |
|---|---|
| `C=` + `E` / `R` / `T` | é / è / ê |
| `C=` + `A` / `Q` | à / â |
| `C=` + `C` | ç |
| `C=` + `U` / `Y` | ù / û |
| `C=` + `O` / `I` / `K` / `L` | ô / î / ï / ë |
| `C=` + `P` | œ |
| `C=` + `-` | `_` (tiret bas) |
| `£` | € |
| `F1` | Enregistrer |
| `F3` / `F5` / `F7` | Gras / italique / souligné |
| `F2` / `F4` / `F6` | Copier / coller / couper |
| `F8` | Rechercher le suivant |
| `CTRL` + `←` | Thème de couleurs suivant |
| `RUN/STOP` | Annuler une sélection ou une boîte de dialogue |

### Édition danoise

`dist/plume-dk.crt` a les menus en anglais et un clavier danois :

| Touches | Effet |
|---|---|
| `:` / `;` / `@` | æ / ø / å |
| `Shift` + `:` / `;` / `@` | Æ / Ø / Å |
| `Shift` + `.` / `,` | `:` / `;` |
| `C=` + `@` | `@` |

Dans cette édition, `<`, `>`, `[` et `]` ne sont plus disponibles. Toutes les éditions affichent et impriment æ ø å Æ Ø Å ; en mode Texte, l'imprimante les remplace par a, o, a.

### Édition hongroise

L'édition hongroise est l'œuvre de **mkckOner**, qui a dessiné les lettres et écrit le clavier. `dist/plume-hu.crt` a les menus en anglais et un clavier hongrois : la couche `C=` reprend les positions de `AltGr` de la disposition *Hungarian Programmers* (`hu_prog`), sur une base QWERTY.

| Touches | Effet |
|---|---|
| `C=` + `E` / `Y` / `U` / `I` | é / ü / ú / í |
| `C=` + `O` / `P` / `Q` / `W` | ó / ö / ő / ű |
| `C=` + `A` | á |
| `Shift` + `C=` + la même touche | É Ü Ú Í Ó Ö Ő Ű Á |
| `C=` + `-` | `_` |

Sous `C=`, Plume lit la matrice du clavier lui-même : le KERNAL ne sait pas faire `Shift` + `C=`. Toutes les éditions affichent et impriment ces lettres ; en mode Texte, l'imprimante écrit la lettre sans accent (ő donne o).

Depuis la version 2.3 HU, le menu `?` propose **Hide idle pointer** : la flèche s'efface après 4 secondes sans bouger, pour ne pas cacher le texte, et revient au premier mouvement ou au premier clic. L'option est désactivée au démarrage ; un `*` la signale quand elle est active. Idée et code de **mkckOner**.

### Joystick

Sans souris, par exemple sur un C64 d'origine avec une Kung Fu Flash, un joystick sur le port 2 (ou le port 1) déplace le pointeur. Il avance d'un pixel par image pour viser une lettre, puis accélère si l'on garde le manche poussé. Le bouton de tir sert de clic. Gardez-le enfoncé en bougeant le manche pour sélectionner du texte. Le port 2 est conseillé : le port 1 partage ses fils avec le clavier, donc Plume ignore le clavier quand le joystick du port 1 bouge.

## Matériel testé

| Configuration | État |
|---|---|
| Commodore 64 Ultimate, firmware 1.1.0, à 1 MHz et à 64 MHz | Testé : édition, fichiers, impression sur une vraie MPS-803 |
| VICE 3.10 (EasyFlash, 1541, MPS-803 émulés) | Testé, sert de banc d'essai |
| C64 d'origine avec Kung Fu Flash 2, joysticks | Testé : la cartouche démarre, le joystick pilote le pointeur (version 2.0) |
| Édition danoise (2.1) | Testée dans VICE : clavier danois, æ ø å Æ Ø Å à l'écran ; pas encore sur un vrai C64 danois |
| Édition hongroise (2.2) | Testée dans VICE 3.7.1 et 3.10 : les 18 lettres á é í ó ö ő ú ü ű et leurs majuscules à l'écran et sur la MPS-803 émulée ; pas encore essayée sur un vrai C64 par des utilisateurs hongrois |
| Édition hongroise (2.3 HU) | Pointeur masqué à l'arrêt testé dans VICE 3.10 : option désactivée par défaut, flèche effacée après 4 s, rétablie au clic |
| Toutes les éditions (2.4) | Correctifs de Norbert testés dans VICE 3.10 : plus de touche perdue, impression identique à la 2.3 |
| Toutes les éditions (2.5) | Ajouts de mkckOner testés dans VICE 3.10 : fichier texte UTF-8 vérifié, Ouvrir avec 20 documents, thèmes, impression identique à la 2.4 |

## Édition REU de Norbert, pour le C64 Ultimate

Norbert ([nmakk](https://github.com/nmakk)) a écrit à partir de Plume une **édition REU** pour les C64 équipés d'une extension mémoire, comme le C64 Ultimate : documents de plusieurs mégaoctets, annulation, import et export RTF, sauvegarde rapide, barre de défilement, clavier hongrois complet, couleurs du clavier du C64 Ultimate et bien plus. Elle se trouve dans son dépôt : [github.com/nmakk/plume64](https://github.com/nmakk/plume64).

Ce dépôt-ci garde l'édition d'origine, qui tourne aussi sur un C64 sans extension. Plume 2.4 y reprend ses correctifs : les touches perdues (un compteur de 8 bits qui revenait à zéro jetait une touche de temps en temps) et le scintillement de la ligne tapée et de la ligne d'état. Merci Norbert !

## Plume en ligne : écrire sur l'ordinateur, imprimer sur le C64

La page [labbej.eu/plume](https://labbej.eu/plume) est un éditeur de texte en ligne pour Plume. On écrit avec gras, italique et souligné (ou on colle un texte depuis Word, ou on ouvre un fichier `.txt`, Markdown ou `.docx`), puis on télécharge une disquette `.d64` que Plume ouvre, prête à imprimer sur la MPS-803. Accents français, lettres danoises æ ø å et hongroises á í ó ő ú ű sont conservés. Tout se passe dans le navigateur : le texte n'est envoyé nulle part.

## Compiler

Outils : `make`, `python3`, [cc65](https://github.com/cc65/cc65) et [VICE](https://vice-emu.sourceforge.io) (pour `c1541`). Sur macOS :

```sh
brew install cc65 vice
make
```

Les cartouches sont dans `build/plume-fr.crt`, `build/plume-en.crt`, `build/plume-dk.crt` et `build/plume-hu.crt`.

## Comment c'est fait

- **Pointeur** : le pilote 1351 de cc65 pour la souris, plus une lecture directe des deux ports joystick ([`src/gfx.s`](src/gfx.s), `joy_read`).
- **Langages** : C (cc65) pour la logique, assembleur 6502 pour le dessin des caractères, la mise en page et le défilement.
- **Styles** : de petits marqueurs invisibles dans le texte, uniquement là où le style change. Un caractère coûte un octet, d'où les 20 000 caractères.
- **Mémoire** : écran graphique caché sous la ROM, mise en page et presse-papiers rangés sous les circuits d'entrée-sortie. Les 64 Ko sont utilisés au plus près.
- **Police** : [unscii](http://viznut.fi/unscii/) de viznut, dans le domaine public, rendue proportionnelle, accents redessinés.
- **Tests** : [`tools/c64plume.py`](tools/c64plume.py) pilote Plume sur un C64 Ultimate par son API réseau (frappes, clics, relecture du document, capture d'écran) grâce à une boîte aux lettres en `$02A7`.

## Licence

[MIT](LICENSE) (composants tiers : [NOTICE](NOTICE)) : vous pouvez utiliser, modifier et redistribuer Plume librement, en gardant la mention du copyright. La police unscii est dans le domaine public ; la bibliothèque d'exécution de cc65 incluse dans le programme est sous licence zlib.

---

# Plume (English)

**A graphical word processor for the Commodore 64, written from scratch and open source.** Mouse or joystick, menus, bold, italic, underline, accented characters and printing on a Commodore MPS-803, all on a cartridge that boots straight into the editor.

| English edition | Edit menu |
|---|---|
| ![Plume in English](docs/images/plume-en.png) | ![Edit menu](docs/images/plume-en-menu.png) |

## Features

- **Graphical screen** in the spirit of GEOS: proportional font, what you see is what you print.
- **1351 mouse** on port 1 (a USB mouse on the C64 Ultimate) **or joystick** on port 1 or 2, pull-down menus, dialog boxes.
- **Bold, italic, underline**, while typing or on a selection.
- **Accented characters** (French, Danish æ ø å, Hungarian á é í ó ö ő ú ü ű) on screen, in the text and on paper.
- **Mouse selection, cut, copy, paste, find.**
- **Documents up to 20,000 characters**, saved on drive 8. The *Open* list shows 15 documents per page (*More…* / *Back*).
- **Save as text**: a UTF-8 `.TXT` file you can read on a PC; formatting is lost (Plume asks first).
- **Four colour themes**: *Style → Themes* or `CTRL` + `←`.
- **Printing on a Commodore MPS-803 / MPS-801** (device 4), with 3 cm margins on A4:
  - *Graphics*: exactly what is on screen, accents and styles included;
  - *Text*: the printer's own characters, faster, without accents;
  - *Wide text*: double width.
- **The paper stops after the last line**, so short notes can be torn off.

## Usage

1. Copy [`dist/plume-en.crt`](dist/plume-en.crt) (or [`plume-fr.crt`](dist/plume-fr.crt)) to your SD card or flash cartridge.
2. Put a disk or a `.d64` in drive 8 for your documents. [`dist/plume.d64`](dist/plume.d64) is an empty one.
3. Start the cartridge.

**Danish edition** (`dist/plume-dk.crt`, English menus): `:` `;` `@` type æ ø å, and with `Shift` Æ Ø Å; `Shift` + `.` and `Shift` + `,` give `:` and `;`; `C=` + `@` gives `@`. `<`, `>`, `[` and `]` are not available in this edition. Every edition displays and prints æ ø å Æ Ø Å (the printer's Text mode prints them as a, o, a).

**Hungarian edition** (`dist/plume-hu.crt`, English menus): the `C=` layer follows the `AltGr` positions of the Hungarian Programmers layout (`hu_prog`) on a QWERTY base: `C=`+`E`/`Y`/`U`/`I` give é/ü/ú/í, `C=`+`O`/`P`/`Q`/`W` give ó/ö/ő/ű, `C=`+`A` gives á. Hold `Shift` as well for É Ü Ú Í Ó Ö Ő Ű Á. The Hungarian edition was created by **mkckOner**, who drew the letters and wrote the keyboard code.

Since version 2.3 HU, the `?` menu offers **Hide idle pointer**: the arrow disappears after 4 seconds without movement, so it no longer hides the text, and comes back on the first move or click. The option is off at startup; a `*` marks it when it is on. Idea and code by **mkckOner**.

Keys: `F1` save, `F3`/`F5`/`F7` bold/italic/underline, `F2`/`F4`/`F6` copy/paste/cut, `F8` find next, `CTRL`+`←` next colour theme, `RUN/STOP` cancels. Accented letters use `C=` plus a letter (see the table above): `C=`+`E` gives é, `C=`+`A` gives à, `C=`+`C` gives ç. In every edition, `C=`+`-` types an underscore `_`.

No mouse? A joystick in port 2 (or port 1) moves the pointer: one pixel per frame for precise aiming, then faster while you hold it. Fire clicks; hold fire while moving to select text. Port 2 is better: port 1 shares its wires with the keyboard, so Plume ignores the keyboard while a port 1 joystick is moving.

## Tested on

A Commodore 64 Ultimate (firmware 1.1.0) at 1 MHz and 64 MHz with a real MPS-803, and VICE 3.10. Also tested on an original C64 with a Kung Fu Flash 2 and joysticks (version 2.0). The Danish edition (2.1) has been tested in VICE so far; feedback from Danish users is welcome. The Hungarian edition (2.2) has also only been tested in VICE so far (screen and emulated MPS-803); feedback from Hungarian users is welcome. The 2.5 additions by mkckOner (text export, paged Open list, themes) have been tested in VICE.

## Norbert's REU edition, for the C64 Ultimate

Norbert ([nmakk](https://github.com/nmakk)) built a **REU edition** of Plume for C64s with a RAM expansion, such as the C64 Ultimate: multi-megabyte documents, undo, RTF import and export, quick save, a scrollbar, a full Hungarian keyboard layout, C64 Ultimate keyboard colours and much more. It lives in Norbert's repository: [github.com/nmakk/plume64](https://github.com/nmakk/plume64).

This repository keeps the original edition, which also runs on a C64 without any expansion. Plume 2.4 includes Norbert's fixes for lost keystrokes (an 8-bit timer that wrapped around dropped a key now and then) and for the flicker of the typed line and the status line. Thank you, Norbert!

## Plume online: write on your computer, print on the C64

[labbej.eu/plume](https://labbej.eu/plume) is an online text editor for Plume: write with bold, italic and underline (or paste from Word, or open a `.txt`, Markdown or `.docx` file), then download a `.d64` disk that Plume opens, ready to print on the MPS-803. French accents, Danish æ ø å and Hungarian á í ó ő ú ű are kept. Everything happens in your browser: your text is not sent anywhere.

## Building

`make`, `python3`, [cc65](https://github.com/cc65/cc65) and [VICE](https://vice-emu.sourceforge.io) are needed (`brew install cc65 vice` on macOS), then run `make`.

## License

[MIT](LICENSE). The unscii font is in the public domain; the cc65 runtime library linked into the program is under the zlib license.
