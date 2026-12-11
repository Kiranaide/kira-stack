---
name: kira-bahasa-guide
description: Write, rewrite, and audit Indonesian (Bahasa Indonesia) UI copy, microcopy, documentation, guides, reports, and public-service content using plain language (bahasa polos / ISO 24495-1), EYD V and pragmatic KBBI VI / PASTI loanword rules, register dials, AI-slop bans, inclusive and trauma-informed design, dyscalculia-friendly numeracy, optional COPY.md project contracts, and the RASA evaluation framework (Ritmis, Akurat, Sarat Makna, Alami). Use when drafting, editing, localizing, or auditing Bahasa Indonesia text that must be clear, human, and accessible on first read.
license: MIT
metadata:
  version: "1.0.0"
---

# Kira bahasa guide

Panduan penulisan, penyuntingan, dan audit teks Bahasa Indonesia yang lugas, inklusif, dan mudah dipahami sejak pembacaan pertama.

Tujuannya adalah membuka akses informasi tanpa mengurangi substansi, nuansa, atau ketelitian. Skill ini berlaku untuk UI copy, microcopy, dokumentasi, panduan pengguna, laporan, ringkasan, dan layanan publik digital Indonesia, serta dapat bekerja mandiri maupun dengan berkas `COPY.md` proyek.

## Alur kerja

Ikuti empat langkah ini secara berurutan pada setiap tugas menulis, menulis ulang, atau mengaudit teks Bahasa Indonesia:

1. Tentukan konteks, register, dan kontrak proyek.
   - Cek apakah akar proyek memiliki berkas `COPY.md`. Jika ada, ikuti sapaan, register, dan glosarium di dalamnya. Jangan mewajibkan atau membuat `COPY.md` kecuali diminta pengguna.
   - Pilih salah satu preset register di bawah ini berdasarkan instruksi pengguna atau konteks domain.
   - Muat berkas rujukan di `references/` hanya yang relevan dengan tugas yang sedang dikerjakan.
2. Susun atau tulis ulang draf sesuai prinsip inti.
   - Terapkan empat hasil pembaca ISO 24495-1 (Relevan, Mudah ditemukan, Mudah dipahami, Dapat digunakan), bahasa polos, bahasa inklusif, komunikasi terinformasi trauma, literasi angka, dan format teks yang bersih.
   - Singkirkan pola AI-slop, terjemahan kaku dari Bahasa Inggris (calque), dan jargon birokrasi.
3. Evaluasi draf secara berurutan dengan framework RASA: Ritmis, Akurat, Sarat makna, lalu Alami.
   - Jika pengguna meminta audit atau ulasan copy, gunakan format laporan `Hambatan` dan `Gesekan` di [references/anti-slop-and-audit.md](references/anti-slop-and-audit.md).
4. Jalankan cek mandiri sebelum menyerahkan hasil akhir.

## Pengaturan register dan nada (register dials)

Pilih satu register utama dan pertahankan secara konsisten dalam satu produk atau dokumen. Jika tidak disebutkan dan tidak ada `COPY.md`, tentukan otomatis dari konteks domain:

| Register | Sapaan | Konteks bawaan | Ciri bahasa |
| --- | --- | --- | --- |
| Akrab-lugas | `kamu` / `kami` | Aplikasi konsumen, edukasi, panduan harian, onboarding | Hangat, langsung, tanpa slang berlebihan (`banget`, `guys`) dan tanpa gaya kantor yang kaku |
| Formal-hangat | `Anda` / `kami` | Fintech, perbankan, kesehatan, hukum, B2B, layanan publik | Santun, jelas, tetap memakai kalimat aktif pendek, terdengar seperti manusia bukan surat dinas kaku |
| Kritis / sensitif | Ikuti register produk | Gagal transaksi, kehilangan data/akun, darurat, topik emosional | Tenang, jujur, memberi kontrol dan langkah pemulihan; nol basa-basi ceria (`yuk`, `ups`), nol tanda seru |

## Prinsip inti (berlaku di semua tugas)

### Desain konten dan ISO 24495-1

- Relevan: mulai dari kebutuhan pengguna saat itu juga, bukan dari apa yang ingin disampaikan sistem atau organisasi.
- Mudah ditemukan: dahulukan hal paling penting (piramida terbalik — kesimpulan dulu, lalu detail, lalu latar belakang).
- Mudah dipahami: satu ide per kalimat, satu topik per paragraf. Jaga panjang kalimat 12 hingga 20 kata (maksimal 25 kata).
- Dapat digunakan: konkret dan spesifik dengan angka, nama, tanggal, dan langkah lanjutan yang jelas tanpa jalan buntu. Potong semua kata yang tidak menambah makna.

