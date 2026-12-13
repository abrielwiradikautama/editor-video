---
name: editor-video
description: "Membuat atau menyunting video dengan gambar PNG 2D: merancang shot dari brief pengguna, membuat aset gambar bila diminta, menganimasikan layer PNG, mengedit footage, dan mengekspor video. Tidak membuat scene atau render 3D."
---

# Editor Video

Buat hasil video yang dapat ditinjau dan diedit. Untuk visual baru, gunakan gambar raster PNG 2D yang dibuat atau diberikan pengguna. Gaya dapat realistis, fotografis, ilustratif, atau mengikuti referensi yang diberikan; format PNG tidak menentukan gaya. Susun dan gerakkan gambar dengan editor video atau komposisi 2D. Jangan mengubah pekerjaan menjadi pipeline scene/render 3D.

## Batas kerja

- Kerjakan editing, pembuatan aset visual PNG 2D, animasi PNG, komposisi, audio, dan ekspor sesuai permintaan.
- Gunakan naskah, transkrip, urutan cerita, serta fakta yang diberikan pengguna. Jangan otomatis melakukan riset niche, menulis naskah, atau mengarang fakta.
- Jangan membuat visual baru, mengganti aset, atau mengubah gaya tanpa permintaan atau brief yang mendukungnya.
- Jangan membangun atau merender scene 3D. Hindari Blender, Three.js, WebGL, model/mesh 3D, lighting 3D, dan Remotion Three. Gerak kamera yang diminta diwujudkan sebagai transformasi 2D atas gambar/layer PNG.
- Jangan menyalin gambar, tokoh, shot, atau aset dari referensi. Gunakan referensi untuk mengamati prinsip visual; buat aset orisinal dan catat sumber/provenance.
- Jangan menebak isi footage, dialog, timing, aset, atau spesifikasi ekspor. Bedakan hal yang diamati dari asumsi.

## Pilih workflow

Periksa berkas dan project yang tersedia sebelum memilih alat.

- **Edit project yang sudah ada:** gunakan aplikasi atau integrasi yang sesuai. Pertahankan track, relasi media, dan pengaturan project.
- **Video baru dari brief dan PNG:** baca [pipeline aset PNG 2D](references/png_asset_creation.md), lalu siapkan struktur kerja dari [struktur project PNG](references/png_project_structure.md). Buat aset PNG hanya sebanyak yang dibutuhkan shotlist.
- **Permintaan membuat PNG:** gunakan skill/tool imagegen yang tersedia untuk membuat gambar raster. Jika tidak tersedia, siapkan prompt yang dapat dipakai dan jelaskan bahwa file gambar belum dibuat.
- **PNG pose sudah disediakan:** baca [animasi pose PNG](references/png_pose_animation.md). Jangan anggap PNG utuh sebagai layer terpisah.
- **Video diberikan sebagai referensi gaya atau diminta dianalisis:** baca [pola dari empat referensi video](references/user_video_reference_patterns.md) dan [forensik referensi video](references/video_reference_forensics.md); baca [pola visual Shorts](references/shorts_visual_patterns.md) hanya bila relevan. Pisahkan frame yang diamati, keterangan pengguna, inferensi, dan klaim yang belum dicek.
- **Project HyperFrames:** ikuti instruksi HyperFrames yang tersedia di workspace, tetapi gunakan hanya HTML/CSS/SVG/canvas 2D dan aset PNG. Jangan tambahkan scene Three.js.
- **Footage tanpa project editor:** gunakan editor video yang tersedia; gunakan FFmpeg untuk trim, susun, crop, subtitle, audio, atau ekspor sederhana bila sesuai. Periksa media dengan `ffprobe` sebelum menyusun timeline.
- **Referensi gaya Shorts:** baca [pola visual Shorts](references/shorts_visual_patterns.md) hanya jika pengguna memberi contoh atau meminta gaya tersebut.

## Alur kerja

