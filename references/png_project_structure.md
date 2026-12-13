# Struktur Project Video Berbasis PNG

Gunakan struktur ini untuk project baru yang membuat atau menganimasikan gambar PNG 2D. Bentuk ini mengikuti pemisahan yang berguna antara template produksi, aset/audio, skrip QA, dan referensi analisis. Sesuaikan jika aplikasi pengguna sudah punya struktur project sendiri.

```text
nama-project/
├── README.md                 # brief, spesifikasi output, status, cara membuka project
├── plan/
│   ├── scenes.csv            # shotlist/timeline, aset, durasi, status
│   ├── asset_timeline.csv    # pemakaian aset per rentang; pisahkan ID visual dan file sumber
│   └── image_prompts.md      # panduan gaya, prompt dan versi hasil terpilih
├── assets/
│   ├── source/               # file input pengguna; jangan ditimpa
│   └── generated/
│       ├── characters/       # tokoh PNG dan pose dengan alpha bila dibutuhkan
│       ├── backgrounds/      # background/frame penuh PNG
│       ├── props/            # properti PNG terpisah
│       └── effects/          # efek 2D mandiri, jika dipakai
├── audio/
│   ├── voice/
│   ├── music/
│   └── sfx/
├── edit/                     # project native editor dan file komposisi 2D
├── qa/                       # preview, contact sheet, catatan pemeriksaan
└── exports/                  # ekspor final dan versi yang diminta
```

## Aturan folder

- Buat folder kategori saat dibutuhkan; struktur ini tidak mengharuskan semua folder diisi.
- `assets/source/` adalah salinan masukan untuk referensi. Hasil edit/generasi masuk folder lain.
- Bedakan PNG background penuh dari karakter/properti transparan. Jangan memaksa pemisahan jika hasilnya lebih buruk.
- Simpan nama file yang dibutuhkan project editor; bila harus mengganti nama, perbarui relasi di project.
- Simpan laporan QA hanya untuk pemeriksaan yang benar-benar dilakukan. Contact sheet adalah alat peninjauan, bukan bukti otomatis bahwa gambar sudah benar.
- Jika project editor yang ada mensyaratkan tata letak lain, ikuti struktur native-nya dan gunakan peta folder sederhana dalam README.

## Penamaan

Gunakan nama stabil yang mudah dirujuk dari shotlist. Contoh: `char-nara_ref_v01.png`, `char-nara_pose-sit_v02.png`, `s01_bg_v01.png`, `s04_prop-phone_v01.png`. ID `S01`, `S02` pada `scenes.csv` harus sama dengan rujukan di nama berkas atau kolom aset.

## Mengisi template

Salin folder [`../templates/shorts-png`](../templates/shorts-png) sebagai titik awal. Ganti brief contoh, isi shotlist, dan hapus kategori yang tidak dibutuhkan. Template tidak menyertakan gambar, audio, atau project editor palsu.
