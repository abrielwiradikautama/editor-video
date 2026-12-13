# Forensik Video Referensi dan Timeline Aset

Gunakan saat pengguna meminta pemeriksaan teknik gerak, pergantian pose, reuse, atau hitungan aset dari video jadi. Baca hanya untuk tugas analisis referensi; untuk mengedit footage, ikuti [workflow editing](video_editing_workflow.md).

## Pisahkan jenis bukti

Labeli setiap kesimpulan sebagai salah satu dari berikut:

- **Terukur:** metadata yang dibaca dari file, misalnya resolusi, frame rate, durasi, atau frame hasil ekstraksi.
- **Terlihat:** isi frame atau perubahan visual yang diperiksa langsung. Sebut rentang/titik sampel yang diperiksa.
- **Dilaporkan pengguna:** pengetahuan pengguna tentang file PNG, layer, proses edit, atau timestamp. Jangan ubah laporan ini menjadi klaim hasil pemeriksaan mandiri.
- **Inferensi:** penjelasan paling mungkin dari pola frame, misalnya pose swapping. Sebutkan bukti dan batasnya.
- **Belum terverifikasi:** klaim yang baru muncul dalam analisis AI atau belum bisa dicocokkan dengan sumber.

Analisis dari model lain adalah petunjuk untuk diperiksa, bukan bukti otomatis. Jika beberapa jawabannya bertentangan, catat kontradiksi dan jangan gabungkan angkanya menjadi satu jawaban pasti.

## Periksa perubahan visual pada resolusi waktu yang sesuai

1. Baca metadata video terlebih dahulu. Simpan durasi dan frame rate aktual; jangan menyalin angka waktu dari teks analisis tanpa mencocokkan media.
2. Buat sampel kasar untuk menemukan pergantian adegan, lalu periksa rapat hanya bagian yang ditanyakan. Contact sheet membantu navigasi; buka frame tunggal jika detailnya penting.
3. Interval 100–200 ms berguna untuk menemukan kandidat pose swap. Interval itu bukan bukti waktu cut yang tepat. Untuk mengklaim batas cut, periksa frame sumber sebelum, pada, dan sesudah perubahan dengan waktu yang selaras pada frame rate asli.
4. Pada `fps` 60, satu frame berjarak sekitar 16,67 ms; sampel tiap 100 ms melewatkan kira-kira lima frame di antara sampel. Sebut ketelitian yang dicapai dan jangan melaporkan milidetik lebih presisi dari bukti.
5. Caption yang berubah, kompresi, pan/zoom, atau perubahan cahaya bisa menghasilkan perbedaan piksel walau pose tokoh tetap. Bandingkan area relevan dan perhatikan batas crop sebelum menyebut sebuah gambar baru.

## Bedakan hitungan

Gunakan istilah terpisah agar jumlah tidak rancu:

- **Keadaan visual:** pose/komposisi berbeda yang terlihat pada hasil video.
- **Pemakaian timeline:** satu keadaan atau aset tampil dalam rentang waktu tertentu; reuse menghasilkan pemakaian baru, bukan file baru.
- **File sumber unik:** gambar/PNG berbeda yang benar-benar ada di project atau dapat diverifikasi dari sumbernya.
- **Layer:** elemen yang dapat dipindahkan terpisah dalam project, atau transparansi yang sudah diperiksa pada file gambar.

Video ekspor saja biasanya tidak dapat memastikan jumlah file sumber, alpha PNG, struktur layer, apakah dua tampilan mirip memakai file yang sama, atau apakah aset dibuat lewat I2V. Laporkan hal itu sebagai tidak diketahui kecuali project/source files atau keterangan langsung pengguna mendukungnya. Jangan menghitung visual state sebagai file PNG unik.

## Catat timeline dengan ledger

Jika pengguna meminta urutan dan reuse, pakai `plan/asset_timeline.csv` dari template project. Satu baris mencatat satu elemen visual selama rentang tampil; baris dengan `event_id` yang sama adalah elemen yang terlihat bersamaan. Gunakan kembali `source_asset_id` bila file yang sama dipakai ulang, dan isi `reuse_of` dengan event sebelumnya bila buktinya mendukung.

Jika sumber aset tidak tersedia, isi `visual_state_id`, biarkan `source_asset_id` dan `file` kosong atau `unknown`, lalu tandai bukti/keyakinan. Hitung file unik hanya dari `source_asset_id` yang benar-benar diketahui. Jangan mengubah dugaan reuse menjadi ID file pasti.

| Kolom | Isi |
|---|---|
| `event_id`, `shot_id` | Grup elemen bersamaan dan scene/shot terkait |
| `start_seconds`, `end_seconds` | Rentang tampil dalam detik; gunakan presisi sesuai frame yang diperiksa |
| `visual_state_id` | ID pose/komposisi yang terlihat, terpisah dari identitas file sumber |
| `source_asset_id`, `file` | ID dan nama file hanya jika diketahui |
| `element`, `layer_role` | Tokoh, latar, properti, teks, efek; peran seperti `full_frame`, `background`, atau `character` |
| `origin`, `reuse_of` | Asal dan hubungan reuse dengan pemakaian terdahulu |
| `evidence`, `confidence`, `notes` | Dasar klaim, tingkat keyakinan, dan batas/ketidakpastian |

## Format ringkasan analisis

Laporkan:

1. Metadata sumber dan bagian yang benar-benar diperiksa.
2. Tabel rentang waktu, visual yang terlihat, perubahan/cut, reuse, jenis bukti, dan keyakinan.
3. Jumlah keadaan visual yang teramati secara terpisah dari jumlah file sumber yang terverifikasi.
4. Hal yang belum dapat diketahui dari export saja.
5. Jika analisis AI lampiran digunakan, sebut klaim yang cocok, yang berkontradiksi, dan yang masih berupa hipotesis.

Jangan menjadikan pola pada satu referensi sebagai aturan umum untuk semua Shorts atau sebagai kuota aset pada video baru.
