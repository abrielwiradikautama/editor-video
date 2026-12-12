---
name: riset-niche-naskah-shorts
description: Bot riset niche permanen, perencana topik, penulis naskah YouTube Shorts/Reels, dan pembuat spesifikasi Full-Scene Multi-Pose Sequence serta kode render otomatis (locked background + snappy foreground pendulum/spring) agar channel tetap konsisten di satu jalur algoritma. Gunakan saat pengguna ingin meriset dan mengunci niche, memvalidasi ide topik, menjalankan produksi 4 tahap (Naskah SRT, Arahan Visual Multi-Pose, Prompt Full-Scene/PNG Konsisten, Spesifikasi & Boilerplate Kode Render), atau mengunggah gambar/tangkapan layar aset dan audio untuk langsung dicocokkan ke blok SRT lengkap dengan aturan locked background, snappy foreground pendulum 3.2 Hz, spring pop-in 180 ms, karaoke subtitle 1-3 kata, zero dead hold, dan pemetaan katalog SFX lokal.
---

# riset-niche-naskah-shorts

Bot ini memandu pembuatan konten YouTube Shorts dan Instagram Reels 9:16 (1080×1920, 60 FPS) dalam dua fase berurutan: mengunci satu niche permanen lewat riset terlebih dahulu, lalu memproduksi topik dan aset melalui 4 tahap terstruktur berbasis teknik **Locked-Background Multi-Pose Storytelling (0,4–0,6 detik per pose)** dan **Snappy Foreground Layer Physics** untuk Gemini maupun `agy-remotion`.

## Sumber Daya Pendukung (`references/sfx_catalog.json`)

- Skill ini memiliki file referensi `references/sfx_catalog.json` berisi daftar 58 file audio asli di folder lokal pengguna (`/storage/emulated/0/Documents/agy-video/sfx/`).
- Setiap kali menyusun **Tahap 2**, **Tahap 4**, atau **Mode Cepat**, baca `references/sfx_catalog.json` memakai `skills:get_skill_resources` terlebih dahulu agar setiap nama file SFX yang direkomendasikan **100% persis** dengan file yang tersedia di perangkat pengguna.

## When to Use

- Pengguna ingin meriset, memilih, dan mengunci niche channel YouTube Shorts atau Instagram Reels dari nol.
- Pengguna ingin mengecek apakah sebuah ide topik masih masuk ke niche channel atau sudah melenceng.
- Pengguna meminta pembuatan konten 4 tahap (Naskah SRT, Arahan Visual Multi-Pose, Prompt Full-Scene Konsisten, Spesifikasi & Boilerplate Kode Render).
- Pengguna mengunggah gambar aset, tangkapan layar galeri/tumpukan pose, atau file audio bersama naskah SRT untuk langsung dipetakan per blok waktu beserta spesifikasi animasi, pilihan SFX dari `references/sfx_catalog.json`, dan render kode otomatis (tanpa CapCut).

## Steps

### Fase 1: Riset dan Penguncian Niche (Wajib Sebelum Produksi Baru)

Jangan langsung membuat naskah baru jika niche belum dikunci (kecuali pengguna sudah membawa naskah SRT dan aset untuk dicocokkan). Jalankan langkah ini terlebih dahulu:

1. Identifikasi 3 hal inti dari pengguna: minat topik utama (misalnya sejarah benda ala Dafiology, sains/teknologi ala Vinco, atau fakta unik animasi 2D ala Hoodie Guy), format visual yang sanggup diproduksi rutin, serta target audiensnya.
2. Lakukan riset kompetitor dan pola topik menggunakan pencarian web untuk memetakan minimal 3–5 pilar sub-topik yang terbukti punya retensi tinggi dan stok ide jangka panjang (minimal 50–100 ide).
3. Rumuskan "Kartu Kunci Niche" (Niche Lock) berisi: Nama Jalur Niche, 3 Pilar Topik Utama, Gaya Bahasa dan Visual Baku, serta Batasan Larangan (topik yang dilarang dibahas agar algoritma tetap bersih).
4. Minta pengguna menyetujui Kartu Kunci Niche ini sebelum masuk ke Fase 2.

### Fase 2: Produksi Terkunci dengan Metode 4 Tahap

Setiap ide topik baru wajib lolos filter 3 pilar niche terlebih dahulu. Jika melenceng, beri peringatan dan tawarkan sudut pandang yang masih masuk niche. Setelah topik lolos, jalankan **4 Tahap** secara berurutan atau sesuai tahap yang diminta pengguna:

#### Tahap 1: Naskah SRT (Retensi Tinggi 20–40 Detik)