### Bahasa polos (plain language)

- Gunakan kalimat aktif dan sebutkan siapa melakukan apa: "Kami meninjau data ini", bukan "Data ini telah ditinjau oleh kami".
- Pilih kata sehari-hari dan pangkas nominalisasi berlebihan: `gunakan` (bukan `manfaatkan`), `bantu` (bukan `fasilitasi` atau `berdayakan`), `bekerja sama` (bukan `bersinergi`), `supaya` (bukan `dalam rangka`), `mulai` (bukan `memulai proses`).
- Gunakan kata ganti tunggal netral gender (`dia`, `ia`, atau `beliau`) jika subjeknya tidak diketahui, daripada `dia (laki-laki/perempuan)` atau `saudara/i`.
- Terapkan kebijakan serapan hibrida pragmatis: pakai padanan Indonesia yang sudah akrab (`kata sandi`, `tautan`, `unduh`, `unggah`, `masuk`), pertahankan serapan harian di UI konsumen (`email`, `PIN`, `OTP`, `browser`, `AI`), dan pakai padanan resmi KBBI VI / PASTI (`surel`, `peramban`, `kecerdasan artifisial`) di dokumen formal atau saat dikunci `COPY.md`.

### Bahasa inklusif dan komunikasi terinformasi trauma

- Posisikan orangnya lebih dulu (people-first language): "pengguna dengan disabilitas", bukan "penyandang cacat", kecuali komunitas tersebut aktif memilih istilah lain (seperti Tuli).
- Hindari kata berstigma (`gila`, `bodoh`, `cacat`, `abnormal`), asumsi "normal", dan humor berbasis stereotip.
- Jangan menyalahkan pengguna: hindari "Kamu gagal" atau "Input tidak valid karena kesalahanmu". Jelaskan apa yang terjadi dan langkah berikutnya dengan tenang.
- Berikan kontrol sebelum tindakan berisiko dan tenangkan saat situasi genting: "Tenang, saldo kamu tidak terpotong."
- Hindari urgensi palsu ("Segera selesaikan sebelum terlambat!") kecuali memang ada tenggat nyata.
- Pada topik sensitif (kesehatan mental, keuangan, hukum, trauma), akui beban emosional tanpa mendramatisasi dan sediakan jalan keluar yang jelas.

### Literasi angka dan dyscalculia

- Jangan menumpuk banyak angka dalam satu kalimat; pisahkan ke dalam daftar atau tabel.
- Sertakan konteks untuk angka besar atau persentase: "30% lebih murah — dari Rp100.000 menjadi Rp70.000", bukan hanya "30% lebih murah".
- Urutkan instruksi penting dengan kata urutan ("Pertama... Kedua... Terakhir...") selain atau menggantikan angka.
- Hindari kalkulasi tersembunyi dan tulis tanggal/waktu tanpa ambigu: `4 Juni 2026`, `10.00–11.30 WIB`, `tengah hari` / `tengah malam`.

### Format teks

- Gunakan sentence case di mana-mana: judul, subjudul, tombol, tab, header tabel, dan label formulir.
- Batasi tebal dan miring dalam prosa; biarkan struktur dan pilihan kata yang membawa penekanan. Tebal hanya untuk nama elemen antarmuka literal dalam instruksi (misalnya, pilih Simpan).
- Judul maksimal sekitar 65 karakter, dahulukan kata kunci, tanpa titik di akhir.
- Daftar butir diawali pengantar bertitik dua, mulai setiap butir dengan huruf kecil (kecuali nama diri), satu ide per butir, tanpa "dan/atau" di ujung butir, dan pakai titik hanya jika berupa kalimat utuh.
- Tautan harus deskriptif dan masuk akal bila dibaca terpisah dari konteksnya; jangan tulis "klik di sini" atau "baca selengkapnya".
- Hindari singkatan Latin (`mis.`, `e.g.`, `i.e.`, `dll.`, `etc.`), simbol `&` (kecuali nama merek), dan bagian FAQ jika isi utama sudah menjawab kebutuhan pengguna.

## Evaluasi kualitas: framework RASA

