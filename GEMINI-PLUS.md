# Instruksi Khusus Gemini Plus

Gemini Plus jangan langsung disuruh membuat 90 detik sekaligus. Kerjakan satu adegan 10 detik setiap generate, berurutan Adegan 1 sampai 9.

## Cara pakai
1. Upload file `MULAI-DI-GEMINI-PLUS.txt` atau salin isinya ke chat Gemini Plus.
2. Upload gambar referensi adegan yang sedang dibuat dari folder `references/`.
3. Salin prompt adegan yang sama dari folder `prompts/`.
4. Generate satu video vertikal 9:16, 10 detik.
5. Cek hasil: cumi-cumi konsisten, semua bergerak natural, narasi persis, voice pria Indonesia, tanpa subtitle/logo/watermark.
6. Kalau lolos, lanjut adegan berikutnya. Kalau gagal, ulangi adegan yang sama, jangan lompat.
7. Setelah 9 klip lolos, gabungkan berurutan menjadi 90 detik di editor.
8. Tambahkan panel PNG dari folder `panel/` di bawah video.
9. Tambahkan subtitle ASS dari folder `subtitle/` agar kata muncul mengikuti voice.

## Larangan untuk Gemini Plus
- Jangan mengubah naskah, urutan adegan, atau fakta.
- Jangan mengganti cumi-cumi menjadi gurita.
- Jangan membuat slideshow/gambar diam.
- Jangan menampilkan subtitle, panel, logo, atau watermark di video mentah.
- Jangan mengganti voice pria di tengah episode.
- Fakta utama: cumi-cumi karang Sepioteuthis lessoniana punya 3 jantung.