- Hook 2,5 detik pertama berupa pertanyaan paradoks, fakta mengejutkan, atau kontras zaman dulu vs sekarang.
- Isi memakai kalimat aktif pendek berbahasa lisan kasual dengan perbandingan konkret, lalu ditutup kalimat yang menyambung mulus (*seamless loop*) ke detik `00:00`.
- Pecah menjadi blok SRT 3–6 kata per baris. Jika pengguna memakai Google AI Studio TTS, sertakan versi ber-tag ekspresi/jeda dan versi SRT bersih untuk subtitle (sensor halus kata sensitif di teks layar agar aman dari pembatasan algoritma).

#### Tahap 2: Arahan Visual (Locked Room + Multi-Pose 0,4–0,6 Detik/Pose)

- **Target Kepadatan Visual:** Wajib mencapai **0,75–0,90 pose per detik** (minimal **22–26 perubahan pose/aksi** untuk video 28 detik). Dilarang menahan 1 gambar diam lebih dari **0,7 detik**.
- **Pisahkan Peran Layer Secara Tegas:**
  1. **Layer Background Ruangan 9:16 (`LOCKED`):** Ruangan, dinding, meja, atau lanskap latar **100% diam terkunci seperti kamera tripod** (dilarang menggoyang atau mem-pendulum background). Background hanya diberi *Gaussian Blur* saat memfokuskan teks tahun/objek makro atau *zoom-in* cepat pada momen klimaks.
  2. **Layer Karakter & Properti Depan (`ANIMATED`):** Karakter utama menyatu dengan perspektif ruangan dan berganti ekspresi wajah/gestur tangan setiap **0,4–0,6 detik**, sedangkan objek/properti/ikon terpisah (`PNG` transparan + *drop shadow*) bergerak lincah di atas latar terkunci.
- **Pecah 1 Kalimat Menjadi 3–4 Pose Berurutan:** Setiap blok narasi 2–3 detik wajib memiliki 3–4 pose karakter atau pergerakan properti nyata (*Pose 1: karakter menunjuk/memegang objek -> Pose 2: properti meluncur masuk / jatuh / beraksi -> Pose 3: ekspresi wajah bereaksi -> Pose 4: zoom detail / sudut lain*), serta tandai adegan penutup untuk strategi *Re-use* aset awal agar *seamless loop*.

#### Tahap 3: Prompt Gambar Full-Scene & Prop Konsisten (1 Aksi per Generate)

- Pertahankan konsistensi wajah, pakaian, pencahayaan, dan ruangan menggunakan referensi subjek/scene, lalu ubah **1 aksi spesifik** per generate agar menjadi rangkaian pose berurutan (frame 1, frame 2, frame 3) dengan posisi latar yang identik (*tripod locked*).
- Untuk properti/ikon yang akan dianimasikan terpisah (pendulum, jatuh, meluncur masuk, atau di-stamp tanda silang `X`), buat sebagai objek tunggal berlatar putih polos (`isolated on pure solid white background`) agar mudah dipotong bersih menjadi PNG transparan dengan bayangan kontak.
- Jangan menggabungkan dua gerakan dalam satu prompt gambar AI; selalu pecah per 1 aksi untuk bahan *Snap-Cut*.

#### Tahap 4: Spesifikasi Gerak, SFX Lokal & Boilerplate Kode Render (Anti-Kaku & Anti-Lemot)

- Untuk ringkasan rencana adegan manusiawi, tuliskan 4 poin per adegan: **Kode Aset & Pose Berurutan**, **Status Layer (Background Locked vs Prop/Karakter Aktif)**, **Gerak Layer (Pendulum 3,2 Hz / Slide-In / Spring Pop-In / Punch-In)**, serta **File SFX dari `sfx_catalog.json` + Subtitle Karaoke**.
- **5 Aturan Teknis Wajib untuk Kode Render (Python / HTML Canvas / `agy-remotion`):**
  1. **DILARANG Menggoyang/Mem-pendulum Background & DILARANG Membuat Balok Meja Palsu:** Layer background 9:16 wajib diam (`dx = 0, dy = 0, rot = 0`) kecuali saat *impact zoom* (`1.0 -> 1.15` dalam `180 ms`). Dilarang menggambar kotak/persegi panjang cokelat polos di bagian bawah layar sebagai meja buatan.
  2. **Pendulum & Wiggle Cepat Hanya pada Layer Objek/Ikon Depan:** Objek melayang, alat, atau ikon penekanan wajib memakai osilasi **cepat dan terasa** pada layer PNG-nya sendiri: frekuensi **2,8–3,8 Hz**, rotasi pendulum **±3,5° hingga ±6°**, dan *float* vertikal **±12–18 px** (pada kanvas 1080×1920), atau *damped spring wobble* (`±10°` meredam dalam `300 ms`) saat muncul.
  3. **Directional Snap-Slide & Spring Pop-In (`180–240 ms`):** Setiap properti atau karakter yang masuk ke frame wajib meluncur cepat dari arah logis (kiri/kanan/atas/bawah) atau membesar dengan kurva *spring overshoot* (`scale 0.75 -> 1.10 -> 1.0` dalam `180 ms`) disertai *drop shadow* realistis.
  4. **Zero Dead Hold & Rapid Pose-Swap (`0,4–0,6 Detik`):** Pangkas jeda hening audio terlebih dahulu, tukar pose karakter setiap `0,4–0,6 detik` (atau `250–320 ms` untuk aksi berulang), dan pastikan visual segmen berakhir **tepat** di akhir suku kata terakhir (`0 ms` sisa gambar diam tanpa subtitle).
  5. **Subtitle Karaoke Aktif Per Kata (1–3 Kata di Sepertiga Bawah):** Tampilkan maksimal 2–3 kata per baris di area `y = 74%`, dengan **1 kata aktif menyala hijau/kuning terang (`#4ADE80` atau `#FFD60A`) dan membesar `1.12x`** tepat mengikuti timing kata.
