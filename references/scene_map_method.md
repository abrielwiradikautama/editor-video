# Metode Peta Scene untuk Shorts

Gunakan referensi ini saat pengguna meminta peta scene, hitungan gambar/prompt, atau rencana produksi visual. Peta scene yang diunggah pengguna memberi pola awal yang berguna, bukan standar terverifikasi untuk semua video. Pertahankan label bukti dan batas analisis dari sumber.

## Alur kerja

1. **Kunci sumber waktu.** Gunakan audio/SRT atau video yang benar-benar diperiksa untuk durasi dan batas scene. Jika hanya ada naskah atau klaim analisis AI, tandai timing sebagai perkiraan/belum diverifikasi.
2. **Pecah berdasarkan beat visual.** Buat scene baru saat lokasi, tindakan utama, bukti, reaksi, atau payoff berubah. Satu kalimat dapat mencakup beberapa scene; beberapa kalimat dapat berbagi satu scene.
3. **Pilih pola visual.** Pilih tipe A–J yang paling mendekati atau gabungkan tipe. Tipe menjelaskan cara adegan bekerja; tipe tidak menetapkan jumlah gambar atau durasi.
4. **Hitung kebutuhan aset.** Pisahkan file gambar unik yang harus dibuat, kemunculan gambar di timeline, gambar yang dipakai ulang, dan overlay yang dibuat di editor. Jangan menghitung crop, zoom, atau duplikasi timeline sebagai file baru kecuali memang perlu file baru.
5. **Petakan pose dan prompt.** Catat hanya pose/perubahan yang perlu untuk memperjelas aksi. Gunakan satu BASE sebagai jangkar untuk komposisi/identitas scene dan EDIT untuk perubahan keadaan. Beri ID berurutan dan tautkan setiap EDIT ke gambar acuannya.
6. **Lengkapi arahan edit.** Tambahkan pan/zoom/transisi, tulisan, atau SFX hanya jika membantu beat. Tulisan dan angka yang harus akurat sebaiknya berupa overlay editor.
7. **Cek konsistensi.** Pastikan jumlah file unik sesuai daftar prompt, reuse memiliki ID sumber, durasi sesuai audio atau berlabel perkiraan, dan klaim faktual punya sumber terpisah.

## Pola scene

Kode ini boleh diganti nama atau dikombinasikan bila lebih jelas. Contoh jumlah dan durasi di workbook sumber adalah catatan lokal dari satu analisis, bukan syarat pola.

| Kode | Pola | Kegunaan umum | Aset yang mungkin diperlukan |
|---|---|---|---|
| A | Rangkaian pose, latar terkunci | Aksi berurutan dalam satu tempat, misalnya mengambil, memakai, lalu bereaksi | Beberapa pose full-scene atau karakter/objek terpisah; jumlah mengikuti aksi |
| B | Satu gambar dengan gerak kamera/teks | Pengenalan tokoh/tempat, informasi singkat, atau hold | Satu gambar bisa cukup; overlay dibuat terpisah bila perlu |
| C | Sebelum dan sesudah | Perubahan ekspresi, tindakan, atau keadaan benda | Dua keadaan visual; dapat berupa dua gambar atau perubahan layer |
| D | Bicara/kunyah, tukar mulut | Dialog atau aksi mulut repetitif | Pose mulut, ekspresi, atau layer mulut; hitung sesuai metode yang tersedia |
| E | Panorama dan reaksi/varian | Membuka ruang, menunjukkan kelompok, atau reaksi beruntun | Panorama, layer foreground, dan hanya varian yang dibutuhkan |
| F | Perubahan waktu dengan dissolve | Menua, berdebu, rusak, atau berubah musim | Keadaan awal dan akhir; keadaan antara opsional |
| G | Reveal lewat perubahan bidikan | Mengungkap detail atau gambaran besar melalui zoom | Bisa satu gambar; bila visualnya berubah, hitung gambar endpoint tambahan |
| H | Reuse/callback | Menghubungkan hook dan penutup atau memanggil kembali aset | Tidak perlu gambar baru jika aset lama memadai; catat ID sumber |
| I | Flash hook | Sisipan sangat singkat dari momen dramatis | Reuse frame/aset bila tersedia; gambar baru hanya bila memang perlu |
| J | Beat grafis/jeda | Jeda visual, tanda tanya, atau penekanan singkat | Overlay sederhana bisa dibuat di editor tanpa gambar baru |

