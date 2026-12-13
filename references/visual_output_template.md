# Template Output Arahan Editing

Pilih format sesuai permintaan. Gunakan format ringkas untuk instruksi editing biasa. Gunakan peta scene saat pengguna meminta analisis scene, perencanaan aset/prompt, atau rincian produksi.

## Arah editing ringkas

- Buat daftar aset singkat hanya jika membantu pengguna menyiapkan timeline.
- Kelompokkan arahan berdasarkan perubahan tempat, aksi, informasi, reaksi, atau punchline. Satu baris untuk satu momen visual.
- Setiap baris menjawab aset/background, susunan, arah gerak atau pergantian pose, dan SFX bila relevan.
- Sebut gerak dengan arah sederhana, misalnya “masuk dari kanan ke tengah” atau “background bergerak ke kiri”. Jangan tulis koordinat, angka skala, rotasi, nama track, atau detail aplikasi kecuali diminta.
- Gunakan waktu dari audio/SRT/video yang diperiksa. Jika belum diukur, tandai sebagai perkiraan atau hilangkan timecode.
- Jangan mengarang nama aset atau file SFX. Gunakan label deskriptif untuk aset yang belum ada dan nama file katalog persis untuk SFX.
- Jika pengguna meminta bedah forensik per frame, tambahkan rincian hanya pada bagian yang diminta dan pisahkan yang terlihat, klaim analisis, inferensi, serta saran.

## Peta scene dan aset

Lihat [metode peta scene](scene_map_method.md) untuk definisi pola dan cara menghitung aset.

Untuk permintaan peta produksi, gunakan tabel ringkas berikut. Satu baris adalah satu scene, bukan satu frame.

| ID / waktu | Potongan naskah | Pola | Aset baru / reuse | Pose atau keadaan utama | Gerak, edit, SFX |
|---|---|---|---|---|---|
| S01 / waktu nyata atau ±perkiraan | Kalimat atau beat | A pose chain; B still; C before/after; D bicara; E panorama; F perubahan waktu; G reveal; H reuse; I flash; J jeda grafis | 6 file baru / 0 reuse | A duduk → mulai menguap → menguap; B bereaksi → ikut menguap | Latar terkunci, zoom pelan; SFX dari katalog atau tanpa SFX |

Catat jumlah **file unik baru** terpisah dari jumlah pemakaian gambar di timeline. Jika adegan membutuhkan banyak pose, sebut pose pentingnya; jangan buat satu baris untuk setiap gambar kecuali pengguna meminta daftar prompt lengkap. Tandai timecode/durasi yang belum diukur sebagai perkiraan.

Jika pengguna meminta prompt gambar, buat daftar aset terpisah dan pakai ID yang sama seperti pada peta scene:

| ID aset | Scene | Jenis | Gambar acuan | Prompt / perubahan |
|---|---|---|---|---|
| G01 | S01 | BASE | — | Tetapkan karakter, latar, komposisi, dan gaya |
| G02 | S01 | EDIT | G01 | Ubah satu keadaan visual; pertahankan identitas dan latar |
| U01 | S03 | REUSE | G01 | Pakai ulang tanpa prompt baru |

BASE menetapkan jangkar identitas dan komposisi scene. EDIT mengubah keadaan visual yang disebut sambil mempertahankan jangkar. Untuk rangkaian pose, edit bisa merujuk gambar sebelumnya; jika identitas/latar mulai bergeser, ulangi dari BASE. Letakkan teks atau angka presisi di editor bila harus terbaca persis.

## Contoh singkat

Contoh berikut memakai peta scene sumber sebagai ilustrasi. Jumlah dan timingnya tidak menjadi standar untuk video lain.

### Peta scene

| ID / waktu | Potongan naskah | Pola | Aset baru / reuse | Pose atau keadaan utama | Gerak, edit, SFX |
|---|---|---|---|---|---|
| S01 / sekitar 5 dtk (estimasi) | Dua teman mengobrol; seorang menguap dan temannya ikut menguap | A — rangkaian pose | 6 baru / 0 reuse | ngobrol → mulai menguap → menguap → teman bereaksi → menahan → ikut menguap | Pertahankan kafe dan framing; potong pose mengikuti narasi; zoom pelan; SFX hanya jika mendukung |

### Prompt aset

- G01 — BASE: dua teman di kafe, tetapkan pakaian, posisi, framing, dan pencahayaan.
- G02–G06 — EDIT dari gambar acuan: pertahankan scene; ubah aksi/ekspresi sesuai urutan pose.
