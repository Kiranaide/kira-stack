---
title: Blueprint COPY.md proyek dan mode mandiri
category: references
---

# Blueprint COPY.md proyek dan mode mandiri

`kira-bahasa-guide` bekerja mulus dalam dua mode: **mode mandiri tanpa konfigurasi** saat proyek tidak punya berkas `COPY.md`, dan **mode kontrak proyek** saat berkas `COPY.md` tersedia di akar repositori atau saat pengguna meminta membuatnya.

## Mode 1: Operasi mandiri tanpa `COPY.md`

Jangan pernah memblokir pekerjaan, mengeluh, atau otomatis membuat berkas `COPY.md` yang tidak diminta:

1. Cek instruksi pengguna terlebih dahulu. Jika pengguna menyebut register (`Akrab-lugas`, `Formal-hangat`, `Kritis`), sapaan (`kamu` atau `Anda`), atau istilah tertentu, langsung ikuti.
2. Jika mengedit produk yang sudah berjalan, periksa copy yang sudah ada agar sapaan dan istilah tetap konsisten, sambil tetap menegakkan aturan bahasa polos, EYD V, inklusivitas, dan RASA.
3. Jika belum ada petunjuk register, gunakan aturan bawaan berdasarkan konteks domain:
   - `Akrab-lugas` (`kamu`): aplikasi konsumen, edukasi, panduan harian, onboarding ringan.
   - `Formal-hangat` (`Anda`): fintech, perbankan, kesehatan, hukum, B2B, dan layanan publik atau pemerintahan.
   - `Kritis / sensitif`: alur gagal transaksi, kehilangan data atau akun, kesehatan mental, kondisi darurat (berlaku di atas register apa pun — tanpa basa-basi ceria atau tanda seru).

## Mode 2: Membaca atau membuat `COPY.md` proyek

Jika berkas `COPY.md` ada di akar proyek, perlakukan sebagai kontrak bahasa yang mengikat. Jika pengguna meminta membuat atau menyimpan panduan bahasa proyek, tulis `COPY.md` di akar repositori (dan sarankan satu baris penunjuk di `AGENTS.md` atau `CLAUDE.md`: `Sebelum menulis atau mengubah teks Bahasa Indonesia, baca COPY.md.`) dengan enam bagian ringkas berikut:

1. **Identitas suara dan register:** Register utama (`Akrab-lugas` atau `Formal-hangat`), sapaan pengguna (`kamu` atau `Anda`), sebutan tim/produk (`kami` atau nama produk), serta aturan saat masuk mode `Kritis / sensitif`.
2. **Konteks produk dan audiens:** Satu paragraf singkat yang menjelaskan siapa penggunanya, situasi pemakaian utama (misalnya saat terburu-buru di ponsel, membaca laporan kerja, atau mengurus layanan publik), dan tingkat literasi digital yang diasumsikan.
3. **Kebijakan kata serapan:** Pilihan lapis serapan proyek (Hibrida pragmatis, KBBI VI / PASTI ketat, atau khusus domain) beserta keputusan eksplisit untuk istilah yang sering diperdebatkan (misalnya `email` vs `surel`, `AI` vs `kecerdasan buatan`, `dashboard` vs `dasbor`).
4. **Glosarium produk (kata benda dan kata kerja kanonik):** Daftar istilah fitur dan pasangan aksi-hasil yang dikunci agar seragam di seluruh layar (misalnya tombol `Terbitkan` -> status `Diterbitkan`, istilah `Ruang kerja` bukan `Workspace`).
5. **Aturan penulisan khusus proyek:** Pengecualian sadar atau keputusan gaya yang sudah disetujui pengguna, ditulis ringkas beserta alasan singkatnya (`Alasan`) dan tanggal agar agen berikutnya tidak mengulang kesalahan yang sama.
6. **Daftar larangan keras (`Jangan pernah`):** Kata, nada, atau pola yang dilarang khusus untuk merek/produk ini di samping daftar hitam AI-slop universal `kira-bahasa-guide`.

## Aturan memperbarui `COPY.md` dari koreksi pengguna

- Catat hanya keputusan yang benar-benar dinyatakan, disunting, atau disetujui pengguna. Jangan mengarang alasan yang belum dikonfirmasi; tandai usulan baru sebagai `usulan` dan konfirmasi dulu sebelum menyimpan.
- Tulis aturan secara deterministik (`selalu`, `jangan`, contoh kata persis) alih-alih imbauan samar (`usahakan`, `sebaiknya terasa modern`).

## Tabel Pelanggaran -> Perbaikan

| Pelanggaran | Perbaikan |
| --- | --- |
| Agen menolak menulis copy atau memaksa membuat `COPY.md` padahal proyek belum memilikinya | Langsung bekerja dalam mode mandiri menggunakan petunjuk prompt, copy proyek yang ada, atau register bawaan domain |
| `COPY.md` ada di akar proyek, tapi agen tetap memakai `kamu` padahal kontrak mengunci `Anda` | Baca `COPY.md` di Langkah 1 alur kerja dan ikuti sapaan serta glosarium yang dikunci |
| Aturan di `COPY.md` ditulis samar seperti `Buat copy terasa ramah dan kekinian` | Ubah menjadi aturan konkret: register `Akrab-lugas`, sapaan `kamu`, tanpa slang berlebihan, kalimat maksimal 20 kata |
