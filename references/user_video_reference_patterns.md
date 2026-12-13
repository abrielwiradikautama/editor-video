# Pola dari Empat Video Referensi Langsung

Catatan ini merangkum empat MP4 yang diberikan pengguna pada 2026-12-13 untuk membantu workflow video PNG. Ini adalah observasi khusus sampel, bukan aturan umum untuk semua Shorts atau bukti performa.

## Batas pemeriksaan

- Metadata dibaca dari setiap file. Visual ditinjau dari contact sheet dengan sampel satu frame tiap 4 detik; ini cukup untuk mengenali jenis shot dan perubahan lokasi, bukan merekonstruksi setiap cut.
- Audio tidak ditranskripsi atau dianalisis. Teks kecil pada subtitle tidak seluruhnya terbaca pada sampel; jangan mengutip kalimat atau menyimpulkan timing caption dari catatan ini.
- Video asli tidak disalin ke repo. Nama file di bawah mengacu pada attachment yang diberikan dan dapat berubah karena berada di cache aplikasi.

| File attachment | Durasi | Gambar / frame rate | Audio/video |
|---|---:|---|---|
| `1000411037_small[1].mp4` | 53,17 dtk | 1280×720, 60 fps | AAC / HEVC |
| `1000410927_small[1].mp4` | 56,09 dtk | 1280×720, 60 fps | AAC / HEVC |
| `1000411036_small[1].mp4` | 51,27 dtk | 1280×720, 60 fps | AAC / HEVC |
| `1000411038_small[1].mp4` | 50,21 dtk | 1280×720, 60 fps | AAC / HEVC |

## Hal yang tampak pada sampel

- **`1000411037_small[1].mp4`:** adegan kantor/kehidupan modern berganti dengan lokasi pasar dan desa bergaya masa lampau, tokoh berpakaian sesuai adegan, contoh kerja/produksi, lalu kembali ke suasana sehari-hari. Beberapa gambar terasa seperti cutaway cerita penuh, bukan elemen transparan.
- **`1000410927_small[1].mp4`:** host makan menjadi jangkar, diselingi rangkaian jamuan dan tokoh istana bergaya Bizantium, close-up ekspresi, serta insert properti/peralatan makan. Host muncul lagi setelah reenactment.
- **`1000411036_small[1].mp4`:** urutan gambar memperlihatkan tempat berlindung dan tahap bangunan sederhana, kemudian atap/rumah dan panel surya modern. Satu tokoh muncul dalam beberapa lingkungan yang berbeda.
- **`1000411038_small[1].mp4`:** host di rumah bergantian dengan visual produk/kemasan, orang di ruang usaha atau greenhouse, gedung/perusahaan, dan kendaraan pengiriman. Ada beberapa tulisan besar di dalam gambar yang berfungsi sebagai label/penekanan.

Pada keempatnya, sampel menunjukkan campuran host atau adegan orang nyata dengan visual reenactment/AI yang terlihat realistis. Caption bahasa Indonesia berada di area bawah-tengah; beberapa sampel menampilkan kata berwarna cerah sebagai penekanan. Sampel tidak cukup untuk menetapkan jumlah cut, durasi caption, atau gerak kamera secara presisi.

## Adaptasi untuk workflow PNG

- Perlakukan gaya realistis/fotografis sebagai salah satu pilihan PNG. PNG adalah format raster 2D; gambar boleh menggambarkan perspektif dan ruang, tetapi skill tidak membangun scene, mesh, atau render 3D.
- Gunakan satu PNG scene penuh sebagai cutaway bila itu sudah menyampaikan beat. Pisahkan karakter atau properti menjadi PNG transparan hanya bila perlu animasi independen atau reuse.
- Bila host footage tersedia, pertahankan sebagai footage. Bila pengguna meminta host dalam gambar baru, pakai gambar acuan yang disetujui dan cek konsistensi identitas di latar berbeda.
- Buat caption dan label presisi sebagai teks terpisah di editor, bukan teks yang digambar ke PNG generatif. Ikuti warna/posisi hanya jika pengguna ingin gaya referensi ini; jangan menambahkan nama perusahaan, logo, atau klaim baru.
- Berkas referensi berukuran 1280×720. Jangan menganggapnya bukti bahwa ekspor harus 16:9 atau 9:16; gunakan rasio yang diminta pengguna atau project tujuan.
- Jika ingin meniru gerak, ukur dari video asli pada titik yang relevan. Contact sheet ini hanya mendukung urutan visual umum, bukan estimasi cut atau gerakan yang akurat.

