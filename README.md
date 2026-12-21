# Z21 Router (ZOZ Router — Android Version)

> **Dibuat & Dikembangkan oleh:** [**Zozi Atul Azimi**](https://github.com/Zozi0999)  
> *AI Multi-Provider Orchestrator, Autonomous Agent, ConPTY Remote Terminal, Offline Vision/Speech Studio, & Document Workstation untuk Android.*

[![Creator](https://img.shields.io/badge/Creator-Zozi%20Atul%20Azimi-00E5FF?style=for-the-badge)](https://github.com/Zozi0999)
[![Platform](https://img.shields.io/badge/Platform-Android%20(API%2029%E2%80%9337)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Stack](https://img.shields.io/badge/Kotlin%20%2B%20Jetpack%20Compose-Material%203-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)

---

## Tentang Pembuat

Aplikasi **Z21 Router (ZOZ Router Android Version)** dirancang, diarsiteki, dan dibangun oleh **Zozi Atul Azimi**.  
Seluruh ekosistem aplikasi ini menggabungkan orkestrasi AI *multi-provider* (Cloud + On-Device Offline), terminal remote PC berbasis ConPTY langsung dari Android, panggilan suara AI *real-time*, *builder* aplikasi web interaktif (*Mode Z21*), studio dokumen DOCX/PDF, hingga asisten overlay sistem Android (*VoiceInteractionService* & *Floating HUD*) dalam satu aplikasi native Android berbasis **Kotlin & Jetpack Compose**.

---

## Unduh Aplikasi (APK Siap Instal)

[![Download APK](https://img.shields.io/badge/Download-app--debug.apk%20(1.63%20GiB)-00C853?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Zozi0999/Z21-router-Zoz-Router-Android-Version/releases/download/v1.1-debug/app-debug.apk)
[![GitHub Release](https://img.shields.io/badge/Release-v1.1--debug-00E5FF?style=for-the-badge&logo=github)](https://github.com/Zozi0999/Z21-router-Zoz-Router-Android-Version/releases/tag/v1.1-debug)
[![Demo Video](https://img.shields.io/badge/Watch-Demo%20Reel%20(31s)-FF2E93?style=for-the-badge&logo=youtube&logoColor=white)](docs/demo/zoz-router-demo.mp4)

- **Berkas**: `app-debug.apk` (`1.664,26 MB` / `1,63 GiB`) — **Debug APK** terbaru
- **Halaman Rilis**: [Releases `v1.1-debug`](https://github.com/Zozi0999/Z21-router-Zoz-Router-Android-Version/releases/tag/v1.1-debug)
- **Tautan Unduh Langsung**: [`app-debug.apk`](https://github.com/Zozi0999/Z21-router-Zoz-Router-Android-Version/releases/download/v1.1-debug/app-debug.apk)
- **Target Perangkat**: Android 10+ (API 29–37), arsitektur `arm64-v8a` — sudah menyertakan seluruh model *on-device* (Whisper STT, NLLB Translate, E5-Small Embeddings, TTS suara lokal, dan library dokumen/audio).

---

## Video Demo Penggunaan (Showcase Reel)

Klik poster di bawah untuk memutar atau mengunduh video demo penggunaan **Z21 Router** (`31,6 detik`, `1080×1920`, H.264/AAC, `2,75 MB`) langsung dari perangkat Android asli:

<p align="center">
  <a href="docs/demo/zoz-router-demo.mp4">
    <img src="docs/demo/demo-poster.png" alt="Putar Video Demo Z21 Router — Created by Zozi Atul Azimi" width="320" />
  </a>
</p>

<p align="center">
  <a href="docs/demo/zoz-router-demo.mp4"><strong>▶ Tonton / Unduh Video Demo (repo)</strong></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/Zozi0999/Z21-router-Zoz-Router-Android-Version/releases/download/v1.1-debug/zoz-router-demo.mp4"><strong>⬇ Unduh Video (GitHub Release)</strong></a>
</p>

**Isi Klip di Dalam Video (`01`–`08`):**
1. **Home & Auto Router** — Antarmuka utama *multi-provider* + dock `ZOZ` / `Z21`
2. **Katalog Model AI** — Pilihan ratusan model dengan **logo asli brand/provider**
3. **Lampiran & Studio AI Tools** — Desain *pink-purple* baru dengan kartu diagonal AI & lampiran heksagonal
4. **Text-to-Audio MP3 Studio** — HUD ungu→cyan, input grid cyan, dan CTA waveform MP3
5. **Gerbang QR & Remote Terminal** — Koneksi aman Cloudflare Tunnel *(URL tunnel disamarkan untuk privasi)*
6. **Live Call AI (Voice-Only)** — Dial holografik cyan 120-tick + orb waveform fokus suara
7. **Karakter Maskot Animasi** — Pilihan avatar maskot mengambang & Floating HUD Toolbar
8. **PowerShell ConPTY Live** — Sesi terminal Windows bersih yang dikendalikan langsung dari Android

---

## Bukti Nyata Fitur (Real Device Screenshots)

Seluruh tangkapan layar di bawah ini diambil langsung dari perangkat Android asli yang menjalankan build terbaru **Z21 Router** (`com.zoz.z21router`).

### 1. Beranda Utama, Auto Router & Dual-Mode Dock (`ZOZ` / `Z21`)
Antarmuka utama dengan **Auto Router** cerdas (menggabungkan *Ollama Cloud*, *OpenRouter*, dan *Offline LLM*), bilah akses cepat di bagian atas (*Model Picker*, *Live Call AI*, *ZOZ Shell*, *QR Remote Terminal*, *Bio-Endocrine Monitor*), serta *dock* bawah dengan tombol switch **ZOZ** ↔ **Z21**.

<p align="center">
  <img src="docs/screenshots/01-home-router.png" alt="Z21 Router Home Screen" width="320" />
  <img src="docs/screenshots/08-z21-app-builder.png" alt="Mode Z21 App Builder" width="320" />
</p>

### 2. Katalog Model AI Multi-Provider (Ollama + OpenRouter + Offline)
Pemilih dan katalog model real-time dengan dukungan ratusan model dari **Ollama Cloud**, **OpenRouter**, serta **Offline Engine** (LiteRT-LM / Gemma) lengkap dengan **logo asli brand/provider**, filter kategori (*Free*, *Reasoning*, *Fast*, *Flagship*), favorit, dan pin model.

<p align="center">
  <img src="docs/screenshots/02-model-catalog.png" alt="Katalog Model AI" width="320" />
</p>

### 3. ZOZ Shell — Terminal ConPTY Multi-Tab & Gerbang QR Cloudflare Tunnel
Kendalikan sesi terminal PowerShell/CMD PC Windows langsung dari Android melalui **ConPTY Live** + **xterm.js**:
- **Multi-Tab Terminal**: Jalankan beberapa sesi PowerShell sekaligus, ganti tema (`Es` / `Api`), toggle **Auto Y** (`⚡ Auto Y`), dan *collapsed paste staging* untuk tempel skrip panjang tanpa lag.
- **Touch Keybar Lengkap**: Tombol cepat `ESC`, `TAB`, `SHIFT`, `CTRL`, `ALT`, panah arah, `^C`, `^L`, `HOME`, `END`, `DEL`, dan `Tempel`.
- **Gerbang QR & Remote Terminal**: Pindai QR Code dari terminal laptop via kamera/galeri (**ML Kit Barcode**), koneksi aman dengan **URL Cloudflare Tunnel + 6-Digit PIN**, tes latensi host real-time, serta *OAuth localhost relay*.

<p align="center">
  <img src="docs/screenshots/04-conpty-terminal.png" alt="ZOZ Shell ConPTY Terminal" width="320" />
  <img src="docs/screenshots/10-qr-remote-gateway.png" alt="Gerbang QR & Remote Terminal" width="320" />
</p>

### 4. Live Call AI & Text-to-Audio MP3 Studio
- **Live Call AI**: Panggilan suara dua arah *real-time* dengan AI (`LiveCallActivity` & `LiveCallService`), pilihan suara TTS lokal/offline (*Tarno*, *Abigail*, *Dea*, *Imut*, *Stanford*, dll.), deteksi bahasa otomatis `Auto (ID/EN)`, *fallback* transkripsi offline **Whisper**, mode *Mute*, serta *Minimize* ke avatar mengambang (*Brain*, *Crowned Bird*, *Unicorn*).
- **Text-to-Audio MP3 Studio**: Ubah teks atau naskah panjang menjadi file audio **MP3** siap putar dan unduh langsung di perangkat menggunakan fonemizer ID/EN dan encoder MP3 native (*jump3r*).

<p align="center">
  <img src="docs/screenshots/07-live-call-ai.png" alt="Live Call AI" width="320" />
  <img src="docs/screenshots/06-text-to-audio-mp3.png" alt="Text-to-Audio MP3 Studio" width="320" />
</p>

### 5. Lampiran & Studio AI (Image, Edit Foto & Musik AI)
Menu terintegrasi untuk lampiran kamera/galeri/dokumen/audio/video serta generator media AI (**Buat Gambar AI** & **Edit Foto AI** dengan *Flux Realism*, serta **Buat Musik AI** dengan *Google Lyria 3 Pro*).

<p align="center">
  <img src="docs/screenshots/05-studio-ai-tools.png" alt="Studio AI Tools" width="320" />
</p>

### 6. ZOZ Document Studio (Editor DOCX / PDF / Web Preview + AI)
Workstation dokumen native (`DocumentViewerActivity`) berbasis **Apache POI** dan **PDFBox Android**:
- Edit dokumen per blok (`Editor Blok`), *Pratinjau Web*, dan **Ekspor PDF**.
- Toolbar format teks lengkap (*Bold*, *Italic*, `A-`, `A+`, `H1`, rata kiri/tengah/kanan, sisip foto), *Undo/Redo*, pencarian kata, serta tombol **Edit dengan AI**.

<p align="center">
  <img src="docs/screenshots/09-document-studio.png" alt="ZOZ Document Studio" width="320" />
</p>

### 7. Bio-Endocrine Telemetry Monitor v2
Sistem pemantauan telemetri internal (`CodeEndocrine` & `ChatEndocrine`) yang menampilkan metrik stabilitas *pipeline* secara *real-time* (`DOP`, `COR`, `END`, `SER`, latensi `LAT`, sinyal `SIG`, error `ERR`) beserta log terfilter (`Semua`, `Code`, `Chat`).

<p align="center">
  <img src="docs/screenshots/03-endocrine-telemetry.png" alt="Bio-Endocrine Telemetry Log" width="320" />
</p>

---

## Fitur Inti Lainnya di Dalam Arsitektur Kode

Selain layar-layar utama di atas, **Z21 Router** karya **Zozi Atul Azimi** juga memiliki subsistem berikut:
- **System Assist & Floating HUD (`ZozVoiceInteractionSession`, `FloatingAssistantService`)**: Akses AI lewat tombol daya/asisten Android, seleksi area atau garis teks di layar (*Circle/Stroke Selection*), dan analisis layar/gambar langsung dengan **LiteRT-LM (Gemma Offline Vision)** maupun AI teks utama.
- **Terjemahan Kamera & Layar Real-Time AR (`CameraX`, `ML Kit Text Recognition`, `NLLB Offline Translator`)**: Deteksi teks kamera yang mengikuti orientasi vertikal/horizontal serta tombol **Freeze & Translate** cepat di atas kolom prompt.
- **Memori Asosiatif & Semantic Tool RAG (`ZozAssociativeMemory`, `ZozOnnxEmbedder`, `ZozSemanticToolRag`)**: Penyimpanan memori jangka panjang dan pencarian semantik menggunakan *E5-Small INT8 ONNX Embeddings*.
- **Keamanan Biometrik (`ZozBiometricKeyGuard`)**: Perlindungan kunci API dan kredensial terenkripsi dengan autentikasi biometrik perangkat.

---

## Tech Stack Utama

- **Bahasa & UI**: Kotlin, Jetpack Compose (Material 3, Edge-to-Edge), Custom Canvas Avatars.
- **On-Device AI & Vision**: Google AI Edge **LiteRT-LM**, **ONNX Runtime**, **Sherpa-ONNX**, **CameraX**, **ML Kit** (Text Recognition, Translation, Language ID, Barcode Scanning).
- **Audio & Dokumen**: **Whisper** ONNX STT, Offline Phonemized TTS, **jump3r** MP3 Encoder, **PDFBox-Android**, **Apache POI** (`poishadow-all`).
- **Remote & Cloud**: **ConPTY** WebSocket/SSE Terminal (`xterm.js`), Cloudflare Tunnel + QR Auth, **Ollama Cloud**, **OpenRouter**, **Firebase Auth** & **Credential Manager**.

---

## Catatan Rilis & Distribusi

- Branch `main` difokuskan pada dokumentasi **README**, video demo (`docs/demo/zoz-router-demo.mp4`), bukti tangkapan layar nyata (`docs/screenshots/`), dan tautan distribusi **debug APK siap instal** di [GitHub Releases (`v1.1-debug`)](https://github.com/Zozi0999/Z21-router-Zoz-Router-Android-Version/releases/tag/v1.1-debug).
- Rilis sebelumnya (`v1.0-debug`) tetap tersedia di halaman Releases.
- Karena ukuran `app-debug.apk` mencapai **1,63 GiB** (berkat integrasi penuh model AI *offline/on-device* di dalam aplikasi) dan melebihi kuota gratis Git LFS (1 GiB), APK didistribusikan melalui **GitHub Releases** yang mendukung berkas hingga **2 GiB** secara gratis.

---

<p align="center">
  <strong>Z21 Router (ZOZ Router — Android Version)</strong><br/>
  Crafted by <strong>Zozi Atul Azimi</strong>
</p>
