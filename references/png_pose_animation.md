# Animasi Pose dari PNG

Gunakan saat pengguna memberi satu atau beberapa PNG pose dan meminta rangkaian itu disusun atau dianimasikan. PNG adalah aset sumber. Bila pengguna juga meminta gambar baru, ikuti [pipeline aset PNG 2D](png_asset_creation.md). Baca [workflow editing](video_editing_workflow.md) untuk pemilihan alat dan pemeriksaan hasil. Animasi menggunakan transformasi/komposisi 2D, bukan scene 3D.

Jika sumber yang diberikan berupa video hasil jadi dan pengguna meminta analisis pose/reuse, ikuti [forensik video referensi](video_reference_forensics.md); jangan memakai aturan inventaris PNG di bawah untuk menebak file sumber dari video gabungan.

## Inventaris aset

- Catat nama berkas, dimensi, transparansi yang terdeteksi, dan isi visual yang benar-benar tampak.
- Beri ID `G01`, `G02`, dan seterusnya pada gambar unik yang dipakai; selalu simpan nama berkas aslinya.
- Bila gambar yang sama dipakai kembali, rujuk ID gambar semula dan tandai sebagai reuse. Jangan menghitungnya sebagai aset baru.
- Susun urutan dari nomor/nama berkas dan perubahan yang tampak. Jika urutan tetap ambigu, pilih urutan yang paling masuk akal, tandai asumsi, lalu buat draf yang aman.
- Jangan menyimpulkan dialog, emosi, aksi di luar bingkai, atau hubungan sebab-akibat sebagai fakta. Jika tidak ada naskah, tulis `— (tidak diberikan)`.
- Jangan menganggap PNG memiliki layer atau bagian transparan terpisah. Jika hanya satu gambar utuh, gerakkan gambar utuh dengan crop, pan, zoom, atau cut yang aman.

## Kelompokkan scene dan pilih pola

Bentuk scene berurutan `V1`, `V2`, dan seterusnya berdasarkan pergantian latar, tokoh, sudut, atau aksi. Pertahankan latar terkunci untuk rangkaian pose yang memang satu tempat. Pilih pola sesuai aset yang tersedia; jumlah di bawah ini adalah acuan workbook, bukan kuota.

| Tipe | Pola dari workbook | Gerak utama | Kisaran waktu acuan |
|---|---|---|---|
| A | Rantai pose, latar terkunci | Cut antarpose; satu zoom pelan untuk rangkaian | 0,7–1,2 dtk per pose |
| B | Satu gambar | Zoom, hold, atau pan; teks sebagai overlay terpisah | 2,5–5 dtk |
| C | Dua pose sebelum/sesudah | Cut ke pose kedua, lalu punch-in bila perlu | 0,4–2,3 dtk per pose |
| D | Varian mulut/pose untuk bicara atau makan | Tukar pose singkat hanya jika gambar tersedia | 0,10–0,30 dtk per varian |
| E | Panorama dengan varian reaksi | Pan latar, lalu cut ke reaksi | 0,4–1 dtk per gambar |
| F | Perubahan waktu/keadaan dalam beberapa gambar | Crossfade; sebut crossfade, bukan morph | 0,6–0,8 dtk per gambar |
| G | Satu aset, dua bidikan | Reveal dari detail ke gambar penuh | 1,5–3 dtk |
| H | Callback/reuse | Pakai lagi aset lama; tidak menambah gambar baru | 3–8 dtk per scene |
| I | Flash hook | Tampilkan frame/pose dramatis sangat singkat | sekitar 0,1 dtk |
| J | Beat grafis/jeda | Elemen grafis sederhana; hening bila mengikuti workbook | sekitar 1 dtk |

Kisaran tersebut berasal dari workbook `peta-scene-dafiology.xlsx`. Jika workbook tidak tersedia, gunakan hanya sebagai titik awal yang dapat diubah. Jangan menganggapnya sebagai ritme wajib atau bukti durasi pada video referensi.

## Hitung dan susun timeline

- Cantumkan waktu mulai, durasi, dan waktu selesai per scene. Pastikan waktu scene berurutan dan hitungannya konsisten.
- Atur jumlah gambar dan durasi berdasarkan aksi yang terlihat dan audio bila tersedia. Jangan menambah atau menggandakan pose hanya demi memenuhi pola.
- Gunakan cut langsung untuk pergantian pose. Pakai crossfade hanya bila perubahan memang dimaksudkan terasa bertahap.
- Tulis arah/intensitas gerak yang dapat diedit, seperti `zoom-in pelan`, `pan kiri ke kanan`, atau `cut ke close-up`; hindari arahan kabur seperti “lebih hidup”.
- Masukkan SFX hanya jika pengguna memberi audio atau berkasnya ditemukan di project. Tulis `Tanpa SFX` bila tidak tersedia atau tidak dibutuhkan.
- Jika workbook diedit langsung, pertahankan rumus dan kode warnanya; ubah hanya sel input yang memang ditujukan untuk diisi.

## Batas bukti workbook

Sheet `Baca Dulu` menyebut analisis `Video Garpu` pada 0–10 detik berasal dari pengamatan, sedangkan 10–56 detik berisi klaim AI Studio yang belum diverifikasi dan berkepastian lebih rendah. Pertahankan label keyakinan/provenance itu saat mengutip atau memakai timing. Jangan menyajikan rincian yang belum diverifikasi sebagai fakta tentang video.

## Hasil yang diserahkan

Jika diminta peta scene, berikan inventaris singkat dan tabel timeline yang cukup untuk menyunting:

| Scene | Mulai | Durasi | Selesai | Aset baru | Reuse | Pose/aksi terlihat | Cut/gerak | Audio/SFX |
|---|---:|---:|---:|---|---|---|---|---|

Jika pengguna meminta video jadi dan alat render tersedia, rakit/edit di project yang sesuai lalu periksa hasilnya. Jika hanya dapat memberi peta, katakan bahwa file video belum dirender. Jangan menjanjikan prompt BASE/EDIT atau gambar baru sudah dibuat jika tidak ada hasil berkasnya.
