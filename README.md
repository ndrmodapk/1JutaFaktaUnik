# Cinematic China Drama AI Film Maker — THE AWAKENING SYSTEM Edition

Versi 5 — paket produksi 9:16 480p 30 FPS dengan protokol konsistensi karakter dan anti-glitch yang diperketat.

## Spesifikasi output wajib
- Rasio: **9:16 vertikal**
- Resolusi: **480 × 854 (480p)**
- Format akhir: **MP4**
- Frame rate: **30 FPS**
- Bahasa dialog/narasi: Bahasa Indonesia natural
- Gaya: drama China modern, realistis, sinematik

## Isi paket
- `config/production_settings.json` — spesifikasi teknis dan aturan produksi.
- `prompts/master_director_prompt.md` — prompt utama sutradara.
- `prompts/character_consistency_prompt.md` — hard identity lock dan anti-duplikasi.
- `prompts/scene_generation_prompt.md` — template shot anti-glitch.
- `prompts/cinematic_shot_prompts.md` — bahasa kamera dan shot.
- `prompts/audio_and_dialogue_prompt.md` — dialog dan audio.
- `templates/character_bible.md` — identitas karakter dan wardrobe sheet.
- `templates/continuity_log.md` — pemeriksaan kontinuitas dan catatan pergantian kostum.
- `templates/storyboard_template.md` — storyboard.
- `references/` — referensi visual resmi proyek.

## Cara pakai
1. Mulai dari naskah asli dan character bible; jangan mengubah cerita atau identitas tokoh.
2. Isi identity registry dan wardrobe sheet untuk scene yang sedang diproduksi.
3. Tentukan cast yang boleh terlihat, jumlahnya, blocking, dan referensi yang benar pada setiap shot.
4. Gunakan prompt konsistensi karakter dan template anti-glitch untuk setiap shot.
5. Generate satu aksi utama per shot; prioritaskan satu karakter per close-up dan maksimal dua tokoh saat memungkinkan.
6. Bandingkan setiap hasil dengan referensi identitas, wardrobe sheet, dan frame shot sebelumnya.
7. Beri status PASS atau REJECT. Jangan gunakan shot yang memiliki duplikasi, pertukaran wajah, perubahan kostum/aksesori tanpa alasan, flicker, atau deformasi.
8. Susun hanya shot PASS, lalu ekspor sesuai spesifikasi.

## Penting
Prompt, reference image, dan continuity log dapat mengurangi kesalahan tetapi tidak menjamin generator bebas glitch. Hasil tetap harus diperiksa; regenerate atau edit shot yang gagal. Paket ini adalah kumpulan dokumen/prompt lintas platform, bukan plugin otomatis.