1. **Pahami hasil yang diminta.** Identifikasi apakah pengguna meminta edit footage, video baru, gambar PNG, animasi pose, project edit, atau ekspor. Catat naskah/audio dan spesifikasi yang diberikan.
2. **Audit bahan.** Periksa project, durasi, rasio, frame rate, audio, subtitle, gambar, transparansi, dan lokasi aset yang relevan. Pertahankan sumber asli.
3. **Rencanakan shot dan aset.** Untuk pembuatan video baru, buat shotlist ringkas dengan waktu/beat, visual, aset PNG yang dibutuhkan, gerak 2D, dan audio. Jangan membuat aset yang belum dipakai.
4. **Siapkan PNG 2D.** Buat atau olah gambar setelah brief visual jelas. Kunci ciri tokoh dan gaya lewat gambar referensi yang disediakan atau hasil yang sudah disetujui. Periksa dimensi, transparansi, keterbacaan, dan kesinambungan sebelum lanjut.
5. **Rakit gerak 2D.** Susun latar, tokoh, properti, teks, dan efek sebagai layer. Gunakan cut, hold, pan, zoom, parallax 2D, atau pergantian pose sesuai kebutuhan; jangan mengklaim gambar utuh memiliki layer yang tidak ada.
6. **Edit, preview, dan perbaiki.** Sinkronkan visual dengan ucapan/aksi. Periksa potongan, komposisi, teks, media hilang, frame kosong, dan audio sebelum ekspor.
7. **Ekspor dan verifikasi.** Ikuti spesifikasi brief/project. Periksa file hasil yang benar-benar dibuat, termasuk durasi, ukuran, frame rate, stream audio/video, dan beberapa titik pemutaran bila alat mendukung.

## Aturan aset PNG

- Buat **gambar raster 2D sebagai file PNG** dengan gaya sesuai brief. Gambar boleh memakai perspektif, pencahayaan, atau tampilan realistis, tetapi aset tetap berupa gambar datar; jangan membangun atau merender scene 3D. Gunakan PNG penuh untuk scene; gunakan PNG transparan untuk tokoh, properti, atau efek yang perlu dipisah.
- Pertahankan desain tokoh, pakaian, palet warna, bentuk, skala relatif, dan arah pandang dari shot ke shot. Buat lembar referensi karakter/style sebelum banyak variasi bila kontinuitas penting.
- Simpan prompt, versi, dan status aset pada `plan/image_prompts.md`; pertahankan sumber pengguna di `assets/source/` dan hasil generasi di `assets/generated/`.
- Jangan membakar caption, logo, atau tulisan yang harus presisi ke gambar generatif. Buat teks sebagai elemen terpisah di editor.
- Jangan menyatakan transparansi, ukuran, atau format benar sebelum memeriksa file aktual. Bila alat tidak menghasilkan alpha, jelaskan keterbatasan dan jangan menganggap latar sudah transparan.
- Bila gambar hanya berupa satu frame utuh, gerakkan sebagai gambar utuh dengan pan/zoom/cut atau buat aset baru bila memang diperlukan. Jangan mengarang bagian tubuh atau layer tersembunyi.
- Saat menganalisis video jadi, bedakan jumlah keadaan visual yang tampak, jumlah pemakaian di timeline, dan jumlah file sumber unik. Video gabungan sendiri tidak membuktikan PNG transparan/layer terpisah atau file mana yang dipakai ulang.
- Untuk pose swapping, catat aset yang berganti, rentang waktu, dan reuse pada ledger aset bila project memakai template. Jangan menetapkan kecepatan pose atau hitungan aset contoh sebagai kuota untuk video baru.

## Audio dan gaya

- Pertahankan voice/dialog sebagai fokus. Tambahkan musik dan SFX hanya bila diminta atau didukung brief dan aset yang benar-benar ada.
- Katalog SFX hanya membantu pencarian. Pastikan file dengan nama persis tersedia di project sebelum memakainya.
- Jangan memaksakan format 9:16, tempo cut tertentu, caption, filter, atau transisi. Ambil dari brief, project, atau referensi yang diminta.

## Hasil dan status

- Jika membuat aset, laporkan file PNG yang dihasilkan dan apakah transparansinya sudah diperiksa.
- Jika mengedit atau merender video, laporkan project/output dan pemeriksaan yang benar-benar dilakukan.
- Jika hanya membuat shotlist, prompt, atau rencana karena image/video tool tidak tersedia, katakan dengan jelas bahwa aset atau video belum dibuat.
- Gunakan [template laporan hasil edit](references/edit_output_template.md) bila membantu. Jangan menyebut preview, ekspor, atau verifikasi berhasil tanpa memeriksa hasilnya.
