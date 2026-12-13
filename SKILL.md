---
name: editor-video
description: "Sunting footage atau project video yang sudah ada: potong dan susun klip, atur pacing, sinkronkan subtitle/audio, tambahkan overlay, animasikan PNG pose, dan ekspor."
---

# Editor Video

Kerjakan perubahan pada footage atau project editing yang benar-benar tersedia. Utamakan menghasilkan edit yang diminta, bukan hanya memberi analisis atau rencana ketika alat editing bisa digunakan.

## Batas tugas

- Fokus pada editing, penyusunan klip dari aset yang diberikan, animasi pose PNG, dan ekspor video.
- Jangan mengerjakan riset niche, analisis performa kanal, atau penulisan naskah sebagai bagian otomatis dari edit. Gunakan naskah, transkrip, dan referensi yang diberikan sebagai bahan editing.
- Jangan mengarang isi footage, ucapan, timecode, aset, atau spesifikasi ekspor. Bedakan observasi dari asumsi.
- Buat media atau adegan baru hanya bila diminta; jangan mengganti aset pengguna dengan hasil generatif secara diam-diam.

## Pilih cara kerja

Periksa workspace dan jenis project sebelum memilih alat.

- **Project editor yang sudah ada:** edit di aplikasi atau integrasi yang memang menangani project itu. Pertahankan susunan track, aset, dan struktur project yang masih relevan.
- **Project HyperFrames:** kenali dari `hyperframes.json` atau struktur `index.html`/`compositions`. Baca panduan HyperFrames yang tersedia di workspace dan edit komposisi project itu.
- **Footage tanpa project editor:** gunakan alat video yang tersedia. Pakai FFmpeg untuk operasi yang sesuai seperti trim, concat, scale/crop yang diminta, subtitle, audio, dan ekspor. Ukur media dengan `ffprobe` sebelum mengatur timeline.
- **Urutan pose PNG:** jika pengguna meminta menganimasikan PNG, menyusun pose, atau mengikuti workbook Peta Scene, baca [panduan animasi pose PNG](references/png_pose_animation.md).
- **Gaya Shorts dari video contoh:** baca [pola visual Shorts](references/shorts_visual_patterns.md) hanya jika pengguna memberi contoh atau meminta gaya itu diterapkan.

## Alur edit

1. Tentukan perubahan dan file hasil yang diminta. Tanyakan hanya bila pilihan yang belum jelas dapat mengubah hasil secara material.
2. Periksa project dan sumber yang relevan: durasi, resolusi, rasio, frame rate, audio, subtitle, track, dan lokasi aset bila dapat dibaca.
3. Terapkan edit pada project atau media yang sesuai. Jaga bagian yang tidak diminta tetap utuh. Jangan memaksakan rasio 9:16, pergantian shot cepat, musik, transisi, atau efek tanpa dasar dari brief, project, atau referensi.
4. Tinjau preview atau bagian hasil di sekitar titik edit. Perbaiki cut yang memutus ucapan/aksi, subtitle yang salah atau tertutup, audio yang tidak sinkron, media hilang, dan frame kosong.
5. Ekspor bila diminta dan alat mendukung. Ambil spesifikasi dari brief atau project; bila tidak ada dan pilihan itu diperlukan, gunakan default project yang ada atau tanyakan pilihan yang mengubah hasil.

## Aset dan audio

- Pertahankan file sumber. Simpan project atau ekspor sebagai file terpisah kecuali pengguna meminta menimpa file tertentu.
- Gunakan subtitle/transkrip yang tersedia. Periksa ejaan dan sinkronisasi; jangan menebak ucapan yang tidak terdengar jelas.
- Tambahkan SFX hanya bila mendukung edit. Katalog di [sfx_catalog.json](references/sfx_catalog.json) adalah petunjuk pencarian; pastikan nama file yang dipilih benar-benar ada di aset project sebelum memasukkannya.
- Seimbangkan musik dan efek agar ucapan tetap jelas. Periksa clipping dan sinkronisasi bila alat mendukung pemeriksaan tersebut.

## Hasil dan status

- Jika project/video benar-benar diedit, laporkan perubahan, file hasil, dan pemeriksaan yang dilakukan.
- Jika hanya dapat memberi instruksi karena alat editing tidak tersedia, berikan langkah atau timeline yang dapat dijalankan dan katakan dengan jelas bahwa file belum diedit atau dirender.
- Jangan menyebut ekspor, preview, atau verifikasi berhasil tanpa memeriksa hasilnya. Gunakan [template hasil edit](references/edit_output_template.md) bila membantu merangkum pekerjaan.