Pola tidak harus dipaksakan. Satu scene dapat memakai, misalnya, A untuk rangkaian pose lalu H untuk callback, atau B untuk gambar utama dengan overlay grafis. Jika satu gambar dengan pan/zoom cukup menjelaskan momen, jangan menambah gambar hanya demi memenuhi angka contoh.

## Kolom peta yang disarankan

Untuk rencana produksi yang cukup rinci, siapkan satu baris per scene:

- **ID dan waktu:** nomor scene serta rentang aktual atau perkiraan.
- **Naskah/beat:** potongan kata yang divisualkan dan tujuan gambar.
- **Pola:** kode A–J atau kombinasi.
- **Aset baru:** jumlah file visual unik yang harus dibuat; beri ID aset bila diminta prompt.
- **Reuse:** jumlah/ID aset yang sudah tersedia dan dipakai kembali.
- **Pose/keadaan:** urutan tindakan yang harus terbaca.
- **Edit:** susunan, pergerakan kamera, pergantian pose, transisi, teks, dan SFX yang relevan.
- **Keyakinan:** sumber pengamatan untuk waktu/jumlah yang belum dicek langsung.

Tampilkan daftar prompt BASE/EDIT terpisah hanya bila pengguna meminta prompt atau perlu menyiapkan aset. Untuk tiap EDIT, nyatakan gambar acuan dan perubahan yang diminta. Usahakan satu perubahan utama per prompt; bila generator gagal mempertahankan kontinuitas, kembali ke BASE scene dan buat varian baru dari jangkar yang sama.

## Timing, kepadatan, dan keyakinan

Jangan menjadikan contoh angka sebagai target. Workbook peta yang diberikan pengguna menghitung kepadatan gambar baru per detik dari analisis satu video; workbook itu sendiri menandai sebagian besar timecode 10–56 detik sebagai klaim AI Studio yang belum dicek dengan video, sehingga angka turunannya hanya kisaran berkeyakinan rendah–sedang. Gunakan angka tersebut sebagai pembanding kontekstual saja. Pengamatan langsung pada bagian lain workbook lebih kuat, tetapi tetap berlaku untuk bagian video yang diperiksa itu saja.

Labelkan dasar setiap angka yang tidak terukur langsung:

- **Teramati:** diperiksa dari video/audio/sumber yang tersedia.
- **Perkiraan:** disimpulkan dari naskah, estimasi render, atau cuplikan terbatas.
- **Belum diverifikasi:** klaim analisis pihak lain yang belum dibandingkan dengan sumber.

Jangan memakai waktu 100/200 ms, frekuensi pose, atau jumlah gambar per detik sebagai formula. Gunakan ketelitian yang memang didukung sumber dan kebutuhan pengguna.

## Batas isi dan verifikasi

- Analisis visual menunjukkan apa yang tampak; ia tidak memverifikasi fakta sains/sejarah dalam narasi.
- Tandai klaim yang perlu cek sumber sebelum publikasi. Jangan menyalin klaim AI atau contoh ilustratif sebagai fakta.
- Jangan membuat grafis yang menyiratkan angka, usia, atau hasil riset yang tidak ada dalam naskah/sumber.
- Pertahankan rasio frame, karakter, pakaian, latar, dan framing sesuai proyek jika konsistensi diperlukan.
- Jika narasi tidak membutuhkan banyak pose, jangan memaksakan pergantian gambar tiap beberapa detik. Gunakan still, pan, zoom, teks, atau hold hanya bila mendukung cerita.
