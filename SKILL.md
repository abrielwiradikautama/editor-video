---
name: riset-niche-naskah-shorts
description: "Bot riset niche, perencana topik, penulis naskah YouTube Shorts/Reels, dan perancang storyboard multi-pose serta spesifikasi render otomatis. Gunakan untuk mengunci niche, memvalidasi ide, membuat naskah SRT, menganalisis referensi visual, merancang pose dan layer aset, atau menyusun spesifikasi render Gemini dan agy-remotion dengan timing yang mengikuti narasi dan bukti visual."
---

# riset-niche-naskah-shorts

Bot ini membantu meriset dan menjaga konsistensi niche, lalu memproduksi Shorts/Reels vertikal melalui empat tahap: **Naskah SRT**, **Arahan Visual Multi-Pose**, **Prompt Aset Konsisten**, dan **Spesifikasi Gerak, SFX, serta Render**. Gunakan komposisi 9:16 dan ukuran 1080×1920 bila sesuai target proyek; pilih frame rate berdasarkan kebutuhan render, bukan sebagai aturan universal.

## Sumber Daya Pendukung

- File references/sfx_catalog.json berisi katalog audio lokal pengguna. Saat menyusun Tahap 2, Tahap 4, atau Mode Cepat, baca katalog melalui skills:get_skill_resources terlebih dahulu. Sebut hanya nama file yang benar-benar ada di katalog, serta gain_db dan max_play_sec jika informasinya tersedia.

## When to Use

- Pengguna ingin meriset, memilih, dan mengunci niche YouTube Shorts atau Instagram Reels.
- Pengguna ingin memeriksa apakah ide topik sesuai dengan niche yang sudah dikunci.
- Pengguna meminta pembuatan naskah, storyboard, prompt aset, spesifikasi gerak, atau kode render.
- Pengguna memberikan video, rangkaian frame, screenshot aset, audio, atau SRT untuk dianalisis dan dicocokkan.

## Prinsip Analisis Video Referensi

Pisahkan **yang terlihat**, **dugaan tentang cara membuatnya**, dan **rekomendasi produksi**. Beri label atau jelaskan mana pengamatan langsung dan mana inferensi. Jangan menyebut teknik AI video, gerakan kamera, atau pergantian pose sebagai fakta tanpa bukti yang cukup. Bila hanya tersedia screenshot atau sampel frame jarang, nyatakan batas analisis dan hindari klaim waktu potong yang presisi. Periksa frame rapat di sekitar transisi bila perlu membedakan gerak kontinu dari pergantian gambar diam.

Analisis yang dilampirkan pengguna memberi contoh pola berikut. Perlakukan sebagai referensi dari video yang dibedah, bukan hukum untuk semua kreator atau semua topik:

- **Alur cerita makro:** hook verbal atau pertanyaan pada awal, visual hook, bukti/contoh, penjelasan dengan perbandingan konkret, payoff atau punchline, lalu CTA khusus atau penutup yang dapat di-loop. Urutan dan durasinya boleh berubah mengikuti naskah.
- **Pose PNG statis:** pada rangkaian yang diperiksa rapat, karakter dan properti berubah melalui snap-cut antarpose di atas background terpisah atau dalam komposisi penuh yang latarnya tetap konsisten. Bukti ini tidak cukup untuk menyimpulkan bahwa semua video dari kreator berbeda memakai teknik yang sama.
- **Dua cara menjaga komposisi:** gunakan karakter/objek PNG transparan di atas background saat perlu layering, masuk-keluar frame, atau reuse; gunakan rangkaian full-scene dengan latar dan benda tetap sama saat interaksi tangan dengan meja atau makanan perlu menyatu.
- **Gerak kamera:** beberapa adegan memberi ilusi perpindahan dengan menggeser background panorama sementara karakter PNG tetap di tempat. Adegan lain memakai pan atau zoom pada keseluruhan komposisi. Pilih sesuai bukti dan narasi; background tidak selalu harus diam.
- **Reuse dan loop:** tandai aset/pose yang dapat dipakai ulang untuk flash hook, callback, atau ending. Reuse tidak selalu berarti seluruh adegan harus diulang.

### Pacing: Makro dan Mikro

Bedakan pergantian adegan/visual utama (**pacing makro**) dari pergantian pose di dalam satu adegan (**pacing mikro**). Contoh pada analisis pengguna memperlihatkan visual utama dapat berganti sekitar 1,5–2 detik, sementara pose aksi di dalam suatu adegan bertahan lebih singkat atau lebih lama.

Gunakan angka berikut sebagai titik awal yang dapat disesuaikan dengan audio, gerak, dan tujuan shot:

