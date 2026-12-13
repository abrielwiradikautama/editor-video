# Pipeline Aset PNG untuk Video 2D

Gunakan saat pengguna meminta membuat video/adegan baru dari gambar 2D atau meminta gambar PNG yang akan dianimasikan. Pipeline ini memakai gambar raster dan komposisi 2D; gaya gambarnya mengikuti brief dan boleh realistis/fotografis maupun ilustratif. Perspektif atau kedalaman boleh tampak di dalam gambar, tetapi pipeline tidak membangun model, geometri, atau scene/render 3D.

## 1. Tetapkan brief visual

Catat hanya hal yang sudah diberikan atau disetujui:

- tujuan video, durasi yang diminta, rasio/aspek, resolusi, dan frame rate;
- naskah, voiceover, urutan aksi, dan fakta yang harus terlihat;
- gaya gambar (misalnya realistis/fotografis atau ilustratif), palet, tokoh, pakaian, properti, latar, dan referensi yang disediakan;
- apakah hasil yang diminta berupa PNG, project edit, video final, atau kombinasinya.

Jika naskah belum ada, jangan otomatis menulis atau merisetnya. Minta materi cerita hanya bila ketiadaannya menghalangi pembuatan yang diminta.

## 2. Susun shotlist sebelum membuat banyak gambar

Bagi materi yang diberikan menjadi shot yang mudah diedit. Untuk setiap shot catat ID, beat atau kalimat sumber, durasi sementara, komposisi, aset PNG, gerak 2D, dan status. Durasi sementara harus berjumlah sesuai durasi target bila target tersedia; tandai estimasi yang belum diuji terhadap audio.

Satu shot dapat memakai satu background utuh dengan tokoh/teks overlay, satu gambar penuh yang diberi pan/zoom, atau beberapa layer PNG terpisah. Pilih bentuk termudah yang memenuhi brief. Jangan meminta aset terpisah bila satu frame penuh sudah cukup.

## 3. Tetapkan panduan visual dan kontinuitas

- Jika tokoh berulang, buat satu PNG acuan atau lembar karakter yang disetujui lebih dulu: bentuk wajah, rambut, pakaian, warna, proporsi, dan detail tetap.
- Gunakan gambar acuan tersebut saat meminta pose/ekspresi baru. Jaga ukuran kanvas, sudut pandang, palet, dan arah cahaya sejauh alat memungkinkan.
- Buat pedoman gaya singkat di `plan/image_prompts.md`: media 2D, garis, warna, tekstur, latar, batasan, dan hal yang harus konsisten.
- Simpan keputusan kreatif sebagai arahan project. Jangan menyalin frame, komposisi spesifik, karakter, atau aset dari sumber referensi.

## 4. Buat gambar yang memang diperlukan

Gunakan skill/tool imagegen yang tersedia untuk menghasilkan **berkas PNG 2D**. Bila tool gambar tidak tersedia, serahkan prompt yang siap dipakai dan nyatakan bahwa gambar belum dibuat. Buat gambar dalam urutan ini bila relevan:

1. Latar atau frame penuh untuk shot yang membutuhkan lokasi baru.
2. Tokoh dalam pose/ekspresi yang dibutuhkan, dengan latar transparan jika perlu dipisah.
3. Properti/efek mandiri hanya bila perlu digerakkan terpisah.

Setiap prompt gambar perlu menyebutkan subjek dan aksi, framing, rasio/ukuran yang diminta, gaya visual, konsistensi karakter, isi yang harus dihindari, serta transparansi bila dibutuhkan. Contoh kerangka:

```text
Shot S03 — [aksi yang benar-benar ada di brief]. Gambar raster PNG 2D [gaya/palet yang disetujui],
[framing dan posisi subjek], konsisten dengan gambar acuan [nama file]. PNG [kanvas/aspek].
[Background penuh / latar transparan]. Tanpa tulisan, caption, logo, watermark, atau elemen tambahan.
```

Hasil satu iterasi tidak otomatis menjadi final. Tinjau gambar, minta revisi terarah bila ada penyimpangan, lalu catat versi yang dipilih. Jangan menghasilkan banyak variasi dekoratif yang tidak dipakai.

## 5. Periksa dan simpan aset

- Buka atau inspeksi setiap PNG; periksa isi, tepi potongan, ukuran, orientasi, warna, dan konsistensi.
- Periksa kanal alpha sebelum menyebut gambar transparan. Pastikan subjek tidak terpotong atau memiliki halo yang mengganggu.
- Nama file dengan ID entitas/shot dan versi, misalnya `char-nara_ref_v01.png`, `s03_bg_v02.png`, `s03_prop-lamp_v01.png`.
- Simpan aset asli pengguna di `assets/source/`, hasil gambar di kategori `assets/generated/`, dan pilihan yang dipakai di shotlist. Jangan menimpa sumber.
- Bila alat tidak memberikan PNG atau alpha, konversi hanya jika tool tersedia dan hasilnya dapat diperiksa; jika tidak, laporkan format/keterbatasan yang sebenarnya.

## 6. Gerakkan sebagai komposisi 2D

- Susun layer datar dengan urutan yang eksplisit, misalnya background → prop → karakter → efek → teks/caption.
- Animasi dapat memakai cut, pergantian PNG pose, opacity, posisi, skala, rotasi 2D, masking, atau parallax 2D dari layer gambar yang benar-benar terpisah.
- Untuk ilusi kedalaman, pisahkan foreground/midground/background sebagai PNG 2D dan gerakkan pada laju berbeda. Jangan menggambarkan ini sebagai scene 3D.
- Jika aset berupa satu gambar penuh, beri pan/zoom atau cut. Jangan menyatakan ada gerakan anggota badan atau objek yang tidak tergambar.
- Waktu visual mengikuti voiceover/aksi yang diberikan. Jangan menambahkan transisi, caption, SFX, atau gerak berulang sebagai aturan tetap.

## 7. Preview, revisi, dan serahkan

Buat contact sheet atau preview pendek bila tool mendukung. Tinjau keterbacaan di ukuran layar ponsel, kesinambungan antarshot, ruang aman untuk teks, gerak layer, timing dengan audio, dan frame kosong. Perbaiki masalah sebelum render akhir.

Sertakan shotlist, prompt/versi pilihan, jalur aset final, project edit, dan video final sesuai permintaan. Laporkan batas pemeriksaan atau output yang belum dibuat dengan jelas.
