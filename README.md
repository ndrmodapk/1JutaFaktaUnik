# NDR Fakta Unik Creator

Skill untuk membantu Gemini membuat naskah dan prompt visual dokumenter fakta unik satwa/alam untuk YouTube Shorts.

## Isi
- `SKILL.md` — instruksi utama skill.
- `references/visual-production-guide.md` — standar visual, audio, continuity, dan QC.
- `episodes/episode-01/episode-brief.md` — konsep Episode 1 dan identitas subjek.
- `episodes/episode-01/script-and-prompts.md` — naskah 90 detik dan prompt 9 adegan.

## Cara menggunakan di Gemini
1. Unggah repository/ZIP ini ke tempat yang mendukung Agent Skills atau berikan isi `SKILL.md` sebagai instruksi utama.
2. Sertakan folder `references` dan `episodes` agar Gemini dapat membaca detail proyek.
3. Minta Gemini membuka `episodes/episode-01/episode-brief.md` dan `script-and-prompts.md`.
4. Minta Gemini menghasilkan klip satu per satu, bukan semua sekaligus.
5. Periksa setiap klip sebelum lanjut ke adegan berikutnya.

## Instruksi awal yang bisa ditempel
"Baca SKILL.md dan semua referensi Episode 1. Kita sedang membuat dokumenter NDR Fakta Unik tentang cumi-cumi karang *Sepioteuthis lessoniana*. Ikuti visual bible secara ketat. Buat klip adegan 1 terlebih dahulu, vertikal 9:16, 10 detik, fotorealistis bergaya dokumenter, tanpa musik dan tanpa teks. Jangan mengganti spesies. Setelah selesai, jelaskan hasil dan tunggu persetujuan saya sebelum membuat adegan berikutnya."

## Catatan
Skill ini memberi arahan dan prompt. Skill tidak menjamin Gemini dapat menghasilkan durasi, kualitas, audio, atau konsistensi tertentu; kemampuan bergantung pada model dan fitur yang tersedia.
