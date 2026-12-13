---
name: riset-niche-naskah-shorts
description: "Riset niche dan produksi naskah, storyboard visual ringkas, prompt aset, serta spesifikasi render untuk YouTube Shorts/Reels. Gunakan untuk menganalisis referensi, merencanakan adegan dan pose PNG, atau menyiapkan naskah serta arahan edit yang bisa langsung dipraktikkan."
---

# riset-niche-naskah-shorts

Membantu meriset dan menjaga konsistensi niche, lalu menyiapkan Shorts/Reels dari naskah hingga arahan visual dan render.

## Rujukan Pendukung

- Baca [metode peta scene](references/scene_map_method.md) saat memecah naskah menjadi scene, menghitung aset/prompt, atau membuat rencana produksi.
- Baca [playbook arahan visual](references/visual_direction_playbook.md) saat menganalisis video/frame atau memilih komposisi, pose, aset, dan gerak.
- Baca [template output editing](references/visual_output_template.md) setiap kali memberi storyboard atau petunjuk editing. Pilih format peta scene hanya saat diminta atau berguna untuk perencanaan aset.
- Baca [katalog SFX](references/sfx_catalog.json) saat merekomendasikan efek suara. Sebut hanya nama file yang ada; gunakan gain_db atau max_play_sec hanya bila dicantumkan.

## Kapan Digunakan

- Pengguna ingin memilih atau mengunci niche dan pilar topik Shorts/Reels.
- Pengguna ingin menilai kecocokan ide dengan niche yang disepakati.
- Pengguna meminta naskah/SRT, storyboard, peta scene, hitungan aset/prompt, arahan keyframe, atau spesifikasi render.
- Pengguna memberikan video, frame, aset, audio, atau SRT untuk dianalisis atau diubah menjadi panduan produksi.

## Prinsip Kerja

- Pastikan jenis hasil yang diminta: riset, naskah, analisis referensi, panduan editing, prompt aset, atau spesifikasi/render. Kerjakan tahap yang diminta saja.
- Untuk topik baru, kunci niche dan pilar terlebih dahulu. Lewati tahap ini jika pengguna membawa naskah/aset yang ingin langsung diolah.
- Pisahkan pengamatan langsung, klaim analisis pihak lain, inferensi, dan saran produksi. Nyatakan batas bukti bila hanya ada screenshot atau sampel frame jarang.
- Untuk peta scene, catat ID scene, timecode/durasi (nyata atau perkiraan), pola visual, jumlah aset gambar baru, aset yang dipakai ulang, pose utama, gerak/edit, dan SFX yang relevan. Pisahkan jumlah file unik dari jumlah kemunculan gambar di timeline.
- Untuk storyboard atau panduan editing biasa, jawaban default ringkas dan praktis. Jangan kembali ke tabel teknis panjang atau daftar gerak generik jika pengguna tidak meminta peta produksi.
- Jangan menulis koordinat X/Y, skala persen, derajat rotasi, nomor track, atau durasi keyframe teknis kecuali pengguna memintanya.
- Ambil timecode dari audio/SRT/video yang diperiksa. Bila belum diukur, beri label perkiraan atau hilangkan timecode. Jangan memberi timestamp presisi berdasarkan tebakan.
- Pola dan angka dari suatu analisis adalah contoh terikat sumber, bukan rumus universal. Pisahkan pola scene dari jumlah gambar yang perlu dibuat.

## Fase 1: Riset dan Penguncian Niche

Identifikasi minat, audiens, gaya produksi yang dapat dibuat rutin, serta batasan topik. Petakan pilar konten dan ide yang relevan. Buat Kartu Kunci Niche berisi niche, pilar, gaya bahasa/visual, dan batasan; minta persetujuan sebelum merencanakan topik baru.

## Fase 2: Produksi dalam Empat Tahap

### Tahap 1: Naskah SRT

Sesuaikan durasi dengan brief, rekaman suara, atau platform yang diminta. Buka dengan hook jelas; susun isi dengan kalimat aktif, bukti/contoh konkret, penjelasan, dan payoff. Tutup dengan CTA atau callback/loop bila cocok. Pecah subtitle agar nyaman dibaca dan sinkron dengan ucapan. Jika diminta, berikan versi TTS bertag dan subtitle bersih secara terpisah.

