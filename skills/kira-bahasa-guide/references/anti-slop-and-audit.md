---
title: Daftar hitam AI-slop, kamus jargon, dan format audit RASA
category: references
---

# Daftar hitam AI-slop, kamus jargon, dan format audit RASA

Muat berkas ini saat menulis ulang draf yang terasa kaku atau seperti hasil AI, saat memangkas jargon birokrasi, atau saat diminta mengaudit dan menilai copy Bahasa Indonesia.

## 1. Daftar hitam AI-slop dan terjemahan kaku (calque)

Model bahasa sering mengulang pola kalimat tertentu dalam Bahasa Indonesia yang langsung terasa palsu dan menurunkan kepercayaan pembaca. Potong dan ganti pola berikut:

### Frasa pembuka dan pengisi AI-slop

- `Di era digital saat ini...` / `Dalam dunia yang terus berkembang...` -> langsung masuk ke inti masalah atau manfaat.
- `Tidak hanya X, tetapi juga Y` / `Bukan sekadar X, melainkan Y` -> sebutkan kedua hal secara lugas tanpa drama buatan.
- `Mari kita jelajahi...` / `Mari kita kupas tuntas...` -> langsung jelaskan topiknya.
- `Menghadirkan solusi yang komprehensif dan holistik` -> sebutkan apa yang dilakukan produk secara konkret.
- `Memberdayakan pengguna untuk...` -> ganti dengan `Membantu kamu...`.
- `Secara signifikan meningkatkan...` -> sebutkan angka atau perubahan nyatanya.
- `Sangat penting untuk dicatat bahwa...` -> hapus pembukanya, langsung tulis faktanya.
- `Dengan demikian, dapat disimpulkan bahwa...` -> tulis langsung kesimpulannya.

### Terjemahan langsung dari Inggris (calque) dan pleonasme

- `Berhasil disimpan dengan sukses` -> `Perubahan disimpan.`
- `Telah terjadi kesalahan sistem yang tidak terduga` -> `Pengiriman gagal. Periksa koneksi internetmu lalu coba lagi.`
- `Apakah Anda yakin ingin menyimpan perubahan yang telah dilakukan?` -> `Simpan perubahan?`
- `Klik tombol di bawah ini untuk memulai perjalanan Anda` -> `Pilih Buat akun untuk mulai.`
- `Perubahan kata sandi dapat dilakukan kapan saja oleh kamu` -> `Kamu bisa mengubah kata sandi kapan saja.`
- `Pastikan bahwa semua kolom yang bersifat wajib telah diisi terlebih dahulu` -> `Isi semua kolom yang wajib diisi.`
- `Silakan untuk mengisi...` -> `Isi...` atau `Silakan isi...` (jangan gabungkan `silakan` dengan `untuk`).
- `Dimana` sebagai kata penghubung terjemahan `where` -> gunakan `tempat`, `yang`, atau pecah kalimatnya.

## 2. Kamus pengganti jargon birokrasi dan bahasa kantor

| Hindari (jargon / kaku) | Gunakan (sehari-hari) |
| --- | --- |
| manfaatkan, optimalkan (non-teknis) | gunakan |
| fasilitasi, berdayakan | bantu |
| berkolaborasi, bersinergi | bekerja sama |
| hadirkan, deliver | buat, sediakan |
| terkait hal tersebut, berkenaan dengan | soal, tentang |
| dalam rangka, guna | supaya, agar, untuk |
| memulai proses | mulai |
| menyelesaikan tahapan | selesai |
| tangani, combat | atasi, perbaiki |
| berdampak pada | memengaruhi (atau jelaskan akibat konkretnya) |
| melakukan pembayaran / pengajuan | membayar / mengajukan |
| melaksanakan verifikasi | memverifikasi |
| sebagaimana dimaksud di atas | seperti yang dijelaskan sebelumnya |
| ke depannya, berbagai macam | sebutkan waktu dan jenis yang spesifik |

Hindari klise korporat dan teknologi kecuali merujuk ke istilah teknis yang nyata: `ekosistem`, `hub`, `portal`, `robust`, `highlight`, `leverage`, `deep dive`, `sinergi`, `akselerasi`, `transformasi digital`.

Gunakan partikel `-lah` dan `-kah` secara hemat hanya bila terasa alami saat diucapkan.

