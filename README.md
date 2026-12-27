<div align="center">

<img src="phoenix-logo.png" width="280" alt="Phoenix Recovery">

# PHOENIX RECOVERY

*Bring your lost files back to life.*

![Windows](https://img.shields.io/badge/Windows-x64-0078D6?logo=windows)
![Version](https://img.shields.io/badge/Version-1.8_R2-blue)
![License](https://img.shields.io/badge/License-Freeware-green)
![Downloads](https://img.shields.io/github/downloads/wagnerteam7/Phoenix-Recovery/total?color=blue&label=Downloads)

**Phoenix Recovery 1.8 R2 · Windows x64 · 19.2 MiB**

[![Download 1.8 R2 for Windows x64](https://img.shields.io/badge/DOWNLOAD-1.8%20R2%20%7C%20WINDOWS%20x64-0066CC?style=for-the-badge)](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.2/Phoenix_Recovery_1.8.2_Windows_x64.zip)

[**Télécharger la 1.8 R2 / Download 1.8 R2**](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.2/Phoenix_Recovery_1.8.2_Windows_x64.zip) · [SHA-256](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.2/Phoenix_Recovery_1.8.2_Windows_x64.zip.sha256) · [Notes de version / Release notes](https://github.com/wagnerteam7/Phoenix-Recovery/releases/tag/v1.8.2)

[**Site officiel / Official website**](https://wagnerteam7.github.io/Phoenix-Recovery/)

</div>

---

## Nouveautés de la 1.8 R2 / What's new in 1.8 R2

**Recovery Engine Upgrade — v1.8.2**

**Disponible maintenant / Available now** — Windows x64, Freeware.

| Français | English |
| --- | --- |
| PNG : contrôle des blocs et CRC, fin IEND | PNG: chunk and CRC checks, IEND boundary |
| ZIP/ZIP64 : validation du répertoire central | ZIP/ZIP64: central directory validation |
| PDF : meilleure récupération des révisions incrémentales | PDF: improved incremental revision recovery |
| GPT : utilisation de la table secondaire valide | GPT: validated backup partition table fallback |
| FAT32/exFAT : avertissements et signalement des analyses partielles | FAT32/exFAT: warnings and partial scan reporting |

Les modes Direct et Smart Recovery restent disponibles. / Direct and Smart Recovery modes are preserved.

## Screenshot / Capture d’écran

*1.8 R1 — Dark mode / Mode sombre (interface de référence / reference interface)*

![Phoenix Recovery 1.8 R1 — Windows interface, dark mode](phoenix-screenshot.png)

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
- Result search and limited integrity checks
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
- Recherche dans les résultats et contrôles d’intégrité limités
- Interface multilingue (FR, EN, ES, RU, ZH)
- Journal de récupération

---

## Download / Téléchargement

[Phoenix Recovery 1.8 R2 — Windows x64](https://github.com/wagnerteam7/Phoenix-Recovery/releases/tag/v1.8.2)

[Direct ZIP download / Téléchargement direct](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.2/Phoenix_Recovery_1.8.2_Windows_x64.zip) · [SHA-256](https://github.com/wagnerteam7/Phoenix-Recovery/releases/download/v1.8.2/Phoenix_Recovery_1.8.2_Windows_x64.zip.sha256)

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

1. Téléchargez le ZIP Windows x64 de la 1.8 R2. / Download the 1.8 R2 Windows x64 ZIP.
2. Extrayez tous les fichiers sur un disque distinct de la source. / Extract all files to a different physical drive from the source.
3. Lancez `PhoenixRecovery.exe`. / Run `PhoenixRecovery.exe`.

## Important

Always recover files to a different physical drive.
Recovery results are not guaranteed. Integrity checks are limited; video playback and document rendering are not included.

Récupérez toujours sur un autre disque physique. Les contrôles d’intégrité sont limités et ne garantissent pas la récupération complète ; la lecture vidéo et le rendu des documents ne sont pas inclus.

## Support

[Report a bug / Signaler un problème](https://github.com/wagnerteam7/Phoenix-Recovery/issues)

---

<div align="center">

**Developed by Yeti**

Proprietary Freeware — Not Open Source

© 2026 Yeti. All rights reserved.

</div>