## Kasus telaah video Garpu

Bagian ini memakai catatan pengamatan pengguna pada analisis Google AI Studio dan pemeriksaan sampel tambahan pada `1000410927_small[1].mp4`. Baca [protokol forensik video referensi](video_reference_forensics.md) sebelum memakai timestamp atau menghitung aset.

### Temuan dengan batas bukti

- Metadata file: durasi `56.094708` dtk menurut `ffprobe`, 1280×720, 60 fps. Jangan mengganti angka metadata ini dengan durasi yang disebut AI Studio (`56.033` dtk) tanpa menjelaskan perbedaan sumber pengukuran.
- Sampel pertama pada `00:00` memperlihatkan satu visual hook singkat dengan setan sebelum urutan pose makan yang dicatat pengguna.
- **Catatan pengguna, 0–4,2 dtk:** pose garpu turun, pose garpu terangkat, pose menggulung/mengangkat mi dan membuka mulut, lalu reuse pose tubuh dengan perubahan ekspresi kepala dan kemunculan setan. Pengguna melaporkan tokoh/elemen sebagai PNG transparan dan latar terpisah.
- **Catatan pengguna, sekitar 4,8–9,5 dtk:** raja duduk; pose pisau terangkat lalu digunakan pada daging; roti diangkat, diturunkan ke meja/saus, lalu dimakan. Pengguna melaporkan komposisi meja dan makanan dipakai tetap di antara perubahan pose.
- Sampel visual tambahan pada interval 100 ms untuk 0–4,2 dtk dan 200 ms untuk 4–10 dtk mendukung adanya pose gambar yang berganti dan komposisi adegan yang sebagian besar tetap. Ini bukan pemeriksaan setiap frame dan tidak mengesahkan timestamp cut sampai milidetik.
- Video ekspor yang terlihat tidak membuktikan apakah tokoh, latar, meja, atau properti berasal dari file PNG terpisah atau dari frame komposit penuh. Pernyataan transparansi/layer di atas adalah catatan pengguna, bukan sesuatu yang dapat dibaca dari alpha video.

### Klaim yang belum terverifikasi

- Analisis AI Studio awal menyebut 12 aset utama termasuk 11 klip I2V; analisis berikutnya menyebut sekitar 42–44 gambar PNG. Kedua hitungan itu saling bertentangan dan tidak didukung daftar file proyek sumber.
- Ringkasan AI menyebut 12 scene, tetapi uraian rinci memberi label sampai Scene 13. Total aset unik, jumlah file transparan, dan reuse untuk 10–56 dtk belum diverifikasi terhadap proyek sumber atau pemeriksaan frame menyeluruh.
- Jangan gunakan angka `42–44`, hitungan per scene, atau timestamp AI Studio setelah 10 dtk sebagai fakta atau default produksi. Simpan sebagai hipotesis sampai tiap klaim dicek.

### Pelajaran yang dapat dipakai

- Gerak yang tampak hidup dapat berasal dari pergantian gambar pose, cut yang tepat waktu, pan/zoom, atau gabungannya; jangan menyimpulkan I2V hanya dari gaya fotorealistis.
- Pilih aset penuh, layer PNG transparan, atau gambar induk dengan varian edit berdasarkan brief dan hasil yang bisa diperiksa. Kunci latar/komposisi saat perlu kontinuitas, tetapi jangan menganggap model gambar akan mempertahankan piksel persis sama.
- Hitung aset unik dari file/daftar sumber bila tersedia. Dari video saja laporkan jumlah keadaan visual yang teramati atau rentang perkiraan, dan tandai metode serta keyakinannya.

## Analisis AI Studio untuk video Garam

Lampiran yang sama juga berisi analisis AI Studio untuk video bertema garam, yang dipetakan dari isinya ke `1000411037_small[1].mp4` (durasi metadata `53.17` dtk). AI mengklaim sekitar 48–50 file PNG, sembilan latar, sekitar 40 pose, dan loop dua pose tiap 300 ms pada adegan kerja.

Angka dan timing tersebut **belum diverifikasi** dari project sumber atau pemeriksaan rapat video ini. Analisis per 100 ms yang ditulis model tidak dengan sendirinya membuktikan bahwa setiap titik diperiksa pada media. Sampel tiap 4 detik yang terdokumentasi di atas hanya mendukung urutan visual umum. Gunakan temuan ini sebagai daftar hipotesis untuk diperiksa bila video Garam diminta dianalisis lebih lanjut; jangan jadikan hitungan 48–50 atau loop 300 ms sebagai fakta/default produksi.
