# Cinematic China Drama AI Film Maker — THE AWAKENING SYSTEM Edition

Versi 2.0 — paket produksi untuk membuat drama China-style berbasis AI dengan kontinuitas karakter, cerita, visual, dan penyuntingan.

## Spesifikasi output wajib
- Rasio: **9:16 vertikal**
- Resolusi: **720 × 1280 (720p)**
- Format akhir: **MP4**
- Frame rate: **24 FPS**
- Bahasa dialog/narasi: Bahasa Indonesia natural
- Gaya: drama China modern, realistis, sinematik, emosional, dengan elemen sistem futuristik

## Isi paket
- `config/production_settings.json` — spesifikasi teknis dan aturan produksi.
- `prompts/master_director_prompt.md` — prompt utama untuk AI sutradara/penulis.
- `prompts/character_consistency_prompt.md` — pengunci identitas karakter.
- `prompts/cinematic_shot_prompts.md` — bahasa kamera dan shot.
- `prompts/scene_generation_prompt.md` — template prompt per adegan.
- `prompts/audio_and_dialogue_prompt.md` — dialog, ambience, musik, dan mixing.
- `examples/episode_01_sample.md` — contoh pemecahan adegan Episode 1.
- `templates/character_bible.md` — lembar identitas karakter.
- `templates/storyboard_template.md` — storyboard per shot.
- `templates/continuity_log.md` — catatan kontinuitas antar-shot/episode.
- `references/` — tiga referensi visual resmi proyek: Poster Karakter Sistem Kebangkitan, Poster Sinematik Sistem Kebangkitan, dan Poster Sinematik AI Film Maker. Tidak ada file Triptych Karakter Siswa di versi ini.

## Cara pakai
1. Unggah folder ini atau file prompt yang dibutuhkan ke AI/platform produksi video pilihan.
2. Mulai dari `master_director_prompt.md`, lalu berikan naskah/episode yang akan diproduksi.
3. Isi `character_bible.md` dan gunakan prompt konsistensi karakter pada setiap adegan.
4. Pecah cerita menjadi adegan dan shot menggunakan storyboard template.
5. Generate klip pendek per shot. Jangan meminta satu generasi AI menghasilkan seluruh film panjang sekaligus.
6. Periksa wajah, rambut, kostum, lokasi, arah gerak, properti, dan waktu sebelum menyambung klip.
7. Edit klip menjadi urutan final, tambahkan dialog/audio, lalu ekspor sesuai spesifikasi teknis.

## Catatan kompatibilitas
Paket ini berisi prompt dan dokumen produksi yang bisa dipakai lintas platform. Ini bukan plugin yang otomatis terpasang di semua AI video generator. Nama menu, batas durasi, resolusi, dan dukungan character reference berbeda di setiap platform; cek kemampuan platform yang digunakan sebelum produksi.

## Prinsip penting
- Jangan mengubah nama, usia, hubungan, atau desain karakter tanpa keputusan naskah.
- Jangan menambahkan kemampuan, kostum, atau properti yang tidak ada di character bible.
- Hindari teks acak pada layar. Teks UI sistem sebaiknya ditambahkan saat editing jika generator tidak mampu menghasilkan teks akurat.
- Aksi dibuat bergaya koreografi film yang aman dan non-grafis; fokus pada ekspresi, blocking, dan reaksi.
- Gunakan tiga gambar di `references/` sebagai acuan visual proyek; jangan membuat atau mengganti identitas karakter di luar karakter yang sudah ditetapkan.
- Simpan hasil terbaik sebagai master reference untuk shot berikutnya.