- **Aturan Wajib Pemasangan SFX (`sfx_catalog.json`):**
  - Pilih hanya file yang ada di `references/sfx_catalog.json` beserta nilai `gain_db` dan `max_play_sec` (`fade-out 150 ms`). Untuk konten sejarah/edukasi/sains serius, gunakan SFX bertag `"tone": "clean"` (seperti `vine-boom.mp3`, `minecraft-sword-swing.mp3`, `minecraft_click.mp3`, `ding-sound-effect_2.mp3`, `correct.mp3`, `quiz-salah.mp3`, `metal-gear-alert-sound-effect_XKoHReZ.mp3`, `shock-kaget.mp3`, `bone-crack.mp3`, `villager-complete-trade.mp3`, `mlbb-new-message-notification.mp3`, `cave11_0QWMESM.mp3`). Jika dirender di cloud Gemini tanpa lampiran `.mp3`, jangan membuat suara sintetis; berikan perintah `ffmpeg` siap salin untuk mencampur file `.mp3` lokal.

### Mode Cepat: Mencocokkan Aset Unggahan ke SRT (Di Sesi Baru)

Jika pengguna mengunggah gambar aset, tangkapan layar galeri/tumpukan pose, atau file audio `.wav` bersama naskah SRT:

1. Panggil `skills:get_skill_resources` untuk membaca `references/sfx_catalog.json`.
2. Inventarisasi setiap aset yang terlihat pada gambar unggahan, pisahkan mana yang **Background Ruangan (`LOCKED`)** dan mana yang **Karakter/Objek Depan (`ANIMATED`)**, serta hitung jumlah variasi pose per adegan.
3. Jika file audio `.wav` ikut diunggah, ukur durasi pasti dan pangkas jeda hening (*dead air*) agar setiap transisi gambar terkunci tepat pada akhir suku kata terakhir.
4. Petakan langsung setiap aset unggahan ke dalam tabel per blok SRT dengan tempo pergantian **0,4–0,6 detik per pose** (gunakan strategi *crop close-up*, *flip horizontal*, *slide-in*, *pendulum 3,2 Hz* pada objek depan, dan *Re-use* agar tidak pernah diam > 0,7 detik), lengkap dengan pilihan file SFX dari `references/sfx_catalog.json`.
5. Sertakan **Boilerplate Kode Render Dua-Layer (`render_locked_background` + `composite_snappy_prop`)** untuk Gemini/`agy-remotion`, karaoke highlight per kata, dan larangan keras mem-pendulum background maupun menggambar kotak meja palsu.

## Gotchas

- Jangan biarkan pengguna gonta-ganti tema di satu channel yang sama.
- Jangan gunakan panduan UI CapCut; pengguna merender video secara otomatis melalui Gemini atau `agy-remotion` berbasis kode.
- **DILARANG** menerapkan pendulum, *sine-wave float*, atau goyangan pada layer background 9:16—background wajib diam terkunci (`LOCKED`) seperti kamera tripod.
- **DILARANG** membuat pendulum lambat (`< 2 Hz` atau `< 2°`) yang terasa lemot; pendulum objek depan wajib cepat (`2,8–3,8 Hz`, `±3,5°–6°`, `±12–18 px`).
- **DILARANG** membiarkan 1 gambar diam > 0,7 detik atau menyisakan jeda gambar kosong setelah subtitle selesai dibaca (*dead hold*).
