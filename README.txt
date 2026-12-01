NOCTAVIA Writing Studio · Fasa 1

Kandungan:
- index.html: halaman aplikasi
- styles.css: reka bentuk dan editor manuskrip
- app.js: fungsi Admin Studio dan editor
- README.txt: nota ini

Ciri:
- Editor manuskrip gaya Word dengan halaman kertas ivory
- Bold, italic, underline, heading, paragraph, senarai dan alignment
- Word count dan character count
- Buka, tambah dan edit bab sedia ada
- Autosave ke Supabase selepas 1.2 saat tanpa perubahan
- Backup pemulihan localStorage untuk bab yang sudah mempunyai ID
- Export bab sebagai HTML

Nota penting:
- Dibina daripada salinan index.html dalam Library, bukan disahkan sebagai versi GitHub Pages terkini.
- URL Supabase dan publishable key sedia ada dikekalkan.
- Jangan sekali-kali letak service_role/secret key dalam kod browser.
- Jadual chapters dan polisi RLS admin perlu wujud dan membenarkan INSERT/UPDATE.
- Kandungan disimpan dalam medan chapters.content sedia ada. Tiada jadual lama dipadam.
- localStorage hanya boleh dipulihkan pada browser/peranti yang sama. Export HTML ialah backup manual.
- Belum diuji pada deployment GitHub Pages atau pangkalan data live.
- Buat salinan versi laman semasa sebelum menggantikan fail di GitHub.