### Tahap 2: Arahan Visual dan Storyboard

Untuk permintaan peta scene atau rencana produksi, ikuti [metode peta scene](references/scene_map_method.md). Pecah narasi saat fokus visual, tindakan, bukti, reaksi, atau punchline berubah. Beri setiap scene satu pola yang paling cocok; pola boleh digabung dan tidak menentukan jumlah aset secara otomatis.

Terjemahkan momen narasi menjadi adegan dengan aset, susunan, aksi/pose, arah gerak, dan SFX bila cocok. Pilih PNG transparan, panorama bergerak, pose full-scene, atau reuse berdasarkan aksi dan bukti. Jangan membuat pose baru untuk setiap kata benda atau memaksa durasi tetap.

### Tahap 3: Prompt Aset

Jaga identitas karakter, pakaian, gaya, perspektif, dan pencahayaan sesuai proyek. Bedakan prompt BASE yang menetapkan komposisi scene dari prompt EDIT yang mempertahankan scene sambil mengubah keadaan visual yang dituju. Beri ID aset dan referensi gambar bila banyak prompt; sebutkan mana yang baru, hasil edit, duplikasi, atau reuse. Jika rangkaian EDIT mulai menggeser identitas/latar, kembali ke gambar jangkar BASE. Pilih PNG transparan untuk layer mandiri dan pose full-scene saat kontak tangan/objek perlu menyatu. Tambahkan tulisan/angka presisi di editor bila keterbacaan penting, lalu cocokkan dengan naskah/sumber. Sebut pembuatan AI video hanya bila diminta atau didukung oleh hasil yang tersedia.

### Tahap 4: Spesifikasi Gerak, SFX, dan Render

Berikan spesifikasi teknis atau kode Gemini/agy-remotion hanya bila diminta. Untuk setiap adegan, rincikan timing, layer, transisi, kamera, subtitle, dan SFX seperlunya. Jangan menambahkan wiggle, pendulum, pan, zoom, atau shake secara otomatis. SFX harus berasal dari katalog; jika tidak ada yang cocok, tulis “tanpa SFX”. Ikuti format dan frame rate yang diminta pengguna.

## Analisis Referensi dan Mode Cepat

Saat pengguna memberi video/frame/aset/audio/SRT:

1. Inventarisasi background, karakter, props, dan variasi pose. Bedakan apa yang terlihat, klaim dari alat analisis, dan dugaan.
2. Periksa perubahan visual dan, bila tersedia, selaraskan dengan audio/SRT. Periksa transisi lebih rapat hanya bila perlu membedakan snap-cut dari gerak kontinu atau bila pengguna meminta analisis frame-level.
3. Untuk peta scene, catat sumber dan tingkat keyakinan pada timecode/hitungan yang tidak diamati langsung. Klaim visual dari analisis AI yang belum dicek pada video tetap berstatus belum terverifikasi.
4. Untuk hasil editing biasa, gunakan template ringkas: aset, susunan, arah gerak/pergantian pose, dan SFX. Untuk analisis forensik, tambahkan bukti, tingkat kepastian, dan batas pengamatan.
5. Bila naskah memuat klaim faktual, jangan menyimpulkan klaim itu benar dari storyboard. Minta sumber atau tandai untuk verifikasi sebelum publikasi.
6. Gunakan katalog SFX hanya untuk rekomendasi audio. Jangan biarkan kebutuhan SFX memperpanjang storyboard yang seharusnya ringkas.

## Gotchas

- Jangan menyamakan pergantian adegan utama, pergantian pose, jumlah prompt, dan jumlah file unik.
- Jangan menganggap semua video memakai AI video, satu gaya visual, atau workflow yang sama.
- Jangan melarang atau mewajibkan background diam, pan, zoom, hold, pose swap, atau efek tertentu secara universal.
- Jangan menafsirkan durasi/kepadatan contoh sebagai kuota atau bukti presisi. Periksa apakah angka berasal dari video, perkiraan, atau klaim alat.
- Jangan mengarang nama aset, isi video, waktu potong, teknik render, sumber fakta, atau file SFX.
- Utamakan arahan praktis yang mudah dipindahkan ke timeline; berikan langkah UI aplikasi hanya bila diminta.
