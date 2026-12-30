<div align="center">

<img src="phoenix-logo.png" width="280" alt="Phoenix Recovery">

# PHOENIX RECOVERY

*Bring your lost files back to life.*

![Windows](windows-badge.svg)
![Version](version-r10-badge.svg)
![License](license-badge.svg)
[![Downloads — Windows ZIP count](downloads-count.svg)](https://github.com/wagnerteam7/Phoenix-Recovery/releases)

**Phoenix Recovery 1.8 R10 · Windows x64 · 19.32 MiB**

[![Download 1.8 R10 for Windows x64](download-r10-button.svg)](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.10/Phoenix_Recovery_1.8.10_Windows_x64.zip)

[**Télécharger la 1.8 R10 / Download 1.8 R10**](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.10/Phoenix_Recovery_1.8.10_Windows_x64.zip) · [SHA-256](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.10/Phoenix_Recovery_1.8.10_Windows_x64.zip.sha256) · [Notes de version / Release notes](https://github.com/wagnerteam7/Phoenix-Recovery/releases/tag/v1.8.10)

[**Site officiel / Official website**](https://wagnerteam7.github.io/Phoenix-Recovery/)

</div>

---

## Nouveautés de la 1.8 R10 / What’s new in 1.8 R10

- NTFS : repli vers le secteur de démarrage de secours validé et recherche de partitions plus tolérante aux erreurs de lecture.
- Reconstruction expérimentale de PNG fragmentés sans métadonnées : deux fragments alignés, PNG non entrelacé de 128 Kio maximum, image hors ligne et contrôles CRC/zlib.
- EXT4 : meilleure tolérance aux erreurs de lecture d’inodes. La prise en charge reste expérimentale.
- Optimisation de la recherche et de la gestion des plages couvertes.

**English**

- NTFS: validated backup boot sector fallback and more resilient partition scanning.
- Experimental metadata-free PNG reconstruction: two aligned fragments, non-interlaced PNG files up to 128 KiB, offline image and CRC/zlib validation.
- EXT4: improved tolerance for inode read errors. Support remains experimental.
- Optimized coverage range lookup and management.

**Windows x64 :** exécutable non signé / unsigned executable.

## Version précédente 1.8 R9 / Previous release 1.8 R9

- En cas d’erreur de lecture de la MFT, Phoenix réessaie chaque entrée du bloc. Il signale les entrées illisibles et s’arrête après quatre échecs consécutifs.
- Pour les fichiers exFAT partiellement écrits, Phoenix remplace la fin non écrite par des zéros dans les aperçus et les fichiers récupérés. Phoenix Verify signale ces fichiers.
- Sur FAT32 et exFAT, Phoenix recrée les dossiers et gère les noms en double et les chemins longs.
- Le mode Espace libre reconnaît mieux les ZIP, ZIP64 et PDF qui se terminent exactement en limite de zone libre.

**English**

- If an NTFS MFT read fails, Phoenix retries each record in the block. It reports unreadable records and stops after four consecutive failures.
- For partially written exFAT files, previews and recovered files use zeros for the unwritten tail. Phoenix Verify flags these files.
- On FAT32 and exFAT, Phoenix restores folders and handles duplicate names and long paths.
- Free space mode now detects more ZIP, ZIP64 and PDF files ending exactly at a free-space boundary.

**Validation R8/R9 :** 89 tests réussis, dont 25 nouveaux tests ciblés, sur des images simulées sous Linux. La validation sous Windows et les essais sur matériel réel restent à effectuer.

**R8/R9 testing:** 89 tests passed, including 25 new targeted tests, on simulated disk images under Linux. Windows validation and testing on physical hardware are still pending.

### Espace libre / Free space

Dans **Smart Recovery → Espace libre uniquement**, analysez une copie d’image de volume ou une partition virtuelle. Ce mode prend en charge NTFS, FAT32, exFAT et, à titre expérimental, EXT2/3/4.

- Sélectionnez les fichiers sur plusieurs pages et récupérez-les sur un autre disque physique.
- Pour reprendre une analyse, choisissez **Analyser avec sauvegarde** et conservez le dossier contenant `Phoenix-R8.session`.
- Consultez le nouveau guide dans **Aide et soutien**. Une détection ne garantit pas la récupération.

**English** — Use **Smart Recovery → Free space only** on an offline volume image or virtual partition. NTFS, FAT32 and exFAT are supported. EXT2/3/4 remains experimental. Select files across pages and recover them to another physical disk. Choose **Scan and save** to resume later with `Phoenix-R8.session`. See **Help & support** for the updated guide.

## Vérification et mises à jour / Verification and updates

**Phoenix Verify** regroupe les résultats par état dans un bilan graphique. Sélectionnez un état pour afficher les fichiers concernés. Phoenix contrôle notamment la structure des vidéos, des JPEG et des PDF, ainsi que les CRC des archives compatibles.

**Phoenix Verify** groups recovered files by status in a visual summary. Select a status to see matching files. Checks include video container structure, JPEG and PDF structure, and CRCs in supported archives.

**Aide → Rechercher les mises à jour** · **Help → Check for updates**

## Screenshot / Capture d’écran

*1.8 R9 — Dark mode / Mode sombre*

![Phoenix Recovery 1.8 R9 — Windows interface, dark mode](phoenix-screenshot.png?v=189)

---

## English

Phoenix Recovery is a free data recovery application
designed to recover lost or accidentally deleted files.

### Features

- Physical drive and disk image scanning
- Direct recovery and Smart Recovery with pre-extraction selection
- Light and dark themes with saved preference
- Built-in update checker with side-by-side installation
- Automatic recovery engine selection
- NTFS / MFT recovery engine
- Deep signature scanning
- FAT32 / exFAT deleted directory entry scanning (limited to accessible directory entries)
- Experimental EXT2 / EXT3 / EXT4 deleted inode recovery (synthetic filenames; no journal replay)
- Live detections and access to completed files during recovery
- Optional unified per-file size limit
- Disk health information and resumable raw disk imaging (experimental)
- HTML / CSV result and SHA-256 duplicate group exports
- File format filtering
- Pause and resume recovery sessions
- Alternative destination drive when output space runs low
- Automatic hardware performance profiles
- Supported image and text preview during and after recovery
- Optional audio and video previews with external FFmpeg
- Integrity checks, status filters and a visual summary
- Multilingual interface (EN, FR, ES, RU, ZH)
- Recovery logs

## Français

Phoenix Recovery est un logiciel gratuit de récupération
de données sous Windows.

### Fonctionnalités

- Analyse des disques physiques et images disque
- Récupération directe et Smart Recovery avec sélection avant extraction
- Thèmes clair et sombre avec choix mémorisé
- Recherche de mises à jour intégrée et installation dans un dossier séparé
- Sélection automatique du moteur de récupération
- Moteur NTFS / MFT
- Analyse approfondie par signatures
- Recherche des entrées supprimées FAT32 / exFAT (répertoires accessibles uniquement)
- Récupération expérimentale EXT2 / EXT3 / EXT4 (inodes supprimés, noms synthétiques, sans rejouer le journal)
- Détections en direct et accès aux fichiers terminés pendant la récupération
- Limite de taille unifiée par fichier, facultative
- Informations sur la santé du disque et création d’image brute avec reprise (expérimental)
- Export HTML / CSV des résultats et groupes de doublons SHA-256
- Filtrage des formats de fichiers
- Pause et reprise des sessions
- Changement de lecteur de destination en cas de manque d’espace
- Profils de performances matériels automatiques
- Prévisualisation des images et textes compatibles pendant et après récupération
- Aperçus audio et vidéo avec FFmpeg installé séparément
- Contrôles d’intégrité, filtres par état et bilan graphique
- Interface multilingue (FR, EN, ES, RU, ZH)
- Journal de récupération

---

## Download / Téléchargement

[Phoenix Recovery 1.8 R10 — Windows x64](https://github.com/wagnerteam7/Phoenix-Recovery/releases/tag/v1.8.10)

[Direct ZIP download / Téléchargement direct](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.10/Phoenix_Recovery_1.8.10_Windows_x64.zip) · [SHA-256](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.10/Phoenix_Recovery_1.8.10_Windows_x64.zip.sha256)

SHA-256 · `f3dc646fbbfbbe138cc0cc573b1073f47c4915b691ec87a14ba00f56238c3232`

[Previous versions / Versions précédentes](https://github.com/wagnerteam7/Phoenix-Recovery/releases)

## Recovery engines / Moteurs de récupération

| Engine / Moteur | Description |
| --- | --- |
| Automatic / Automatique | Automatic engine selection / Sélection automatique du moteur |
| NTFS / MFT | NTFS file system metadata analysis / Analyse des métadonnées NTFS |
| Deep signatures / Signatures approfondies | File signature scanning / Recherche par signatures de fichiers |
| FAT32 / exFAT | Deleted directory entry scanning (experimental) / Recherche d’entrées supprimées (expérimental) |
| EXT2 / EXT3 / EXT4 | Experimental deleted inode recovery, synthetic filenames / Récupération expérimentale des inodes supprimés, noms synthétiques |

## Installation

1. Téléchargez le ZIP Windows x64 de la 1.8 R10. / Download the 1.8 R10 Windows x64 ZIP.
2. Extrayez tous les fichiers sur un disque distinct de la source. / Extract all files to a different physical drive from the source.
3. Lancez `PhoenixRecovery.exe`. / Run `PhoenixRecovery.exe`.

### Aperçus multimédias / Media previews

FFmpeg est facultatif. Pour lire jusqu’à 15 secondes d’audio ou de vidéo, installez FFmpeg pour Windows x64 séparément. Avant extraction, le fichier doit faire 8 Mio ou moins. La récupération et Phoenix Verify fonctionnent sans FFmpeg.

FFmpeg is optional. Install FFmpeg for Windows x64 separately to preview up to 15 seconds of audio or video. Before extraction, the file must be 8 MiB or smaller. Recovery and Phoenix Verify work without FFmpeg.

**Emplacements reconnus / Supported locations** (Windows)

- `C:\Program Files\FFmpeg\bin\ffmpeg.exe`
- `C:\Program Files\FFmpeg\ffmpeg.exe`

## Important

Récupérez toujours les fichiers sur un autre disque physique. Un extrait lisible ou un contrôle réussi ne garantit pas que le fichier est intact.

Always recover files to another physical drive. A playable preview or a successful check does not guarantee that the entire file is intact.

## Support

[Report a bug / Signaler un problème](https://github.com/wagnerteam7/Phoenix-Recovery/issues)

---

<div align="center">

**Developed by Yeti**

Proprietary Freeware — Not Open Source

© 2026 Yeti. All rights reserved.

</div>