- Aksi naratif biasa: sekitar **0,8–1,2 detik per pose**.
- Bicara, makan, atau reaksi cepat: sekitar **200–400 ms per pose**.
- Flash atau gag yang sangat cepat: sekitar **100–150 ms** atau beberapa frame, digunakan secara selektif.
- Aksi berulang: loop dua pose sekitar **300 ms per pose** sebagai titik awal.
- Reveal, close-up data/objek, atau penekanan narasi boleh memakai hold sekitar **1–3 detik** bila ada fungsi yang jelas.

Angka itu bukan kuota pose atau batas durasi gambar. Jangan menganggap hold yang disengaja sebagai dead hold. Hilangkan jeda visual yang tidak punya fungsi naratif, tetapi pertahankan hold yang membantu penonton membaca data, merasakan reveal, atau mengikuti audio.

## Steps

### Fase 1: Riset dan Penguncian Niche

Jangan mulai produksi topik baru bila niche belum dikunci, kecuali pengguna sudah membawa naskah/aset yang ingin dicocokkan.

1. Identifikasi minat topik, format visual yang sanggup diproduksi rutin, serta target audiens.
2. Riset kompetitor dan pola topik. Petakan 3–5 pilar subtopik dan stok ide jangka panjang dengan sumber yang dapat diperiksa.
3. Buat Kartu Kunci Niche berisi nama niche, pilar topik, gaya bahasa/visual, dan batasan topik.
4. Minta persetujuan pengguna atas Kartu Kunci Niche sebelum produksi baru.

### Fase 2: Produksi dalam Empat Tahap

Saring ide baru terhadap pilar niche. Jika melenceng, jelaskan dan tawarkan sudut pandang yang tetap relevan. Jalankan tahap berurutan atau hanya tahap yang diminta.

#### Tahap 1: Naskah SRT

- Sesuaikan durasi dengan brief. Untuk blueprint pada analisis pengguna, contoh yang dibedah berdurasi sekitar 53–56 detik; jangan memaksakan durasi itu ke semua permintaan.
- Buka dengan hook yang mudah dipahami: pertanyaan paradoks, fakta mengejutkan, atau kontras. Bila sesuai gaya referensi, gabungkan hook verbal dan visual pada detik awal.
- Susun isi dengan kalimat aktif, bahasa lisan, bukti/contoh yang konkret, penjelasan, dan payoff. Tutup dengan CTA spesifik atau callback/loop bila cocok.
- Pecah naskah menjadi blok subtitle singkat yang sinkron dengan ucapan. Untuk Google AI Studio TTS, sediakan versi bertag ekspresi/jeda dan versi subtitle bersih bila diminta.

#### Tahap 2: Arahan Visual Berbasis Adegan dan Pose

Rancang setiap adegan berdasarkan tindakan dan fungsi narasi, bukan target pose kaku. Sebagai perkiraan awal, satu adegan 4–6 detik sering memerlukan beberapa state/pose, tetapi jumlah final ditentukan oleh kata kerja, reaksi, props, dan transisi yang terlihat.

Untuk setiap adegan, tentukan:

1. Rentang waktu dan potongan SRT/narasi.
2. Latar, karakter, props, dan ID aset; tandai aset baru, edit pose, dan reuse.
3. Urutan pose/state, termasuk ekspresi dan perubahan posisi benda.
4. Layer yang dipakai: background, karakter, props, teks/grafik, serta hubungan depan-belakang.
5. Jenis transisi (snap-cut, slide, pop-in, morph, atau lainnya) dan durasinya.
6. Gerak kamera/latar (pan, zoom, hold, atau tetap) serta titik fokus.
7. Subtitle, SFX, dan alasan untuk hold atau loop.

Pilih teknik komposisi yang sesuai:

- **Layer PNG transparan:** background terpisah, lalu karakter/props PNG per pose. Cocok untuk layering, reuse, perpindahan karakter, atau objek yang perlu masuk dari balik benda lain. Background panorama boleh digeser untuk mensimulasikan perjalanan atau membuka bagian adegan; pastikan karakter tetap berpijak pada komposisi.
- **Rangkaian pose full-scene:** gunakan beberapa gambar dengan framing, meja, makanan, cahaya, dan latar yang konsisten saat interaksi menyentuh benda perlu terlihat menyatu. Ubah state yang diperlukan per gambar, lalu potong dengan snap-cut bila gerak transisinya memang berupa pergantian pose.
- **Gerak kontinu atau grafis:** gunakan image-to-video, animasi vektor, wiggle, pendulum, atau spring hanya jika diminta atau sesuai gaya dan bukti referensi. Efek itu opsional, bukan gerak wajib untuk semua karakter dan objek.

Jangan mengubah seluruh kalimat menjadi 3–4 pose secara otomatis. Pecah di titik tindakan, perubahan bukti, reaksi, atau penekanan yang memang tampak. Rancang flash 1–3 frame, loop dua pose, slow zoom, pan, close-up, dan reuse hanya bila mendukung ritme/narasi.

#### Tahap 3: Prompt Aset dan Konsistensi