## 3. Tabel Pelanggaran -> Perbaikan

| Pelanggaran | Perbaikan |
| --- | --- |
| `Error 404: User not found.` | `Email ini belum terdaftar. Coba email lain atau daftar dulu.` |
| `Ups! Terjadi kesalahan yang tidak terduga!` | `Gagal menyimpan perubahan. Periksa koneksi internetmu lalu coba lagi.` |
| `Kamu gagal mengisi formulir dengan benar.` | `Periksa kembali nomor telepon yang kamu masukkan.` |
| `Apakah Anda yakin ingin menghapus data ini?` dengan tombol `Ya` / `Tidak` | `Hapus proyek "Laporan Q4"? Semua berkas di dalamnya akan hilang permanen.` dengan tombol `Hapus proyek` / `Batal` |
| `Jangan kirim notifikasi email` (label sakelar negatif) | `Kirim notifikasi email` (label status AKTIF) |
| `Segera selesaikan sekarang sebelum terlambat!` (urgensi palsu) | `Pendaftaran ditutup 12 Juni 2026 pukul 17.00 WIB.` |
| `Diskon 30% lebih hemat!` (persentase tanpa konteks) | `Hemat 30% — dari Rp100.000 menjadi Rp70.000.` |
| `Lihat informasi selengkapnya di sini.` (tautan tidak deskriptif) | `Baca panduan syarat pengajuan kartu.` |
| `Layanan berlaku 04/06/26 - 08/06/26 jam 12.00 siang.` | `Layanan berlaku 4 sampai 8 Juni 2026 mulai tengah hari.` |
| `Penyandang cacat dapat memanfaatkan fasilitas ini.` | `Pengguna dengan disabilitas bisa menggunakan layanan ini.` |
| `Berhasil melakukan penyimpanan data dengan sukses.` | `Data disimpan.` |
| `Di era digital saat ini, platform kami hadir sebagai solusi holistik.` | `Aplikasi ini membantu kamu mencatat pemasukan dan pengeluaran harian.` |

## 4. Format audit copy RASA (khusus saat diminta meninjau atau mengaudit)

Gunakan format ini hanya ketika pengguna meminta audit, ulasan, atau review atas teks yang sudah ada (bukan saat menulis draf normal):

### Tingkat keparahan

- `Hambatan` (Barrier): menghalangi pemahaman pada bacaan pertama, menyalahkan pengguna, tidak aman secara emosional, salah angka/tanggal yang bisa merugikan, atau memblokir pengguna pembaca layar. Wajib diperbaiki sebelum rilis.
- `Gesekan` (Friction): masih bisa dipahami, tapi terasa kaku, bertele-tele, berirama berat, atau tidak konsisten secara EYD dan register. Sebaiknya diperbaiki agar kualitas teks naik.

### Tag dimensi audit

Cantumkan satu atau lebih tag yang tepat di setiap temuan:
- `R` (Ritmis), `A-Akurat` (Akurat), `S` (Sarat makna), `A-Alami` (Alami)
- `EYD` (ejaan, tanda baca, angka, serapan)
- `Inklusif` (stigma, bias, konteks daerah)
- `Trauma` (menyalahkan, urgensi palsu, kurang kontrol)
- `Angka` (beban kognitif atau dyscalculia)

### Format baris temuan

Untuk setiap bagian yang bermasalah, tampilkan ringkas dalam format tabel atau daftar:

| Tingkat | Tag | Teks asli | Masalah | Saran perbaikan |
| --- | --- | --- | --- | --- |
| `Hambatan` | `Trauma`, `A-Alami` | `Kamu gagal login! Input tidak valid.` | Menyalahkan pengguna, memakai tanda seru, dan tidak memberi jalan keluar. | `Email atau kata sandi belum sesuai. Periksa lagi atau atur ulang kata sandi.` |
| `Gesekan` | `R`, `EYD` | `Klik disini untuk informasi lebih lanjut.` | `di sini` harus dipisah dan tautan tidak menjelaskan tujuan. | `Baca syarat lengkap pendaftaran.` |

Akhiri audit dengan ringkasan singkat jumlah temuan `Hambatan` dan `Gesekan`, serta versi revisi utuh yang sudah siap pakai.
