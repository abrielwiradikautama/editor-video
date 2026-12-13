# Template Project Shorts PNG

Salin folder ini untuk project baru berbasis gambar PNG 2D. Isi brief dan spesifikasi dari pengguna sebelum menetapkan format. Hapus kategori yang tidak dipakai. Template tidak berisi gambar, audio, caption, atau project editor contoh.

## Isi

- `project.json`: metadata project dan lokasi folder.
- `plan/scenes.csv`: shotlist dan pencatatan aset.
- `plan/asset_timeline.csv`: pemakaian elemen visual per rentang waktu; bedakan ID visual dari ID file sumber dan tandai reuse.
- `plan/image_prompts.md`: panduan gaya serta prompt dan versi aset terpilih.
- `assets/`: sumber asli dan PNG yang disiapkan/dibuat.
- `audio/`: voice, musik, dan SFX jika ada.
- `edit/`: project editor atau komposisi 2D.
- `qa/`: preview/contact sheet dan catatan pemeriksaan.
- `exports/`: hasil yang diminta.

Jangan menaruh aset hasil generasi ke `assets/source/`; simpan di `assets/generated/`. Jangan menandai hasil sebagai transparan atau final sebelum memeriksanya.
