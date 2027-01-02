<div align="center">

<img src="phoenix-logo.png" width="280" alt="Phoenix Recovery">

# PHOENIX RECOVERY

*Bring your lost files back to life.*

![Windows](windows-badge.svg)
![Version](version-r17-badge.svg)
![License](license-badge.svg)
[![Downloads — Windows ZIP count](downloads-count.svg)](https://github.com/wagnerteam7/Phoenix-Recovery/releases)

**Phoenix Recovery 1.8 R17 · Windows x64 · 20.27 MiB**

[![Download 1.8 R17 for Windows x64](download-r17-button.svg)](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.17/Phoenix_Recovery_1.8.17_Windows_x64.zip)

[**Télécharger la 1.8 R17 / Download 1.8 R17**](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.17/Phoenix_Recovery_1.8.17_Windows_x64.zip) · [SHA-256](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.17/Phoenix_Recovery_1.8.17_Windows_x64.zip.sha256) · [Notes de version / Release notes](https://github.com/wagnerteam7/Phoenix-Recovery/releases/tag/v1.8.17)

[**Site officiel / Official website**](https://wagnerteam7.github.io/Phoenix-Recovery/)

</div>

---

## Nouveautés de la 1.8 R17 / What's new in 1.8 R17

### Français

- Trois profils de reconstruction expérimentale sur image hors ligne : Rapide, Approfondi (4 fragments) et Expert (8 fragments).
- Sans métadonnées, le mode Expert peut reconstruire des PNG non entrelacés jusqu’à 100 Mio sous conditions, avec un écart maximal de 64 secteurs par raccord et certains écarts non alignés entre blocs IDAT. Vérification CRC et zlib.
- Si la MFT NTFS est exploitable et les clusters libres, reconstruction assistée de JPEG, PNG, ZIP, PDF et MP4. Sans MFT, les formats autres que PNG restent limités à deux fragments alignés et 128 Kio.
- Guide des commandes intégré, menu Analyse et crédit Benjamin B. dans À propos. Taille maximale de fichier réglable, 20 Go par défaut.
- Exécutable Windows x64 non signé. Les essais matériels restent nécessaires. Travaillez sur une copie de l’image, vers un autre disque.

### English

- Three experimental offline-image reconstruction profiles: Quick, Deep (4 fragments) and Expert (8 fragments).
- Without metadata, Expert mode supports selected non-interlaced PNG files up to 100 MiB, gaps of up to 64 sectors per join and selected unaligned gaps between IDAT chunks. CRC and zlib validation.
- NTFS MFT-assisted recovery of JPEG, PNG, ZIP, PDF and MP4 when usable metadata survives and clusters are free. Without MFT, other formats remain limited to two aligned fragments and 128 KiB.
- Command guide, Scan menu and Benjamin B. credit in About. Adjustable per-file limit, 20 GB by default.
- Unsigned Windows x64 executable. Hardware testing is still needed. Work from a copy of the image and recover to a separate drive.

La base de développement R17 a passé 396 tests Linux sur des images simulées, dont 24 nouveaux (5 tests graphiques ignorés). ZIP Windows corrigé fourni par l’auteur : intégrité ZIP et SHA-256 vérifiées. Les modifications locales et les essais matériels Windows ne sont pas couverts par ces résultats.

The R17 development base passed 396 Linux tests on simulated images, including 24 new tests (5 GUI tests skipped). The author's corrected Windows ZIP passed archive and SHA-256 checks. Local corrections and Windows hardware testing are not covered by those test results.

## Historique 1.8 R15 / Release history 1.8 R15

### Français

- Sur une image NTFS, Doctor compare la MFT et son miroir. Vous pouvez appliquer la stratégie recommandée sans démarrer l’analyse.
- Dans Outils → Partitions perdues, Phoenix peut combiner un en-tête GPT valide avec la table de secours ou reconnaître une entrée MBR sans signature après vérification des métadonnées NTFS. Les partitions proposées sont virtuelles.
- Sur image, Phoenix peut exploiter certains secteurs de secours FAT32 et exFAT, conserver des chemins NTFS partiels et contrôler les sommes CRC32C des superblocs EXT compatibles. EXT reste expérimental.
- Le plafond par fichier passe à 20 Go par défaut. Vous pouvez le modifier ou le désactiver. Les sessions conservent leur réglage.
- Exécutable Windows non signé. Les essais sur matériel réel restent nécessaires. Récupérez vos fichiers sur un autre disque physique.

### English

- On NTFS images, Doctor compares the MFT with its mirror. You can apply the recommended settings without starting a scan.
- Under Tools → Lost partitions, Phoenix can combine a valid GPT header with the opposite partition array or verify an entry from an unsigned MBR against NTFS metadata. The proposed partitions are virtual.
- On images, Phoenix can use selected FAT32 and exFAT backup boot sectors, retain partial NTFS paths and check CRC32C on compatible EXT superblocks. EXT remains experimental.
- The default per-file limit is now 20 GB. You can change or disable it. Saved sessions keep their own settings.
- Unsigned Windows executable. Hardware testing is still needed. Recover files to a separate physical drive.

## Historique 1.8 R13 / Release history 1.8 R13

### Français
- Phoenix Disk Doctor : diagnostic rapide dans Outils, relevé S.M.A.R.T., rapport HTML/TXT et recommandations adaptées aux informations disponibles.
- Par défaut, aucune lecture de secteur sur un disque physique. Contrôles de structures sur image ou sur disque stable avec option explicite, identité confirmée et télémétrie requise disponible.
- Contrôles limités MBR/GPT, NTFS/MFT, FAT32, exFAT et EXT expérimental. Arrêt à la première erreur de lecture détectée.
- Aucune réparation automatique. Les informations indisponibles restent signalées ; le diagnostic ne garantit pas la santé du support.

**Validation annoncée : 320 tests réussis sous Linux (dont 27 ciblés sur Disk Doctor), 5 tests graphiques ignorés. Essais Windows sur matériel réel encore nécessaires. Exécutable Windows non signé.**

### English
- Phoenix Disk Doctor: quick diagnostic in Tools, S.M.A.R.T. telemetry, HTML/TXT report and recommendations based on available information.
- No physical-disk sector reads by default. Structural checks on images or explicitly enabled on stable drives with confirmed identity and required telemetry.
- Limited MBR/GPT, NTFS/MFT, FAT32, exFAT and experimental EXT checks. Stops after the first detected read error.
- No automatic repair. Missing information is reported; the diagnostic cannot guarantee drive health.

**Reported validation: 320 tests passed under Linux (27 targeted Disk Doctor tests), 5 GUI tests skipped. Windows hardware testing remains necessary. The Windows executable is unsigned.**

## Historique 1.8 R12 / Release history 1.8 R12

### Français
- Smart Recovery explique l’indice de récupérabilité du fichier sélectionné. Le filtrage du catalogue utilise moins de mémoire temporaire.
- Contrôles renforcés sur les dossiers de destination et les sauvegardes de session. Pour une source brute, choisissez un autre disque physique local identifiable.
- L’imagerie affiche les zones et secteurs logiques touchés par les erreurs de lecture.
- Reconstruction JPEG expérimentale sur image hors ligne, limitée aux JPEG baseline avec marqueurs de redémarrage, deux fragments alignés et 128 Kio maximum. Le décodage ne garantit pas l’intégrité.

### English
- Smart Recovery explains the recovery estimate for the selected file. Catalogue filtering uses less temporary memory.
- Stronger checks for output folders and saved sessions. For raw sources, choose a separate identifiable local physical drive.
- Imaging shows affected ranges and logical sectors.
- Experimental JPEG reconstruction on offline images supports baseline JPEGs with restart markers, two aligned fragments and a 128 KiB limit. Decoding cannot guarantee integrity.

## Historique 1.8 R11 / Release history 1.8 R11

- Interface réorganisée : menus Fichier, Outils, Résultats, Paramètres et Aide ; stratégie distincte du moteur, bouton Pause/Reprendre unique et barre de résultats simplifiée.
- Taille par fichier réglable en octets, Ko, Mo ou Go : maximum de 1 Go par défaut (1 073 741 824 octets), minimum facultatif.
- Smart Recovery : filtre de qualité et avertissement sur l’espace estimé nécessaire à la destination.
- Recherche des doublons SHA-256 et export des rapports HTML/CSV désormais séparés.
- Reconstruction expérimentale de ZIP fragmentés sur image hors ligne : deux fragments alignés, 128 Kio maximum, méthodes Store/Deflate et contrôle CRC de chaque membre. Ne couvre pas les ZIP chiffrés, ZIP64 ou la fragmentation arbitraire.
- Création d’image brute : option de lecture en un seul passage ; un bloc illisible de 1 Mio peut être rempli de zéros. Trois passes restent le réglage par défaut.

**English**

- Reorganized interface: File, Tools, Results, Settings and Help menus; separate strategy and engine controls, a single Pause/Resume button and a streamlined results toolbar.
- Per-file size settings in bytes, KB, MB or GB: default maximum of 1 GB (1,073,741,824 bytes), optional minimum.
- Smart Recovery: quality filter and estimated destination-space warning.
- Independent SHA-256 duplicate search and HTML/CSV report export.
- Experimental fragmented ZIP reconstruction on offline images: two aligned fragments, up to 128 KiB, Store/Deflate methods and CRC validation for each member. Does not cover encrypted ZIP, ZIP64 or arbitrary fragmentation.
- Raw disk imaging: optional single-pass reading; an unreadable 1 MiB block may be zero-filled. Three passes remain the default.

**Validation annoncée : 276 tests réussis sous Linux, 5 tests graphiques ignorés ; validation Windows et essais sur matériel réel encore à effectuer. Exécutable Windows non signé.**

**Reported validation: 276 tests passed under Linux, 5 GUI tests skipped; Windows validation and testing on physical hardware remain pending. The Windows executable is unsigned.**

## Historique / Release history · 1.8 R10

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

## Historique 1.8 R9 / Release history 1.8 R9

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

*1.8 R17 — Dark mode / Mode sombre*

![Phoenix Recovery 1.8 R17 — Windows interface, dark mode](phoenix-screenshot.png?v=1817)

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
- Configurable per-file maximum (default 20 GB) and optional minimum
- Phoenix Disk Doctor: quick disk diagnostic, S.M.A.R.T. telemetry and HTML / TXT recommendations report
- Disk health information and resumable raw disk imaging (experimental)
- Independent SHA-256 duplicate search and HTML / CSV result reports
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
- Taille maximale réglable par fichier (20 Go par défaut) et minimum facultatif
- Phoenix Disk Doctor : diagnostic rapide, télémétrie S.M.A.R.T. et rapport de recommandations HTML / TXT
- Informations sur la santé du disque et création d’image brute avec reprise (expérimental)
- Recherche des doublons SHA-256 et export HTML / CSV indépendants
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

[Phoenix Recovery 1.8 R17 — Windows x64](https://github.com/wagnerteam7/Phoenix-Recovery/releases/tag/v1.8.17)

[Direct ZIP download / Téléchargement direct](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.17/Phoenix_Recovery_1.8.17_Windows_x64.zip) · [SHA-256](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.17/Phoenix_Recovery_1.8.17_Windows_x64.zip.sha256)

SHA-256 · `c6744bc90545cb8ea1df2ce16f403548d0f4a196c2da1f2325877ba182c86ccb`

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

1. Téléchargez le ZIP Windows x64 de la 1.8 R17. / Download the 1.8 R17 Windows x64 ZIP.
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

Proprietary Freeware — Benjamin B.

© 2026 Yeti. All rights reserved.

</div>
