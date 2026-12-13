# Workflow Editing Video

Gunakan panduan ini untuk mengubah footage atau project video yang sudah tersedia. Baca hanya bagian yang cocok dengan jenis bahan dan edit yang diminta.

## 1. Kenali sumber dan hasil yang diminta

- Tentukan apakah sumbernya project editor, satu atau beberapa video, audio dengan visual, subtitle, PNG pose, atau video referensi.
- Catat edit yang diminta: trim, susun ulang, pacing, crop/format, subtitle, audio, overlay, transisi, atau ekspor.
- Pertahankan spesifikasi project. Jangan otomatis mengubah video menjadi Shorts 9:16.

## 2. Periksa project dan media

- Project editor: temukan file project/entrypoint, timeline atau komposisi, media yang dipakai, dan folder output. Edit project aslinya bila alatnya tersedia; pertahankan struktur sumber.
- Footage: baca durasi, ukuran frame, rasio, frame rate, stream audio, dan metadata lain yang diperlukan memakai alat yang tersedia seperti `ffprobe`.
- Subtitle/transkrip: gunakan file yang diberikan atau transkripsi yang dapat diperiksa. Tandai bagian ucapan yang tidak pasti dan jangan membuat dialog pengganti.
- PNG pose: periksa urutan, ukuran, rasio, transparansi, dan perubahan pose. Jangan menganggap gambar memiliki layer terpisah.
- Gambar baru untuk video: rencanakan shot dan daftar PNG dahulu, lalu ikuti [pipeline aset PNG 2D](png_asset_creation.md). Latar, tokoh, dan properti tetap berupa gambar; ilusi kedalaman memakai layer/parallax 2D, bukan scene 3D.

## 3. Terapkan edit di tempat yang tepat

- Gunakan integrasi editor yang cocok dengan project. Untuk project HyperFrames, ikuti skill dan konfigurasi HyperFrames yang tersedia di workspace. Untuk project Descript, gunakan integrasi Descript bila tersedia.
- Bila tidak ada project editor dan permintaannya cocok, gunakan alat video yang tersedia atau FFmpeg. Pertahankan sumber dan simpan project/output baru.
- Potong pada jeda atau batas aksi yang masuk akal. Hindari memutus suku kata, gerakan penting, atau kesinambungan visual.
- Susun ulang klip sesuai brief. Jangan mengubah makna ucapan, urutan fakta, atau konteks klip.
- Gunakan cut langsung sebagai dasar. Pakai transisi, zoom, shake, blur, atau gerak kamera hanya untuk tujuan yang terlihat dalam brief atau referensi.
- Gunakan rasio, ukuran, frame rate, codec, dan jalur ekspor dari brief/project. Jika spesifikasi tidak tersedia dan pemilihannya akan mengubah hasil, tanyakan singkat.

## 4. Caption, overlay, dan gaya Shorts

- Sinkronkan caption ke ucapan. Periksa ejaan, durasi baca, kontras, dan posisi terhadap wajah serta elemen UI platform.
- Render teks yang harus presisi sebagai teks editor/HTML/ASS, bukan teks yang digambar ke dalam gambar generatif.
- Jika pengguna memberi referensi gaya Shorts, ambil pola visual yang benar-benar terlihat. Perkiraan ritme cepat dapat dipakai sebagai titik awal lalu disesuaikan dengan ucapan dan kompleksitas informasi; jangan menjadikan jeda 1,5–2 detik sebagai aturan tetap.
- Untuk detail pola dari analisis AI Studio yang dilampirkan pengguna, baca [pola visual Shorts](shorts_visual_patterns.md). Perlakukan klaim retensi dan pola universal di sana sebagai hipotesis, bukan hasil yang terukur.

## 5. Audio

- Pertahankan dialog/voiceover sebagai fokus utama. Sesuaikan musik dan SFX agar tidak menutupi ucapan.
- Cek awal/akhir audio, sinkronisasi, level puncak, dan potensi clipping setelah edit jika alat mendukungnya.
- Sebelum memakai SFX dari katalog, pastikan file dengan nama persis itu ada di folder aset project. Jika tidak ada, pilih berkas yang tersedia atau biarkan tanpa SFX.

## 6. Preview, ekspor, dan pemeriksaan

- Preview bagian yang diubah, termasuk sedikit sebelum dan sesudah cut; periksa juga awal dan akhir video.
- Periksa tidak ada frame hitam, media hilang, subtitle tertutup/terpotong, audio putus, transisi tak sengaja, atau perubahan framing yang tidak diminta.
- Setelah ekspor, periksa file yang benar-benar dihasilkan: durasi, resolusi, frame rate, stream audio/video, dan pemutaran pada beberapa titik penting.
- Jika alat tidak dapat memutar atau merender hasil, sebutkan batas pemeriksaan itu. Jangan menyamakan lint/check struktur dengan pemeriksaan visual hasil akhir.

## 7. Laporkan hasil

Ringkas perubahan yang diterapkan, path project atau video hasil, dan bagian yang diperiksa. Pisahkan tindakan yang sudah dilakukan dari saran atau langkah yang belum dijalankan.
