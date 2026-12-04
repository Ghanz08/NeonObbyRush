# Neon Obby Rush

Game platformer obby 3D bertema cyber synthwave neon. Pemain mengendalikan **Rush**, karakter kecil yang harus melewati 5 stage penuh rintangan di Neon Realm hingga mencapai Portal Finish di puncak Glitch Tower.

- **Engine:** Unreal Engine 5.8, **Blueprint saja** (tanpa C++)
- **Platform:** PC Windows, single player
- **Mata kuliah:** UTS Praktikum Pengembangan Game, D-IV TRPL, Sekolah Vokasi UGM
- **Tim (Kelompok 5, PL5B1):** Azril Fahmiardi, Ghani Zulhusni Bahri, Alvista Maula Zahra

![Menu utama](Screenshots/menu.png)

**Isi:** [Fitur](#fitur) · [Kontrol](#kontrol) · [Stage](#stage) · [Cara menjalankan](#cara-menjalankan) · [Struktur proyek](#struktur-proyek) · [Aset dan kredit](#aset-dan-kredit) · [Penggunaan AI](#penggunaan-ai) · [Status dan batasan](#status-dan-batasan)

## Fitur

- **Gerakan responsif ala obby:** jalan, sprint, lompat, lompat ganda, coyote time, jump buffer, kontrol udara penuh, gravitasi jatuh lebih berat agar lompatan tidak terasa melayang.
- **5 stage bertema** dengan pencahayaan dan suasana berbeda, masing-masing berisi 10 koin, 2 checkpoint, dan 1 heart.
- **Rintangan:** platform bergerak, spinner, platform memudar, palu ayun, kill brick, jump pad, conveyor, platform runtuh, platform berputar, dan platform mengorbit.
- **Nyawa 3 heart:** jatuh atau terkena hazard mengurangi 1 heart dan respawn di checkpoint terakhir. Jatuh terlalu jauh di bawah checkpoint juga dihitung sebagai jatuh. Heart habis berarti Game Over dengan animasi ragdoll.
- **Bintang 1–3** per stage berdasarkan penyelesaian, jumlah koin, dan waktu target. Progres (stage terbuka, bintang, waktu terbaik, total koin) tersimpan.
- **Animasi karakter** yang di-blend halus (idle, jalan, lari, lompat, jatuh, mendarat, terkena hit, mati) plus squash and stretch saat lompat dan mendarat.
- **UI bergaya neon:** menu utama, pilih stage, HUD, pause, hasil stage, Game Over, dan layar kemenangan.
- **Audio dan efek:** efek suara, jingle, musik latar loop, dan efek partikel berbasis Blueprint untuk koin, heart, checkpoint, respawn, dan finish.

## Kontrol

| Aksi | Tombol |
|---|---|
| Bergerak | W A S D |
| Kamera | Mouse |
| Lompat / lompat ganda | Space (tekan dua kali) |
| Sprint | Shift (tahan) |
| Respawn dari checkpoint | R |
| Pause | P atau Esc |

## Stage

| # | Nama | Suasana |
|---|---|---|
| 1 | Neon Garden | Pengenalan: lompat dasar, platform bergerak, spinner |
| 2 | Crystal Bridge | Jembatan kristal, platform memudar dan jump pad |
| 3 | Gear Factory | Conveyor, palu, dan platform berputar |
| 4 | Storm Sky | Platform runtuh dan mengorbit di langit badai |
| 5 | Glitch Tower | Gabungan semua rintangan, naik hingga Portal Finish |

| Stage 1: Neon Garden | Stage 2: Crystal Bridge |
|---|---|
| ![Stage 1](Screenshots/stage1.png) | ![Stage 2](Screenshots/stage2.png) |

| Stage 3: Gear Factory | Stage 4: Storm Sky |
|---|---|
| ![Stage 3](Screenshots/stage3.png) | ![Stage 4](Screenshots/stage4.png) |

| Stage 5: Glitch Tower | Game Over |
|---|---|
| ![Stage 5](Screenshots/stage5.png) | ![Game Over](Screenshots/gameover.png) |

Screenshot diambil dari Play-In-Editor di titik awal tiap stage.

## Cara menjalankan

1. Pasang **Unreal Engine 5.8** dan **Git LFS** (`git lfs install`).
2. Clone repo ini, lalu pastikan file LFS ikut terunduh (`git lfs pull`).
3. Buka `NeonObbyRush.uproject`. Level pertama adalah `L_MainMenu`; tekan **Play** untuk mulai dari menu utama.

### Membuat build Windows

```
RunUAT.bat BuildCookRun -project="<path>\NeonObbyRush.uproject" -noP4 -platform=Win64 -clientconfig=Development -cook -stage -pak -iostore -archive -archivedirectory=<folder keluaran>
```

Tutup editor sebelum build. Plugin MCP editor memakai port 8000, dan bila editor masih terbuka proses cook melaporkan error dan gagal.

## Struktur proyek

```
Content/
  NeonObby/
    Anim/          AnimBP karakter (ABP_RushAnim)
    Audio/         SFX, jingle, musik
    Blueprints/
      Core/        GameMode, PlayerController, GameInstance, SaveGame, Health, Checkpoint, KillZone
      FX/          Efek partikel Blueprint
      Obstacles/   Semua rintangan (turunan BP_ObstacleBase)
      Pickups/     Koin, heart, portal finish
      Player/      BP_Rush
    Input/         Enhanced Input (IA_*, IMC_Default)
    Maps/          L_MainMenu, L_Stage1 .. L_Stage5, L_Gym (uji coba)
    Materials/     Material neon (instance berwarna)
    UI/            Widget UMG dan font
  ThirdParty/      Aset pihak ketiga (lihat bagian Aset)
```

## Parameter gerakan

| Parameter | Nilai |
|---|---|
| Kecepatan jalan / sprint | 600 / 900 cm/s |
| Tinggi lompat tunggal / ganda | 166,7 cm / 289 cm |
| Gravitasi naik / turun | 1,5x / 2,6x |
| Akselerasi dan pengereman tanah | 4096 |
| Kontrol udara | 1,0 |

## Aset dan kredit

Semua model, animasi, suara, dan musik berasal dari paket **CC0 (Public Domain)**. Font berlisensi SIL Open Font License 1.1. Tidak ada aset yang dibuat dengan AI generatif. File sumber (FBX, WAV) tidak ikut di repo, hanya hasil impor `.uasset`. Rincian lengkap dan tanggal unduh ada di [`Content/ThirdParty/CREDITS.md`](Content/ThirdParty/CREDITS.md).

| Jenis | Aset | Pembuat | Sumber | Lisensi |
|---|---|---|---|---|
| Karakter Rush, 18 animasi, koin, heart, bendera, menara latar | Ultimate Platformer Pack | Quaternius | https://quaternius.itch.io/ultimate-platformer-pack | CC0 1.0 |
| Spike block, spring, conveyor, platform, pohon, batu | Platformer Kit 4.1 | Kenney | https://kenney.nl/assets/platformer-kit | CC0 1.0 |
| Efek suara UI | Interface Sounds | Kenney | https://kenney.nl/assets/interface-sounds | CC0 1.0 |
| Efek suara sci-fi | Sci-Fi Sounds | Kenney | https://kenney.nl/assets/sci-fi-sounds | CC0 1.0 |
| Efek suara benturan | Impact Sounds | Kenney | https://kenney.nl/assets/impact-sounds | CC0 1.0 |
| Jingle Stage Complete, Game Over, Victory | Music Jingles | Kenney | https://kenney.nl/assets/music-jingles | CC0 1.0 |
| Musik latar menu dan stage | "Space City" | MintoDog | https://opengameart.org/node/169155 | CC0 1.0 |
| Font judul dan angka UI | Audiowide | Brian J. Bonislawsky (Astigmatic) | https://github.com/google/fonts/tree/main/ofl/audiowide | OFL 1.1 |
| Font teks UI dan HUD | Rajdhani Bold | Indian Type Foundry | https://github.com/google/fonts/tree/main/ofl/rajdhani | OFL 1.1 |
| Font cadangan | Orbitron | The Orbitron Project Authors | https://github.com/google/fonts/tree/main/ofl/orbitron | OFL 1.1 |

Selain aset di atas, yang dibuat khusus untuk proyek ini (bukan aset pihak ketiga): logika Blueprint, layout stage, material neon, UI, animasi blend, efek partikel Blueprint, dan penataan cahaya. Pembagian peran AI untuk bagian-bagian ini dijelaskan di bagian berikutnya.

## Penggunaan AI

Proyek ini dikerjakan dengan bantuan asisten AI untuk sebagian pekerjaan implementasi. Bagian yang dibantu AI dan yang tidak:

| Bagian | Peran AI |
|---|---|
| Konsep, tema, mekanik, GDD, dan keputusan desain | Tidak. Disusun dan diputuskan tim (GDD "Game Design Document B2 KLP5"). |
| Pemilihan dan pengecekan lisensi aset pihak ketiga | Dibantu AI untuk mencari paket CC0 dan membandingkannya. Tim menyetujui setiap unduhan. |
| Implementasi Blueprint (karakter, kesehatan, checkpoint, rintangan, pickup, save, GameInstance) | Dibantu AI melalui Unreal MCP, mengikuti spesifikasi GDD. |
| Layout 5 stage | Dibangkitkan dengan skrip generator yang memvalidasi jarak dan tinggi lompat agar semua platform terjangkau. Rancangan skrip dan tema dibantu AI. |
| Animasi karakter (AnimBP, ragdoll, squash and stretch) | Dibantu AI. Animasi mentah berasal dari paket Quaternius. |
| UI (UMG) dan gaya visualnya | Dibantu AI untuk implementasi dan penataan gaya. |
| Penyetelan fisika dan rasa gerakan | Dibantu AI. Arah dan penilaian akhir "terasa pas atau tidak" dari tim saat mencoba langsung. |
| Efek partikel Blueprint, pencahayaan, dan suasana stage | Dibantu AI. |
| Pengujian | Uji otomatis di PIE (teleport, input simulasi, pembacaan state) dibantu AI. Uji main manual oleh tim. |
| README dan CREDITS | Ditulis dengan bantuan AI. |

Aset visual dan audio **tidak** dibuat oleh AI generatif. Semuanya berasal dari paket CC0 di atas.

## Status dan batasan

- Waktu target bintang (120 / 100 / 100 / 110 / 120 detik) adalah perkiraan dari panjang jalur dan belum divalidasi lewat uji main penuh.
- Stage Select belum menonaktifkan tampilan stage yang masih terkunci secara visual.
- HUD heart masih berupa teks, bukan ikon.
- Efek suara dan musik belum dinilai kualitasnya secara menyeluruh.

## Roadmap (20 Okt – 6 Des 2026)

1. Setup dan movement (jalan, sprint, double jump, coyote time)
2. Sistem nyawa (BPC_Health) dan checkpoint
3. Rintangan modular I (Moving, Spinner, Fading, KillBrick, JumpPad)
4. Rintangan modular II (Conveyor, SwingHammer, Falling) dan stage 1–3
5. Save system, stage 4–5, dan UI
6. Audio, FX, dan polish
7. Testing dan build Windows

## Lisensi

Kode dan Blueprint proyek ini milik tim Kelompok 5 untuk keperluan tugas kuliah. Aset pihak ketiga mengikuti lisensi masing-masing di atas (CC0 1.0 dan OFL 1.1).
