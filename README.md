# PADA FFmpeg ToolKit ALL-IN-ONE ⚡

> **The Ultimate Local Cyber-Studio Multimedia Suite powered by FFmpeg & FastAPI**  
> *La suite logicielle locale ultime de post-production et de traitement multimédia propulsée par FFmpeg & FastAPI.*

[![Release - v1.3.0](https://img.shields.io/badge/Version-v1.3.0-10b981)](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit/releases)
[![OS - Windows 10/11](https://img.shields.io/badge/OS-Windows%2010%20%7C%2011%20(64--bit)-0078D6?logo=windows&logoColor=white)](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit/releases)
[![Engine - FFmpeg 7.1](https://img.shields.io/badge/Engine-FFmpeg%207.1%20%2B%20FFprobe-007808?logo=ffmpeg&logoColor=white)](https://ffmpeg.org)
[![UI - HUD Dark Studio](https://img.shields.io/badge/UI-Cyber--Dark%20HUD%20Studio-38bdf8)](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit)
[![License - Freeware](https://img.shields.io/badge/License-Freeware-blue)](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit)
[![Language - Bilingual](https://img.shields.io/badge/Lang-🇬🇧%20EN%20%7C%20🇫🇷%20FR-purple)](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit)

<br>

[![Download Latest Release](https://img.shields.io/badge/📥_DOWNLOAD_WINDOWS_.ZIP-TÉLÉCHARGER_(RELEASES_v1.3.0)-10b981?style=for-the-badge)](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit/releases/latest)
[![Official GitHub Repository](https://img.shields.io/badge/🐙_OFFICIAL_GITHUB_PAGE-OUVRIR_LA_PAGE_GITHUB-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit)

- 👉 **🇬🇧 Direct Links**: **[Download Page (GitHub Releases)](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit/releases/latest)** • **[Direct `.ZIP` Download](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit/releases/latest/download/PADA_FFmpeg_ToolKit.zip)** • **[Main GitHub Repository](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit)**
- 👉 **🇫🇷 Liens Directs** : **[Page de Téléchargement (GitHub Releases)](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit/releases/latest)** • **[Téléchargement Direct du `.ZIP`](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit/releases/latest/download/PADA_FFmpeg_ToolKit.zip)** • **[Page Principale GitHub](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit)**

---

## 🆕 What's New in v1.3.0 / Nouveautés de la v1.3.0

### 🇬🇧 English — Release Highlights (v1.3.0)
- **📸 Precision Extraction Monitor (`Extract Images & Audio`)**: Brand-new full-width video player with millisecond HUD (`HH:MM:SS.mmm`), frame counter (`Frame #X • FPS`), scrubbable timeline, frame-by-frame transport (`Start`, `-5s`, `-1s`, `-1 Frame`, `Play`, `+1 Frame`, `+1s`, `+5s`, `End`), quick capture shortcut (`C`), and bidirectional **`Go`** buttons to preview any timecode or frame number before extracting with FFmpeg.
- **🎞️ Reusable Surgical Monitors in *Advanced Toolbox***: Dedicated frame-accurate players now integrated into **Animated GIF / WebP** (Start/End handles + loop preview), **Test Sample Generator** (synced `%` / duration handles + loop preview), and **Rotation & Mirror** (live CSS orientation preview before encoding).
- **↕️ Resizable Video Viewports (Aspect Ratio Preserved)**: Drag the discreet handle under any studio video monitor to enlarge or shrink the player height smoothly — **zero distortion** (`object-fit: contain`), double-click to reset, and height automatically remembered.
- **📁 Smart Export Destination Selector (Left Panel)**: Three always-visible radio options — **Alongside source file (`PADA_FFmpeg_Output`)** *(default)*, **Project `output/` folder**, or **Custom folder** (native Windows folder picker) — with live resolved destination preview, automatic fallback to `output/` if read-only or temporary, and folder creation **only when a real export runs** (no empty folders).
- **✅ Universal "Last Export" Quick Action Bar**: Appears automatically after any completed export with one-click **Open folder** (Windows Explorer) and **Load into workspace** (instant workflow chaining).
- **🎵 Audio Album-Art Preview Fix**: Audio files (`.mp3`, `.flac`, `.m4a`, `.ogg`, etc.) with embedded cover art no longer trigger unnecessary video proxy generation.

### 🇫🇷 Français — Points Clés de la Mise à Jour (v1.3.0)
- **📸 Moniteur d'Extraction Chirurgical (`Extraction Images & Son`)** : Nouveau grand lecteur vidéo pleine largeur avec HUD milliseconde (`HH:MM:SS.mmm`), compteur de frames (`Frame #X • FPS`), timeline glissable, transport complet (`Début`, `-5s`, `-1s`, `-1 Frame`, `Lecture`, `+1 Frame`, `+1s`, `+5s`, `Fin`), raccourci de capture rapide (`C`) et boutons **`Aller`** pour vérifier visuellement un timecode ou un numéro de frame avant l'extraction FFmpeg.
- **🎞️ Moniteurs Chirurgicaux dans la *Boîte à Outils Avancée*** : Lecteurs précis désormais intégrés à **GIF / WebP Animé** (poignées Début/Fin + lecture en boucle), **Échantillon Test (Sample)** (synchronisation `%` / durée + boucle) et **Rotation & Miroir** (aperçu visuel en direct avant encodage).
- **↕️ Lecteurs Vidéo Redimensionnables (Proportions Préservées)** : Glissez la fine poignée sous chaque grand lecteur vidéo pour l'agrandir ou le réduire en direct (confort idéal sur écran 2K/4K), **sans aucune déformation** (`object-fit: contain`), double-clic pour réinitialiser et hauteur mémorisée automatiquement.
- **📁 Sélecteur de Destination des Exports (Volet Gauche)** : 3 choix radio toujours visibles — **À côté du fichier (`PADA_FFmpeg_Output`)** *(par défaut)*, **Dossier `output/` du projet**, ou **Dossier personnalisé** (explorateur Windows natif) — avec aperçu en direct du vrai chemin, repli automatique sur `output/` si lecture seule ou temporaire, et création du dossier **uniquement lors d'un vrai traitement** (aucun dossier vide créé pour rien).
- **✅ Barre Universelle « Dernier export »** : Apparaît automatiquement à la fin de chaque export avec **Ouvrir le dossier** (Explorateur Windows) et **Charger dans l'atelier** (chaînage en 1 clic d'une autre action).
- **🎵 Correctif Aperçu Audio avec Pochette** : Les fichiers audio (`.mp3`, `.flac`, `.m4a`, `.ogg`, etc.) contenant une pochette d'album ne déclenchent plus de tentative inutile de proxy vidéo.

---

<details>
<summary><b>📋 Previous Release / Version précédente : v1.2.0</b></summary>

## 🆕 What's New in v1.2.0 / Nouveautés de la v1.2.0 (Christmas Edition 🎄)

### 🇬🇧 English — Release Highlights (v1.2.0)
- **🎓 Brand-New Dedicated Tab `Chapters & Tutorial` (OBS Studio Workflow)**: Create timed explanatory lower-third/header banners (`Start`, `End`, `Chapter Title` + multi-line explanation) with live video preview, 3 visual themes (*Cyber-Dark*, *Cinema Gold*, *High-Contrast Light*), soft fade-in/out, **simultaneous permanent Copyright burn-in in the same single pass**, **real interactive native MP4/MKV chapters** (navigable in VLC / players), one-click **YouTube Timestamps** copy, and JSON save/load!
- **⏱️ Single & Multi-Zone Speed Ramping (`[IN ➜ OUT]`) + Dedicated Monitor**: Apply speed changes (`%`, multiplier, or target duration) to **one zone OR multiple independent zones in a single FFmpeg pass** (e.g. `25%` slow-mo, `400%` fast-forward, `50%` slow-mo — everything in between stays at `1x` normal speed!). Includes a dedicated interactive video monitor with draggable NLE handles, frame-by-frame stepping, zone loop playback, timeline highlights, and per-zone mute option.
- **✨ Studio Video & Audio Transitions (`xfade` / `acrossfade`)**: Smooth synced transitions (*Crossfade*, *Dip to Black*, *White Flash*, *Slide*, *Wipe*, *Iris Circle Open* — `0.5s` to `2.0s`) when merging **Multi-Segments** or assembling clips in the **Multi-Video Sequencer**.
- **🖼️+T Combined Watermark (`Logo PNG + Text` in 1 Pass)**: Overlay a transparent PNG logo **and** an independent text watermark simultaneously (e.g. store logo top-right + artist name bottom-left) with two independent draggable boxes and anchor grids in a single encoding pass.
- **📱 Universal Smartphone & Drone Preview Engine (GPU NVENC)**: Automatic background preview proxy (with **HDR ➔ SDR BT.709 tonemapping** & zero flicker!) for **HEVC/H.265**, **10-bit HDR10+**, high-resolution portrait videos (`> 2160px`, e.g. Samsung S23+ / iPhone Pro), and legacy formats (`.flv`, `.avi`, `.wmv`). Your original file stays untouched for lossless `-c copy` cutting, and all H.264 exports enforce universal **8-bit `yuv420p` + `+faststart`**.
- **🧭 Smarter Multi-Drive Drag & Drop + Scrollable Tab Bar**: Drag & Drop now resolves files across **all drives (`C:`–`Z:`), NAS, open Explorer windows, and USB MTP devices**, and the main tab bar scrolls horizontally with the mouse wheel (Firefox & Chromium).

### 🇫🇷 Français — Points Clés de la Mise à Jour (v1.2.0)
- **🎓 Nouvel Onglet dédié `Chapitres & Tutoriel` (Spécial OBS Studio)** : Créez une liste chronologique de bandeaux explicatifs horodatés (`Début`, `Fin`, `Titre de chapitre` + phrase multi-lignes) avec aperçu vidéo en direct, 3 thèmes (*Cyber-Dark*, *Cinéma Or*, *Clair*), fondus doux, **gravure simultanée du Copyright permanent en 1 seule passe**, **vrais chapitres natifs interactifs MP4/MKV** (navigables dans VLC / lecteurs), copie **Chapitrage YouTube** en 1 clic et sauvegarde/chargement JSON !
- **⏱️ Speed Ramping 1 Zone & Multi-Zones (`[IN ➜ OUT]`) + Moniteur Dédié** : Accélérez ou ralentissez **une plage OU plusieurs plages indépendantes dans la même vidéo en 1 seule passe FFmpeg** (ex: `25%`, `400%`, `50%` — tout le reste demeure à vitesse normale `1x`). Inclut un moniteur interactif dédié avec poignées `[IN]`/`[OUT]`, navigation image par image, boucle sur la zone, surbrillance timeline et option silence sur les zones modifiées.
- **✨ Transitions Studio Vidéo & Audio (`xfade` / `acrossfade`)** : Transitions fluides synchronisées (*Fondu enchaîné*, *Fondu au noir*, *Flash blanc*, *Glissement*, *Volet*, *Ouverture circulaire Iris* — de `0.5 s` à `2.0 s`) lors de la fusion **Multi-Segments** et dans le **Séquenceur Multi-Vidéos**.
- **🖼️+T Filigrane Combiné (`Logo PNG + Texte` en 1 Passe)** : Superposez simultanément un logo PNG transparent **et** un texte indépendant (ex: logo en haut à droite + nom en bas à gauche) avec 2 cadres déplaçables librement à la souris et 2 grilles d'ancrage, encodés en une seule passe.
- **📱 Moteur d'Aperçu Universel Smartphones & Drones (Accéléré GPU NVENC)** : Génération automatique d'un proxy d'aperçu fluide (avec **tonemapping HDR ➔ SDR BT.709** sans scintillement !) pour les vidéos **HEVC/H.265**, **10-bit HDR10+**, portrait haute résolution (`> 2160 px`, ex: Samsung S23+ / iPhone Pro) et anciens formats (`.flv`, `.avi`, `.wmv`). Votre fichier original reste intact pour la découpe directe `-c copy` sans perte, et tous les exports H.264 forcent le standard universel **8-bit `yuv420p` + `+faststart`**.
- **🧭 Glisser-Déposer Multi-Disques Amélioré & Barre d'Onglets à la Molette** : Le Drag & Drop retrouve automatiquement vos fichiers sur **tous les disques (`C:`–`Z:`), NAS, fenêtres Explorer ouvertes et USB**, et la barre d'onglets défile à l'horizontale avec la molette de la souris (Firefox & Chromium).

</details>

---

<details>
<summary><b>📋 Previous Release / Version précédente : v1.1.0</b></summary>

## 🆕 What's New in v1.1.0 / Nouveautés de la v1.1.0

### 🇬🇧 English — Release Highlights (v1.1.0)
- **🎥 Full-Width Surgical Editing Monitor & Millisecond Precision (`HH:MM:SS.mmm`)**: Brand-new wide studio player in *Editing & Cutting* featuring an interactive `[IN ➜ OUT]` visual timeline with draggable handles, frame-by-frame stepping (`±1 Frame` calibrated to native FPS), slow-motion scrubbing (`0.25x` to `2.0x`), `-2s` end-cut previewer, transparent AC3/EAC3/DTS audio bridge, and NLE keyboard shortcuts (`Space`, `←/→`, `Shift+←/→`, `I`, `O`).
- **📐 Resolution Scaling & FPS Conversion**: Target resolution selector (`Original`, `4K 2160p`, `1080p`, `720p`, `480p`) and frame-rate converter (`60`, `50`, `30`, `29.97`, `25`, `24`, `23.976 FPS`) added to *Format Converter*.
- **⏱️ Time Speed, Slow-Motion & Exact Target Duration**: Speed up or slow down media by percentage (`5%` to `2000%`) **or by specifying an exact target final duration (`HH:MM:SS`)**, featuring pitch-preserving chained `atempo`, 60 FPS `minterpolate` Slow-Mo, and smooth `tmix` Motion-Blur Time-Lapse.
- **🎚️ Audio Volume & Broadcast Normalization (`EBU R128`)**: Smart `-16 LUFS` loudness normalization or manual decibel gain (`-30 dB` to `+30 dB`) with lossless video stream copy (`-c:v copy`, processed in seconds).
- **🎞️ High-Quality Animated GIF & WebP Creator**: 2-stage Lanczos + Sierra2 custom 256-color palette engine and animated WebP exporter with instant inline preview.
- **🔄 Geometric Rotation & Mirror Flip**: `90° CW`, `90° CCW`, `180°`, Horizontal & Vertical Flip with automatic smartphone rotation metadata reset and lossless audio copy.
- **💬 External Subtitles Import & Burn-in (`.srt`, `.ass`, `.ssa`, `.vtt`)**: Add toggleable soft-subtitles in 2 seconds (`-c copy`) with language/title/default tags, or burn subtitles permanently into video frames (*Hardsub*).

### 🇫🇷 Français — Points Clés de la Mise à Jour (v1.1.0)
- **🎥 Grand Moniteur de Montage Chirurgical & Précision au Millième (`HH:MM:SS.mmm`)** : Nouveau lecteur studio pleine largeur dans *Montage & Découpe* avec timeline visuelle `[IN ➜ OUT]` à poignées déplaçables, navigation image par image (`±1 Frame` calée sur le vrai FPS), lecture au ralenti (`0.25x` à `2.0x`), testeur de fin de coupe (`-2s`), pont audio AC3/EAC3/DTS transparent et raccourcis clavier (`Espace`, `←/→`, `Maj+←/→`, `I`, `O`).
- **📐 Redimensionnement (Scale) & Conversion de FPS** : Choix de la résolution cible (`Originale`, `4K 2160p`, `1080p`, `720p`, `480p`) et de la cadence d'images (`60`, `50`, `30`, `29.97`, `25`, `24`, `23.976 FPS`) dans le *Convertisseur de Format*.
- **⏱️ Vitesse Temporelle, Slow-Motion & Durée Cible Exacte** : Accélérez ou ralentissez un média par pourcentage (`5 %` à `2000 %`) **ou en fixant directement la durée finale souhaitée (`HH:MM:SS`)**, avec préservation du timbre vocal (`atempo` chaîné), Slow-Motion `60 FPS` interpolé (`minterpolate`) et Time-Lapse fluide Motion-Blur (`tmix`).
- **🎚️ Volume Audio & Normalisation Broadcast (`EBU R128`)** : Normalisation intelligente `-16 LUFS` ou gain manuel en décibels (`-30 dB` à `+30 dB`) sans réencoder l'image (`-c:v copy`, exécuté en quelques secondes).
- **🎞️ Créateur de GIF & WebP Animé Haute Qualité** : Moteur à palette dédiée 256 couleurs (Lanczos + Sierra2) et WebP animé avec prévisualisation intégrée.
- **🔄 Rotation Géométrique & Miroir** : Rotations `90° Horaire`, `90° Anti-horaire`, `180°`, Miroirs Horizontal et Vertical avec réinitialisation du tag smartphone et copie audio sans perte.
- **💬 Import & Incrustation de Sous-titres Externes (`.srt`, `.ass`, `.ssa`, `.vtt`)** : Ajout de piste douce activable en 2 secondes (`-c copy`) avec langue/titre/défaut, ou gravure définitive dans l'image (*Hardsub*).

</details>

---

## 🇬🇧 English Documentation

### 🌟 Overview
**PADA FFmpeg ToolKit ALL-IN-ONE** is a standalone, offline, production-grade desktop application that unleashes the full power of FFmpeg through a sleek **Cyber-Dark HUD Studio** interface.

- **100% Standalone**: Zero prerequisites. Neither Python nor FFmpeg needs to be installed on your PC.
- **100% Offline & Private**: Your media files never leave your local machine or NAS.
- **Ultra-Fast Passthrough Mode**: Lossless stream remuxing without re-encoding (`-c copy`) whenever possible.
- **Natively Bilingual**: Instant one-click switch between English (`🇬🇧 EN`) and French (`🇫🇷 FR`).

### ✨ Complete Studio Capabilities (10 Modules + 11 Pro Tools)
1. **🔍 Inspector & Track Manager (Lossless Remuxing)**: Inspect full video/audio/subtitle/chapter metadata, preview audio tracks live, reorder streams, change default dispositions, edit track titles/languages, or batch-process entire TV series season folders (`-c copy`, 1–2 sec/episode).
2. **✂️ Surgical Editing, Trimming & Concatenation**: Full-width NLE video monitor with **millisecond precision (`HH:MM:SS.mmm`)**, interactive `[IN ➜ OUT]` timeline, frame-by-frame stepping, multi-segment ad/commercial removal with auto-merge, and multi-video sequencer.
3. **📦 Smart File Splitting & Express Reassembly**: Split large videos by target file size (e.g. `24 MB` for Discord/Email, `100 MB`), fixed duration, or `N` equal parts, and merge split parts back in one click.
4. **🔄 Universal Format Converter (Scale & FPS)**: Instant container remuxing (`MP4`, `MKV`, `MOV`, `WebM`, `TS`, `AVI`) or high-quality transcoding (`H.264`, `H.265/HEVC`, `VP9`, `AV1`) with CRF quality control, resolution scaling (`4K` down to `480p`), and FPS conversion.
5. **🎯 Surgical Extraction (Frames, Audio & Pure Video)**: Extract the first frame, final frame, custom timestamp/frame (`PNG`, `JPG`, `WebP`), demux pure silent video, or extract audio tracks (`Original Copy`, `MP3`, `AAC`, `FLAC`, `WAV`).
6. **🖼️ Interactive Visual Cropping (Crop)**: Dynamic 8-handle interactive crop frame over live video preview, aspect ratio presets (`16:9`, `9:16`, `1:1`, `4:3`, `21:9`), and one-click automatic black-bar detection (`cropdetect`).
7. **🖋️ Watermark, Transparent Logo & Dynamic Censorship**: Custom text typography, **transparent PNG logo overlay** (resizable & opacity-controlled), and draggable blur/mosaic censorship zones with temporal start/end and fade-in/out.
8. **📑 Contact Sheet Generator**: High-resolution timestamped thumbnail grids with technical metadata headers, equidistant single-page or multi-page interval modes, and built-in gallery viewer.
9. **🛠️ Advanced Pro Toolbox (11 Specialized Engines)**:
   - **🛡️ Integrity Scan**: Fast container & packet corruption check without heavy disk writes.
   - **🧪 Test Sample Generator**: Extract a quick 15s/30s/60s sample at 50% duration to test encoding settings.
   - **🌈 HDR ➔ SDR (BT.709) Tonemapping**: Convert washed-out HDR10/HLG video to natural SDR (`Reinhard`, `Mobius`, `Hable`).
   - **🎥 2-Pass Video Stabilization (`VidStab`)**: Smooth shaky handheld or action-cam footage.
   - **🔇 Spectral FFT Audio & 3D Video Denoising**: Remove microphone hiss (`afftdn`) and video grain (`hqdn3d`).
   - **🔊 Smart 5.1/7.1 ➔ 2.0 Stereo Downmix**: Balanced stereo conversion with `+3 dB` center-channel dialogue boost.
   - **⏱️ Speed, Slow-Motion & Target Duration**: `5%–2000%` speed or exact target duration (`HH:MM:SS`), natural voice `atempo`, and 60 FPS Cinema Smoothing.
   - **🎚️ Audio Volume & Broadcast Loudness (`EBU R128`)**: Smart `-16 LUFS` normalization or fixed `dB` gain (`-c:v copy`).
   - **🎞️ Animated GIF & WebP Creator**: High-definition 256-color custom palette GIFs and ultra-light animated WebPs.
   - **🔄 Rotate & Flip**: `90° Right`, `90° Left`, `180°`, Horizontal & Vertical Mirror Flip.
   - **💬 External Subtitles (`.srt` / `.ass`)**: Instant lossless soft-track muxing or permanent Hardsub burn-in.
10. **📋 Global Batch Queue**: Queue tasks from across the entire suite and run sequential batch processing with live WebSocket telemetry.

### 🚀 Quick Installation & Startup (English)
1. Go to the **[Releases](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit/releases)** section on the right side of the GitHub page.
2. Download the latest **`PADA_FFmpeg_ToolKit.zip`** archive.
3. Extract the `.zip` archive anywhere on your PC (or onto a portable USB drive).
4. Double-click **`lancer_app.bat`**:
   - The local engine starts immediately.
   - Your default web browser opens automatically on the Studio HUD interface (`http://127.0.0.1:8765`).
   - Click **`🇬🇧 EN`** in the top-right header to switch the entire interface to English (your choice is saved automatically).

### ⚙️ System Requirements (English)
- **Operating System**: Windows 10 or Windows 11 (64-bit)
- **Memory (RAM)**: 4 GB minimum (8 GB+ recommended for heavy 4K videos)
- **Web Browser**: Any modern browser (Edge, Chrome, Firefox, Brave, Opera)
- **Zero Extra Dependencies**: FFmpeg 7.1, FFprobe, and the compiled native engine are 100% bundled inside the archive.

### 📜 License & Rights (English)
© DP Soft — 2026. All rights reserved.  
Provided as **Freeware** for local personal and professional use.

---

## 🇫🇷 Documentation en Français

### 🌟 Présentation Générale
**PADA FFmpeg ToolKit ALL-IN-ONE** est une suite multimédia locale autonome, hors-ligne et de grade industriel qui libère toute la puissance de FFmpeg à travers une interface **Cyber-Dark HUD Studio** fluide et intuitive.

- **100 % Autonome** : Aucun prérequis. Ni Python, ni FFmpeg à installer sur votre PC.
- **100 % Hors-ligne & Confidentiel** : Vos fichiers vidéo ne quittent jamais votre ordinateur ou votre NAS.
- **Mode Passthrough Ultra-rapide** : Remuxage sans perte et sans réencodage (`-c copy`) dès que l'opération le permet.
- **Bilingue Natif** : Bascule instantanée entre le Français (`🇫🇷 FR`) et l'Anglais (`🇬🇧 EN`) en un clic.

### ✨ Capacités Complètes de la Suite (10 Ateliers + 11 Outils Pro)
1. **🔍 Inspecteur & Gestionnaire de Pistes (Remuxage sans perte)** : Inspectez toutes les métadonnées vidéo/audio/sous-titres/chapitres, pré-écoutez les pistes audio en direct, réordonnez les flux, changez les pistes par défaut, éditez les titres/langues, ou traitez automatiquement tout un dossier de saison de série (`-c copy`, 1 à 2 sec/épisode).
2. **✂️ Montage Chirurgical, Découpe & Concaténation** : Grand moniteur vidéo pleine largeur avec **précision au millième (`HH:MM:SS.mmm`)**, timeline visuelle `[IN ➜ OUT]`, avance image par image (`±1 Frame`), suppression de coupures/pubs multi-segments avec fusion, et séquenceur d'assemblage multi-vidéos.
3. **📦 Scission Intelligente & Réassemblage Express** : Découpez les fichiers lourds par taille maximale (ex: `24 Mo` pour Discord/Email, `100 Mo`), par durée fixe ou en `N` parties égales, et recollez vos morceaux en un clic.
4. **🔄 Convertisseur de Format Universel (Résolution & FPS)** : Changement de conteneur instantané (`MP4`, `MKV`, `MOV`, `WebM`, `TS`, `AVI`) ou réencodage haute qualité (`H.264`, `H.265/HEVC`, `VP9`, `AV1`) avec réglage CRF, redimensionnement (`4K` vers `1080p`/`720p`/`480p`) et conversion de cadence FPS.
5. **🎯 Extraction Chirurgicale (Images, Audio & Vidéo Pure)** : Extrayez la première frame, la dernière frame, une image précise (`PNG`, `JPG`, `WebP`), la vidéo pure sans son, ou la bande-son (`Copie originale`, `MP3`, `AAC`, `FLAC`, `WAV`).
6. **🖼️ Recadrage Visuel Interactif (Crop)** : Cadre dynamique à 8 poignées directement sur la vidéo, presets de ratios (`16:9`, `9:16`, `1:1`, `4:3`, `21:9`) et détection automatique des bandes noires (`cropdetect`).
7. **🖋️ Filigrane, Logo PNG Transparent & Censure Dynamique** : Incrustation de texte personnalisé, **superposition de logo PNG à fond transparent** (taille et opacité réglables) et zones de floutage/mosaïque déplaçables à la souris avec contrôle temporel et fondus.
8. **📑 Générateur de Planche Contact** : Planches de vignettes horodatées haute définition avec bandeau technique, mode page unique équidistante ou multi-pages par intervalle, et galerie intégrée.
9. **🛠️ Boîte à Outils Avancée (11 Moteurs Spécialisés)** :
   - **🛡️ Scan d'Intégrité** : Vérification rapide des corruptions de paquets et ruptures d'horodatage sans écriture disque.
   - **🧪 Échantillon Test (Sample)** : Extrait rapide de 15s/30s/60s au milieu du média pour valider un encodage.
   - **🌈 Tonemapping HDR ➔ SDR (BT.709)** : Convertit les vidéos HDR10/HLG délavées en couleurs SDR naturelles (`Reinhard`, `Mobius`, `Hable`).
   - **🎥 Stabilisation Vidéo Double Passe (`VidStab`)** : Corrige les tremblements de caméra portée ou smartphone.
   - **🔇 Débruitage Spectral FFT Audio & Vidéo 3D** : Élimine le souffle micro (`afftdn`) et atténue le grain vidéo (`hqdn3d`).
   - **🔊 Downmix Intelligent 5.1/7.1 ➔ Stéréo 2.0** : Mixage stéréo équilibré avec rehaussement `+3 dB` de la clarté des dialogues.
   - **⏱️ Vitesse, Slow-Motion & Durée Cible** : Vitesse `5 %–2000 %` ou durée finale exacte (`HH:MM:SS`), timbre vocal préservé (`atempo`) et Fluidification Cinéma 60 FPS.
   - **🎚️ Volume & Normalisation Broadcast (`EBU R128`)** : Normalisation `-16 LUFS` anti-saturation ou gain fixe en `dB` (`-c:v copy`).
   - **🎞️ Créateur de GIF & WebP Animé HD** : Palette dédiée 256 couleurs Lanczos + Sierra2 et WebP animé ultra-léger.
   - **🔄 Rotation & Miroir** : `90° Droite`, `90° Gauche`, `180°`, Miroir Horizontal et Vertical.
   - **💬 Sous-titres Externes (`.srt` / `.ass`)** : Muxage doux instantané sans réencodage ou gravure permanente Hardsub.
10. **📋 File d'Attente Globale (Batch Queue)** : Empilez vos tâches depuis tous les ateliers et lancez le traitement par lot séquentiel avec suivi WebSocket en direct.

### 🚀 Installation & Démarrage Rapide (Français)
1. Rendez-vous dans la section **[Releases](https://github.com/Scouby-12/PADA-FFmpeg-ToolKit/releases)** à droite de la page GitHub.
2. Téléchargez la dernière archive **`PADA_FFmpeg_ToolKit.zip`**.
3. Décompressez l'archive où vous le souhaitez sur votre disque (ou sur une clé USB portable).
4. Double-cliquez sur **`lancer_app.bat`** :
   - Le serveur local démarre immédiatement.
   - Votre navigateur web s'ouvre automatiquement sur l'interface Studio (`http://127.0.0.1:8765`).
   - Basculez à tout moment entre **`🇫🇷 FR`** et **`🇬🇧 EN`** en haut à droite (votre préférence est mémorisée).

### ⚙️ Prérequis Système (Français)
- **Système d'exploitation** : Windows 10 ou Windows 11 (64-bit)
- **Mémoire (RAM)** : 4 Go minimum (8 Go ou plus recommandés pour les fichiers 4K volumineux)
- **Navigateur** : Tout navigateur web moderne (Edge, Chrome, Firefox, Brave, Opera)
- **Zéro installation supplémentaire** : FFmpeg 7.1, FFprobe et le moteur natif compilé sont intégralement inclus dans le package.

### 📜 Licence & Droits (Français)
© DP Soft — 2026. Tous droits réservés.  
Logiciel distribué gratuitement (**Freeware**) pour un usage personnel et professionnel local.

---

## 📸 Visual Tour & Screenshots / Galerie Complète de l'Interface

> *🇬🇧 All screenshots below showcase the English UI (`🇬🇧 EN`). The entire application switches instantaneously between English and French.*  
> *🇫🇷 Les captures ci-dessous présentent l'interface en mode Anglais (`🇬🇧 EN`). Toute l'application bascule instantanément entre le Français et l'Anglais.*

| Module (`🇬🇧 EN` / `🇫🇷 FR`) | Screenshot / Capture d'écran |
| :--- | :--- |
| **00. Startup Console**<br>*Console de Démarrage* | ![Startup Console](screenshots/Capture_00_Console_CMD.PNG) |
| **01. Inspector & Track Manager**<br>*Inspecteur & Gestionnaire de Pistes* | ![Inspector & Tracks](screenshots/Capture_01_Inspector_Tracks.PNG) |
| **02. Surgical Editing & Millisecond Cutting**<br>*Grand Moniteur de Montage & Découpe au Millième* | ![Editing & Cutting](screenshots/Capture_02_Editing_Cutting.PNG) |
| **03. Split into Parts & Express Reassembly**<br>*Scission en Parties & Réassemblage Express* | ![Split into Parts](screenshots/Capture_03_Split_Into_Parts.PNG) |
| **04a. Format Converter (Instant Copy Mode)**<br>*Convertisseur de Format (Mode Copie Instantané)* | ![Format Converter Copy](screenshots/Capture_04a_Format_Converter.PNG) |
| **04b. Format Converter (Re-encoding, Scale & FPS)**<br>*Convertisseur de Format (Réencodage, Résolution & FPS)* | ![Format Converter Reencode](screenshots/Capture_04b_Format_Converter.PNG) |
| **05. Surgical Frame, Audio & Video Extraction**<br>*Extraction Chirurgicale Images, Audio & Vidéo* | ![Extraction](screenshots/Capture_05_Extract.PNG) |
| **06. Interactive Visual Cropping & Auto-Crop**<br>*Recadrage Visuel Interactif & Détection Bandes Noires* | ![Visual Cropping](screenshots/Capture_06_Crop.PNG) |
| **07. Watermark, Transparent PNG Logo & Blur**<br>*Filigrane, Logo PNG Transparent & Censure* | ![Watermark & Overlay](screenshots/Capture_07_Watermark.PNG) |
| **08. Multi-Page Contact Sheet Generator**<br>*Générateur de Planches Contact Multi-Pages* | ![Contact Sheet](screenshots/Capture_08_Contact_Sheet.PNG) |
| **09a. Toolbox — Stream Integrity Scanner**<br>*Boîte à Outils — Vérificateur d'Intégrité de Flux* | ![Toolbox Integrity](screenshots/Capture_09a_Advanced_Toolbox.PNG) |
| **09b. Toolbox — Test Sample Generator**<br>*Boîte à Outils — Générateur d'Échantillon Test* | ![Toolbox Sample](screenshots/Capture_09b_Advanced_Toolbox.PNG) |
| **09c. Toolbox — HDR ➔ SDR (BT.709) Tonemapping**<br>*Boîte à Outils — Conversion HDR ➔ SDR (BT.709)* | ![Toolbox HDR to SDR](screenshots/Capture_09c_Advanced_Toolbox.PNG) |
| **09d. Toolbox — 2-Pass Video Stabilization**<br>*Boîte à Outils — Stabilisation Vidéo Double Passe* | ![Toolbox Stabilization](screenshots/Capture_09d_Advanced_Toolbox.PNG) |
| **09e. Toolbox — Spectral FFT Audio & Video Denoising**<br>*Boîte à Outils — Débruitage Spectral FFT Audio & Vidéo* | ![Toolbox Denoising](screenshots/Capture_09e_Advanced_Toolbox.PNG) |
| **09f. Toolbox — Smart 5.1 ➔ 2.0 Stereo Downmix**<br>*Boîte à Outils — Downmix Intelligent 5.1 ➔ Stéréo 2.0* | ![Toolbox Downmix](screenshots/Capture_09f_Advanced_Toolbox.PNG) |
| **09g. Toolbox — Speed, Slow-Mo & Target Duration**<br>*Boîte à Outils — Vitesse, Slow-Mo & Durée Cible* | ![Toolbox Speed](screenshots/Capture_09g_Advanced_Toolbox.PNG) |
| **09h. Toolbox — Audio Volume & EBU R128 Loudnorm**<br>*Boîte à Outils — Volume Audio & Normalisation EBU R128* | ![Toolbox Volume](screenshots/Capture_09h_Advanced_Toolbox.PNG) |
| **09i. Toolbox — Animated HD GIF & WebP Creator**<br>*Boîte à Outils — Créateur de GIF & WebP Animé HD* | ![Toolbox Animated GIF WebP](screenshots/Capture_09i_Advanced_Toolbox.PNG) |
| **09j. Toolbox — Geometric Rotation & Mirror Flip**<br>*Boîte à Outils — Rotation Géométrique & Effet Miroir* | ![Toolbox Rotate Flip](screenshots/Capture_09j_Advanced_Toolbox.PNG) |
| **09k. Toolbox — External Subtitles (`.srt` / `.ass`)**<br>*Boîte à Outils — Sous-titres Externes (`.srt` / `.ass`)* | ![Toolbox Subtitles](screenshots/Capture_09k_Advanced_Toolbox.PNG) |
| **10. Global Batch Processing Queue**<br>*File d'Attente Globale de Traitement par Lot* | ![Batch Queue](screenshots/Capture_10_Queue.PNG) |
| **20. Studio Video & Audio Transitions (`v1.2.0`)**<br>*Transitions Studio Vidéo & Audio (`xfade` / `acrossfade`)* | ![Studio Transitions](screenshots/Capture_20_Transition.PNG) |
| **21. Chapters & OBS Tutorial Studio (`v1.2.0`)**<br>*Studio Bandeaux de Chapitres & Tutoriel OBS (+ Copyright & MP4/MKV Chapters)* | ![Chapters & Tutorial Studio](screenshots/Capture_21_Chapter.PNG) |
| **22. Single-Zone Speed Ramping Monitor (`v1.2.0`)**<br>*Vitesse Localisée `[IN ➜ OUT]` avec Moniteur Interactif* | ![Single-Zone Speed Ramping](screenshots/Capture_22_Part_For_Speed.PNG) |
| **23. Multi-Zone Speed Ramping in 1 Pass (`v1.2.0`)**<br>*Speed Ramping Multi-Zones Indépendantes en 1 Passe* | ![Multi-Zone Speed Ramping](screenshots/Capture_23_Multi_Part_For_Speed.PNG) |
| **30. Precision Extraction Monitor (`v1.3.0`)**<br>*Moniteur d'Extraction Chirurgical (`Extraction Images & Son`)* | ![Precision Extraction Monitor](screenshots/Capture_30_Extraction_Image_Avec_Lecteur.PNG) |
| **31. Rotation & Mirror Live Preview Monitor (`v1.3.0`)**<br>*Moniteur d'Aperçu Rotation & Miroir en Direct* | ![Rotation and Mirror Live Preview](screenshots/Capture_31_Rotate_Flip_Avec_Lecteur.PNG) |
| **32. Test Sample Generator Monitor (`v1.3.0`)**<br>*Moniteur du Générateur d'Échantillon Test (Sample)* | ![Test Sample Monitor](screenshots/Capture_32_Test_Sample_Avec_Lecteur.PNG) |
| **33a. Resizable Video Player — Compact (`v1.3.0`)**<br>*Lecteur Vidéo Redimensionnable — Taille Standard* | ![Resizable Player Compact](screenshots/Capture_33_Redimension_Lecteur_1.PNG) |
| **33b. Resizable Video Player — Expanded (`v1.3.0`)**<br>*Lecteur Vidéo Redimensionnable — Taille Agrandie (Proportions Préservées)* | ![Resizable Player Expanded](screenshots/Capture_33_Redimension_Lecteur_2.PNG) |
| **34. Export Destination Selector (`v1.3.0`)**<br>*Sélecteur de Destination des Exports (`PADA_FFmpeg_Output` / `output/` / Personnalisé)* | ![Export Destination Selector](screenshots/Capture_34_Destination.PNG) |

