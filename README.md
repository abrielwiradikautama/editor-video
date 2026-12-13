# editor-video

Skill untuk membuat dan menyunting video dengan fokus pada editing footage, gambar PNG 2D, animasi pose, komposisi, audio, dan ekspor.

## Mulai

- Instruksi utama: [`SKILL.md`](SKILL.md)
- Video baru berbasis aset gambar: [`references/png_asset_creation.md`](references/png_asset_creation.md)
- Tata folder project: [`references/png_project_structure.md`](references/png_project_structure.md)
- PNG pose yang sudah tersedia: [`references/png_pose_animation.md`](references/png_pose_animation.md)
- Alur edit footage/project: [`references/video_editing_workflow.md`](references/video_editing_workflow.md)
- Analisis frame, timing, pose swap, dan jumlah aset referensi: [`references/video_reference_forensics.md`](references/video_reference_forensics.md)
- Pola Shorts dari referensi pengguna: [`references/shorts_visual_patterns.md`](references/shorts_visual_patterns.md)
- Pola dari empat file video langsung: [`references/user_video_reference_patterns.md`](references/user_video_reference_patterns.md)

## Fokus visual

Gambar adegan dibuat sebagai file PNG raster 2D. Gaya boleh realistis/fotografis atau ilustratif sesuai brief. Tokoh, latar, properti, dan efek bisa disimpan terpisah bila perlu, lalu dianimasikan dengan cut, pergantian pose, pan/zoom, dan parallax 2D. Skill ini tidak membangun model atau render scene 3D.

Template awal project ada di [`templates/shorts-png/`](templates/shorts-png/). Folder kerja mengikuti pemisahan plan, assets, audio, edit, QA, exports, dan references. Gunakan `plan/asset_timeline.csv` untuk membedakan keadaan visual yang tampil dari file unik dan pemakaian ulang. Folder `references/` pada repo ini berisi panduan; materi referensi pribadi sebaiknya disimpan di project pengguna dengan asal-usul yang jelas.

## Referensi struktur

Pembagian antara template, audio, skrip QA, dan bahan analisis mengacu pada struktur [mromidev/claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts). Repo tersebut menggunakan Three.js dan Remotion untuk lingkungan 3D; bagian tersebut sengaja tidak dibawa ke workflow ini. Gambar dan frame referensi dari repo itu tidak disalin.
