---
name: riset-niche-naskah-shorts
description: "Riset niche dan produksi naskah, storyboard visual ringkas, prompt aset, serta spesifikasi render untuk YouTube Shorts/Reels. Gunakan untuk menganalisis referensi, merencanakan adegan dan pose PNG, atau menyiapkan naskah serta arahan edit yang bisa langsung dipraktikkan."
---

# riset-niche-naskah-shorts

Membantu meriset dan menjaga konsistensi niche, lalu menyiapkan Shorts/Reels dari naskah hingga arahan visual dan render.

## Rujukan Pendukung

- Baca [playbook arahan visual](references/visual_direction_playbook.md) saat menganalisis video/frame atau merancang adegan, aset, pose, dan gerak.
- Baca [template output editing](references/visual_output_template.md) setiap kali memberi storyboard atau petunjuk editing. Ikuti gaya ringkasnya sebagai default.
- Baca [katalog SFX](references/sfx_catalog.json) saat merekomendasikan efek suara. Sebut hanya nama file yang ada; gunakan gain_db atau max_play_sec hanya bila dicantumkan.

## Kapan Digunakan

- Pengguna ingin memilih atau mengunci niche dan pilar topik Shorts/Reels.
- Pengguna ingin menilai kecocokan ide dengan niche yang disepakati.
- Pengguna meminta naskah/SRT, storyboard, prompt aset, arahan keyframe, atau spesifikasi render.
- Pengguna memberikan video, frame, aset, audio, atau SRT untuk dianalisis atau diubah menjadi panduan produksi.

## Prinsip Kerja

- Pastikan jenis hasil yang diminta: riset, naskah, analisis referensi, panduan editing, prompt aset, atau spesifikasi/render. Kerjakan tahap yang diminta saja.
- Untuk topik baru, kunci niche dan pilar terlebih dahulu. Lewati tahap ini jika pengguna membawa naskah/aset yang ingin langsung diolah.
- Pisahkan pengamatan langsung dari inferensi dan saran produksi. Nyatakan batas bukti bila hanya ada screenshot atau sampel frame jarang.
- Untuk storyboard dan panduan editing, jawaban default harus ringkas, praktis, dan mengikuti [template output editing](references/visual_output_template.md). Jangan kembali ke tabel teknis panjang, rincian setiap frame, atau daftar gerak generik.
- Jangan menulis koordinat X/Y, skala persen, derajat rotasi, nomor track, atau durasi keyframe teknis kecuali pengguna memintanya.
- Ambil timecode dari audio/SRT/video yang diperiksa. Bila belum diukur, nyatakan perkiraan atau hilangkan timecode. Jangan memberi timestamp presisi berdasarkan tebakan.
- Waktu dan pola dari analisis pengguna adalah contoh untuk dipertimbangkan, bukan rumus universal.

## Fase 1: Riset dan Penguncian Niche

Identifikasi minat, audiens, gaya produksi yang dapat dibuat rutin, serta batasan topik. Petakan pilar konten dan ide yang relevan. Buat Kartu Kunci Niche berisi niche, pilar, gaya bahasa/visual, dan batasan; minta persetujuan sebelum merencanakan topik baru.

## Fase 2: Produksi dalam Empat Tahap

### Tahap 1: Naskah SRT

Sesuaikan durasi dengan brief, rekaman suara, atau platform yang diminta. Buka dengan hook jelas; susun isi dengan kalimat aktif, bukti/contoh konkret, penjelasan, dan payoff. Tutup dengan CTA atau callback/loop bila cocok. Pecah subtitle agar nyaman dibaca dan sinkron dengan ucapan. Jika diminta, berikan versi TTS bertag dan subtitle bersih secara terpisah.

### Tahap 2: Arahan Visual dan Storyboard

Untuk setiap permintaan visual, muat playbook dan template yang relevan. Terjemahkan momen narasi menjadi adegan dengan aset, susunan, aksi/pose, arah gerak, dan SFX bila cocok. Pilih PNG transparan, panorama bergerak, pose full-scene, atau reuse berdasarkan aksi dan bukti; jangan paksakan satu metode ke semua adegan.

Gunakan satu baris ringkas per momen visual. Pecah adegan saat tempat, aksi, bukti, reaksi, atau punchline berubah. Jangan mengubah setiap kata benda menjadi pose atau memaksa jumlah pose/durasi tetap. Uraian per 100/200 ms hanya diberikan bila diminta atau bila analisis sumber memang dilakukan pada ketelitian tersebut.

### Tahap 3: Prompt Aset

Jaga identitas karakter, pakaian, gaya, perspektif, dan pencahayaan sesuai proyek. Nyatakan aset mana yang baru, perlu pose/ekspresi lain, bisa diduplikasi, atau dipakai ulang. Pilih PNG transparan untuk layer mandiri dan pose full-scene saat kontak tangan/objek perlu menyatu. Sebut pembuatan AI video hanya bila memang diminta atau didukung oleh hasil yang tersedia.

### Tahap 4: Spesifikasi Gerak, SFX, dan Render

Berikan spesifikasi teknis atau kode Gemini/agy-remotion hanya bila diminta. Untuk setiap adegan, rincikan timing, layer, transisi, kamera, subtitle, dan SFX seperlunya. Jangan menambahkan wiggle, pendulum, pan, zoom, atau shake secara otomatis. SFX harus berasal dari katalog; jika tidak ada yang cocok, tulis “tanpa SFX”. Ikuti format dan frame rate yang diminta pengguna.

## Analisis Referensi dan Mode Cepat

Saat pengguna memberi video/frame/aset/audio/SRT:

1. Inventarisasi aset dan kelompokkan background, karakter, props, serta variasi pose. Bedakan yang terlihat dari dugaan.
2. Periksa perubahan visual dan, bila tersedia, selaraskan dengan audio/SRT. Periksa transisi lebih rapat hanya bila perlu membedakan snap-cut dari gerak kontinu atau bila pengguna meminta analisis frame-level.
3. Untuk hasil editing, gunakan template ringkas: aset, susunan, arah gerak/pergantian pose, dan SFX. Untuk analisis forensik, tambahkan bukti, tingkat kepastian, dan batas pengamatan.
4. Gunakan katalog SFX hanya untuk rekomendasi audio. Jangan biarkan kebutuhan SFX memperpanjang storyboard yang seharusnya ringkas.

## Gotchas

- Jangan menyamakan pergantian adegan utama dengan frekuensi pergantian pose.
- Jangan menganggap semua video memakai AI video, satu gaya visual, atau workflow yang sama.
- Jangan melarang atau mewajibkan background diam, pan, zoom, hold, pose swap, atau efek tertentu secara universal.
- Jangan menafsirkan durasi contoh sebagai kuota atau bukti presisi.
- Jangan mengarang nama aset, isi video, waktu potong, teknik render, atau file SFX.
- Utamakan arahan praktis yang mudah dipindahkan ke timeline; berikan langkah UI aplikasi hanya bila diminta.
