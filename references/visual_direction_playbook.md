# Playbook Arahan Visual Shorts

Gunakan panduan ini saat menganalisis video/frame referensi atau mengubah naskah menjadi storyboard dan instruksi editing.

## Pilih jenis pekerjaan

- **Analisis referensi:** catat apa yang terlihat, lalu pisahkan klaim analisis lain, inferensi, dan saran produksi.
- **Peta scene:** rencanakan scene, pola visual, jumlah gambar baru, reuse, pose, dan prompt. Ikuti [metode peta scene](scene_map_method.md).
- **Panduan editing:** ubah narasi menjadi adegan yang bisa langsung dipraktikkan. Jawaban default ringkas, tanpa koordinat teknis.
- **Spesifikasi render:** berikan layer, durasi, efek, atau kode lebih rinci hanya jika diminta.

## Ubah narasi menjadi adegan

1. Gunakan audio/SRT untuk menemukan awal dan akhir kalimat. Jika tidak tersedia, tandai timecode sebagai perkiraan; jangan membuat timestamp presisi seolah sudah diukur.
2. Buat visual baru saat tempat, tindakan, bukti, reaksi, atau punchline berubah. Jangan membuat potongan baru untuk setiap kata benda.
3. Tentukan satu fokus utama tiap adegan: apa yang penonton perlu lihat atau pahami pada saat itu.
4. Tentukan pola visual yang paling sederhana; gabungkan pola jika satu pola saja tidak menjelaskan adegan. Pola bukan batas jumlah gambar.
5. Catat jumlah gambar unik yang perlu dibuat terpisah dari jumlah pose, penggunaan ulang, crop, atau kemunculan gambar pada timeline.
6. Sebut aset baru, aset yang dipakai ulang, dan duplikasi PNG jika itu membantu pengguna menyiapkan timeline.
7. Selaraskan aksi dengan kata yang terdengar. Jika aksi penting berubah di dalam satu scene, masukkan sebagai pose atau momen visual di scene yang sama; jangan memecah scene hanya demi satu pose.

## Pilih komposisi dan gerak

- **PNG transparan di atas background:** gunakan saat karakter/objek perlu dipindah, dilapis, dimunculkan dari tepi/balik benda, atau dipakai kembali. Latar panorama boleh digeser sementara karakter tetap relatif diam, bila itu cara sederhana untuk membuka ruang atau memberi ilusi perjalanan.
- **Rangkaian full-scene:** gunakan pose dengan latar dan framing konsisten saat tangan menyentuh, mengangkat, menuang, menyerahkan, atau meletakkan benda dan kontaknya perlu tampak menyatu.
- **Karakter berpindah:** bila latar tetap, cukup arahkan PNG masuk/keluar atau bergerak dari kanan ke kiri/kiri ke kanan. Sebut pose berjalan hanya bila pose/aset itu tersedia atau perlu dibuat.
- **Loop dua pose:** untuk aksi repetitif, pertimbangkan dua pose yang ditukar berulang. Analisis Garam memberi contoh kerja tambang/tambak sekitar 300 ms per pose; ini contoh, bukan ketentuan.
- **Reuse:** tandai ID/aset yang dipakai ulang untuk callback, flash hook, atau ending. Reuse karakter/pose tidak otomatis berarti seluruh adegan harus diulang.
- **Teks dan angka:** jika kata atau angka harus terbaca persis, tambahkan sebagai teks editor/overlay berdasarkan naskah dan sumber. Jangan mengandalkan generator gambar untuk ejaan atau data akurat.
- Wiggle, pendulum, shake, blur, dan gerak kontinu bersifat opsional. Pilih hanya bila mendukung aksi atau terlihat pada referensi.

## Timing sebagai bukti, bukan rumus

Pakai durasi audio dan perubahan visual yang benar-benar diperiksa. Analisis pengguna memuat contoh pose biasa sekitar 0,8–1,2 detik, bicara/makan sekitar 200–400 ms, flash komedi sekitar 100–150 ms, loop kerja dua pose sekitar 300 ms, serta hold/reveal 1–3 detik. Workbook peta scene lain mencatat kepadatan sekitar 0,74 gambar baru per detik untuk satu video, tetapi sebagian besar hitungannya berasal dari klaim analisis AI yang belum dicek terhadap video. Semua angka ini hanya titik pembanding dari sumber masing-masing; jangan terapkan sebagai pola wajib atau target.

Jangan lakukan breakdown per 100/200 ms kecuali pengguna memintanya atau sumber videonya memang diperiksa pada ketelitian itu. Jika pengamatan berasal dari screenshot jarang atau estimasi alat, laporkan kisaran dan batas kepastian, bukan durasi frame yang pasti. Jika belum ada audio/SRT, tandai durasi sebagai perkiraan.

## Pisahkan fakta, klaim, dan saran

Untuk analisis referensi, gunakan kategori yang jelas:

- **Terlihat:** perubahan pose, komposisi, objek, atau frame yang dapat ditunjuk langsung.
- **Klaim analisis:** hasil hitung atau deskripsi dari AI Studio/alat lain yang belum diverifikasi terhadap sumber.
- **Inferensi:** cara aset/efek mungkin dibuat; tandai sebagai dugaan.
- **Saran:** cara praktis meniru efek untuk proyek pengguna.

Tingkat keyakinan harus mengikuti sumbernya. Pengamatan video langsung dapat lebih kuat daripada analisis AI yang belum dicek; screenshot jarang hanya mendukung kisaran. Fakta ilmiah atau sejarah di dalam naskah perlu sumber faktual terpisah sebelum dipublikasikan. Storyboard hanya menunjukkan cara menggambarkan klaim, bukan membuktikan klaim tersebut.

Jangan menyebut AI video, keyframe, teknik layer, atau workflow editor sebagai fakta tanpa bukti langsung. Bedakan pola dari satu video dengan aturan umum kreator.

## Gaya instruksi editing default

Buat hasil yang dapat dipindai cepat: aset/background, susunan, arah gerak atau pergantian pose, lalu SFX bila relevan. Pakai istilah yang mudah dieksekusi seperti “PNG ikan masuk dari kiri ke tengah”, “tukar pose mulut tertutup ke terbuka”, atau “geser background panorama ke kanan”. Jangan cantumkan koordinat X/Y, skala persen, derajat rotasi, nomor track, atau keyframe awal/akhir teknis kecuali diminta.

Gunakan format yang sesuai pada [template output editing](visual_output_template.md). Untuk rekomendasi efek suara, gunakan hanya nama file yang benar-benar ada di [katalog SFX](sfx_catalog.json); jika tidak ada yang cocok, tulis “tanpa SFX” atau kosongkan.