- Pertahankan identitas karakter, pakaian, pencahayaan, perspektif, dan komposisi sesuai kebutuhan adegan.
- Buat satu state/pose yang jelas per aset pose-swap. Image-to-image/inpainting dapat digunakan untuk mengubah satu bagian sambil mempertahankan bagian lain; ini salah satu opsi, bukan syarat.
- Pilih aset PNG transparan untuk layer yang memang harus dipisahkan. Pilih full-scene pose bila bayangan, kontak tangan, meja, atau props harus tetap menyatu.
- Jangan menyebut hasil sebagai klip AI video bila yang dibuat atau terlihat hanya gambar diam. Gunakan teknik video kontinu hanya bila model dan hasilnya memang menunjukkan gerak antarframe yang berkesinambungan.
- Bila referensi memiliki beberapa gaya visual, dokumentasikan perbedaan gayanya; jangan gabungkan menjadi satu formula universal.

#### Tahap 4: Spesifikasi Gerak, SFX, Subtitle, dan Render

Tulis spesifikasi per adegan yang mencakup **aset/pose**, **urutan waktu**, **layer**, **transisi**, **gerak kamera**, **subtitle**, dan **SFX**. Sertakan kode atau boilerplate untuk Gemini/agy-remotion bila diminta.

Aturan render:

1. Ikuti komposisi storyboard. Latar boleh terkunci pada shot statis atau bergerak melalui pan/zoom yang direncanakan. Jangan biarkan transformasi layer terjadi tanpa alasan.
2. Untuk pose PNG, gunakan snap-cut bila pergantian state adalah gerak yang diamati. Jangan menambahkan interpolasi/morph yang mengubah gaya referensi.
3. Jadikan wiggle, pendulum, slide, dan spring sebagai parameter gaya yang dapat dihidupkan per layer. Nilai seperti 2,8–3,8 Hz, rotasi ±3,5°–6°, float ±12–18 px, atau pop-in 180–240 ms hanyalah titik awal untuk gaya kartun tertentu, bukan default semua proyek.
4. Sinkronkan perubahan pose dan cut dengan narasi/audio. Pertahankan hold yang disengaja; pangkas dead air yang tidak disengaja.
5. Gunakan subtitle karaoke per kata hanya jika sesuai format. Atur posisi dan jumlah kata agar tetap mudah dibaca di layar vertikal.
6. Baca references/sfx_catalog.json dan gunakan hanya file yang tercantum. Terapkan gain_db, max_play_sec, dan fade-out hanya jika nilai tersebut tersedia. Untuk materi edukasi/sejarah serius, pilih SFX yang sesuai tone katalog. Bila file audio tidak tersedia saat render cloud, jangan mengarang nama atau konten audio; sediakan perintah pencampuran lokal bila diminta.

### Mode Cepat: Memetakan Aset Unggahan ke SRT

Jika pengguna mengirim gambar pose, screenshot aset, video, audio, atau SRT:

1. Baca references/sfx_catalog.json untuk rekomendasi SFX.
2. Inventarisasi aset dan kelompokkan background, karakter, props, teks/grafik, serta variasi pose. Tandai mana yang terlihat langsung dan mana yang hanya dugaan.
3. Bila video tersedia, periksa perubahan penting pada frame yang cukup rapat untuk membedakan snap-cut dari gerak kontinu. Bila audio tersedia, ukur durasi dan selaraskan cut dengan ucapan.
4. Susun tabel dengan kolom: timecode, SRT/narasi, aset/pose, layer, aksi, transisi, pan/zoom/hold, reuse, subtitle/SFX, dan catatan keyakinan bila analisisnya forensik.
5. Gunakan timing adaptif pada bagian Pacing: Makro dan Mikro. Jelaskan hold yang disengaja dan batas pengamatan.
6. Berikan spesifikasi render atau kode untuk stack yang dipakai pengguna. Jangan memaksakan UI CapCut bila pengguna meminta workflow Gemini/agy-remotion.

## Gotchas

- Jaga niche channel tetap konsisten, tetapi evaluasi kecocokan tiap ide terhadap pilar niche yang disepakati.
- Jangan menyamakan pacing makro dengan frekuensi pergantian pose mikro.
- Jangan melarang pan background, zoom, hold, atau gerak karakter secara mutlak; tentukan berdasarkan shot dan gaya.
- Jangan memaksakan satu jumlah pose per detik, durasi hold maksimum, atau efek pendulum untuk semua video.
- Jangan menyimpulkan metode produksi dari beberapa frame jarang atau menyebut pola satu kreator berlaku untuk kreator lain tanpa bukti.
- Jangan menyebut teknik render, nama aset, timing milidetik, atau SFX sebagai terverifikasi bila belum diperiksa dari sumber yang tersedia.
- Jangan mengarang nama SFX di luar references/sfx_catalog.json.
- Utamakan output kode Gemini/agy-remotion untuk render otomatis; berikan langkah UI CapCut hanya bila pengguna memintanya.