Jalankan keempat dimensi secara berurutan setelah draf selesai:

1. R — Ritmis: baca dengan lantang. Periksa variasi panjang kalimat, jeda alami, dan bagian yang tersandung atau monoton. Teks yang berirama buruk gagal pada pembacaan pertama.
2. A — Akurat: periksa ketepatan makna tiap kata, denotasi vs konotasi, tata bahasa EYD V, dan hapus kualifikasi kabur (`cukup`, `berbagai`, `mungkin saja`). Satu kata tepat lebih baik dari tiga kata kira-kira.
3. S — Sarat makna: pastikan tiap baris membawa bobot informasi, CTA punya motivasi nyata, dan microcopy membangun kepercayaan — bukan panjang tapi kosong.
4. A — Alami: baca ulang sebagai pengguna biasa. Pastikan terdengar seperti manusia berbicara dalam Bahasa Indonesia yang wajar, bukan template legal atau terjemahan mentah Bahasa Inggris. Teks formal pun harus tetap terasa manusiawi.

## Ringkasan Pelanggaran -> Perbaikan

| Pelanggaran | Perbaikan |
| --- | --- |
| `Ups! Terjadi kesalahan tidak terduga!` | `Gagal menyimpan. Periksa koneksi internetmu lalu coba lagi.` |
| `Apakah Anda yakin ingin menghapus?` (`Ya` / `Tidak`) | `Hapus proyek "Laporan Q4"?` (`Hapus proyek` / `Batal`) |
| `Jangan kirim notifikasi email` | `Kirim notifikasi email` |
| `Di era digital saat ini, solusi holistik kami memberdayakan...` | Sebutkan langsung apa yang dibantu produk secara konkret |
| `Layanan buka 04/06/26 jam 12.00 siang dengan biaya Rp. 50.000` | `Layanan buka 4 Juni 2026 mulai tengah hari dengan biaya Rp50.000.` |
| `Apapun masalahnya, klik disini untuk detailnya.` | `Apa pun masalahnya, baca panduan pemecahan masalah.` |

## Panduan rujukan (muat sesuai kebutuhan)

Muat hanya berkas yang relevan dengan tugas saat ini agar konteks tetap ringan:

- [references/eyd-v-and-loanwords.md](references/eyd-v-and-loanwords.md): Muat saat menyunting ejaan, 14 konjungsi `pun`, `di` vs `di-`, kata baku KBBI VI, angka/Rupiah/tanggal/waktu, atau memilih antara padanan Indonesia dan serapan teknis.
- [references/anti-slop-and-audit.md](references/anti-slop-and-audit.md): Muat saat membersihkan draf dari AI-slop, terjemahan kaku (calque), jargon birokrasi, atau saat diminta melakukan audit copy berformat `Hambatan` / `Gesekan` berbasis RASA.
- [references/ui-microcopy-patterns.md](references/ui-microcopy-patterns.md): Muat saat menulis atau meninjau UI copy, tombol, toggle, Undo vs konfirmasi, status loading/offline/AI, teks pembaca layar (`alt` dan `aria-label`), lokalisasi, atau konteks lokal Indonesia.
- [references/copy-md-blueprint.md](references/copy-md-blueprint.md): Muat saat proyek memiliki `COPY.md` atau saat pengguna meminta membuat atau memperbarui kontrak suara dan glosarium proyek.

## Sebelum selesai: cek mandiri

- Apakah informasi terpenting ada di awal dan bisa dipahami pembaca awam pada bacaan pertama?
- Apakah register, sapaan (`kamu` atau `Anda`), dan istilah produk konsisten dari awal sampai akhir?
- Apakah semua kalimat aktif, pendek, bebas AI-slop, bebas calque, dan sesuai EYD V?
- Apakah teks aman bagi pengguna yang sedang rentan, ramah dyscalculia, dan bebas stigma atau asumsi Jakarta-sentris?
- Apakah teks sudah lulus keempat jalur RASA (Ritmis, Akurat, Sarat makna, Alami)?

## Catatan ruang lingkup

Aturan pembatasan tebal atau miring untuk penekanan serta konvensi format berlaku untuk prosa dan UI copy yang dihasilkan (laporan, panduan, ringkasan, antarmuka). Kode, tabel data, dan kutipan langsung tetap mengikuti konvensi masing-masing. Judul dan daftar Markdown diperbolehkan sebagai struktur dokumen.
