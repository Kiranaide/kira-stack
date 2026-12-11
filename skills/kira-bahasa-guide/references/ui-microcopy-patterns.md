---
title: Pola UI microcopy, aksesibilitas pembaca layar, dan konteks Indonesia
category: references
---

# Pola UI microcopy, aksesibilitas pembaca layar, dan konteks Indonesia

Muat berkas ini saat menulis atau meninjau copy antarmuka digital (aplikasi web, desktop, mobile), status sistem, alur AI, teks pembaca layar, atau produk layanan publik di Indonesia.

## 1. Pola komponen dan alur digital modern

### Tombol aksi (CTA) yang konsisten di satu alur

- Awali dengan kata kerja aktif + objek yang jelas: `Simpan perubahan`, `Kirim lamaran`, `Unduh laporan`.
- Hindari label samar seperti `OK`, `Submit`, `Proses`, atau `Ya` / `Tidak`.
- Gunakan satu kata kerja dan satu kata benda yang sama dari awal sampai akhir alur: jika tombol bertuliskan `Terbitkan`, toast keberhasilannya `Tulisan diterbitkan`, bukan `Item sudah tayang`.

### Sakelar (toggle) dan kotak centang

- Selalu jelaskan kondisi AKTIF (ON) dengan kalimat positif: `Kirim notifikasi email`, bukan `Jangan kirim notifikasi email` atau `Nonaktifkan notifikasi email`.

### Urungkan (Undo) lebih baik dari konfirmasi

- Untuk tindakan yang sering dilakukan dan masih bisa dibatalkan (arsip, pindah folder, hapus sementara), jalankan langsung lalu tampilkan toast dengan tombol `Urungkan`: `Proyek diarsipkan. Urungkan`.
- Simpan dialog konfirmasi hanya untuk tindakan permanen, massal, atau berdampak pada pengguna lain.
  - Judul dialog memakai kata kerja + objek: `Hapus proyek "Laporan Q4"?` (bukan `Apakah kamu yakin?`).
  - Isi menjelaskan dampak spesifik dan jumlah data yang hilang: `3 berkas dan riwayat komentar akan hilang permanen dan tidak bisa dikembalikan.`
  - Tombol memakai kata kerja + objek: `Hapus proyek` dan `Batal`. Minta pengguna mengetik nama objek hanya untuk penghapusan akun, ruang kerja, atau repositori.

### Pesan error dan pemulihan

- Letakkan pesan error tepat di dekat kolom yang bermasalah (inline validation), bukan menumpuk di bawah tombol simpan.
- Setiap pesan error harus menjawab tiga hal secara tenang tanpa tanda seru:
  1. Apa yang terjadi.
  2. Tanpa menyalahkan pengguna.
  3. Apa yang bisa dilakukan sekarang.
- Contoh: `Nomor telepon harus diawali angka 08.` atau `Gagal menyimpan. Periksa koneksi internetmu lalu coba lagi.`
- Saat pembayaran atau transaksi gagal, jawab ketakutan terbesar pengguna di kalimat pertama: `Pembayaran gagal. Tenang, saldo kamu tidak terpotong.`

### Status memuat (loading), luring (offline), dan AI

- Loading: gunakan kata kerja spesifik tentang apa yang sedang berjalan (`Menyimpan dokumen...`, `Memeriksa pembayaran...`), bukan `Memproses...` atau `Mohon tunggu...` yang samar.
- Offline / sinkronisasi: beri tahu status data secara jujur: `Kamu sedang luring. Perubahan disimpan di perangkat ini dan akan dikirim saat koneksi kembali.`
- Alur AI / asisten otomatis:
  - Jujur soal keterbatasan dan ketidakpastian tanpa nada terlalu percaya diri: `Ringkasan ini dibuat otomatis. Periksa kembali angka penting sebelum dikirim.`
  - Tulis langkah proses AI secara konkret (`Membaca 3 berkas...`, `Menyusun draf...`), bukan frasa kabur seperti `Sedang berpikir dengan sihir...`.
  - Jangan gunakan emoji atau ikon kilau (`✨`) sebagai pengganti teks atau ikon vektor yang jelas.

### Keadaan kosong (empty state), keberhasilan, onboarding, dan formulir

- Empty state: jelaskan apa yang seharusnya tampil di sini dan tawarkan satu langkah berikutnya. `Belum ada catatan di sini. Buat catatan pertamamu untuk mulai.` Untuk hasil pencarian kosong, tawarkan pemulihan: `Tidak ada hasil untuk "jakarta". Coba kata kunci lain atau hapus filter.`
- Keberhasilan: singkat, hangat, dan konkret. `Profil kamu sudah diperbarui.` bukan `Operasi berhasil diselesaikan.`
- Onboarding: mengundang, bukan memaksa. Dalam register `Akrab-lugas`: `Mulai dengan melengkapi profilmu.` (atau `Yuk, mulai buat profilmu.` bila memang cocok dengan karakter produk; hindari `yuk` pada register `Formal-hangat` atau situasi kritis).
- Placeholder dan helper text: jangan jadikan placeholder sebagai pengganti label. Taruh label tetap di atas kolom; gunakan placeholder hanya untuk contoh format (`cth. budi@contoh.id`). Helper text cukup satu kalimat yang menjawab "kenapa ini diminta?" atau "formatnya seperti apa?".

## 2. Teks untuk pembaca layar (screen reader) dan lokalisasi

### Teks alternatif (`alt`) dan `aria-label`

- Tulis `alt` yang menjelaskan isi dan fungsi gambar secara ringkas dalam satu kalimat. Jangan awali dengan `"gambar dari..."`, `"foto dari..."`, atau `"ikon..."` karena pembaca layar sudah menyebutkannya.
- Kosongkan `alt=""` untuk gambar dekoratif murni agar tidak mengganggu alur baca.
- Pastikan tombol ikon punya `aria-label` berupa kata kerja + objek: `Tutup dialog`, `Hapus lampiran`, `Salin tautan`.
- Teks tautan harus tetap bermakna bila dibaca terpisah dari paragraf sekitarnya: `Unduh panduan pajak 2026 (PDF, 1,2 MB)`, bukan `Klik di sini`.

### Lokalisasi kalimat utuh (whole-string localization)

- Tulis templat pesan sebagai kalimat utuh, bukan merangkai potongan kata di sekitar variabel. Urutan kata Bahasa Indonesia sering berbeda dari Bahasa Inggris (`Hapus 3 berkas` vs `3 berkas dipilih`), sehingga pemecahan string membuat terjemahan rusak dan janggal.

## 3. Konteks lokal Indonesia dan bahasa daerah

- Jangan berasumsi semua pengguna tinggal di kota besar atau Jakarta, memakai ponsel terbaru, punya internet cepat, atau memiliki rekening bank.
- Gunakan contoh situasi, kota, dan nama orang yang mencerminkan keragaman Indonesia (misalnya Rahmat, Ni Luh, Yosep, Siti, Fransiska, Hendra), bukan hanya nama dari satu wilayah atau nama Barat.
- Untuk layanan publik daerah, pesan darurat, atau instruksi kesehatan/keuangan masyarakat, pertimbangkan menyediakan padanan istilah atau catatan singkat dalam bahasa daerah yang relevan (seperti Jawa, Sunda, Melayu, Minang, Bugis, Makassar, Bali, atau Papua) bila membantu pemahaman di lapangan.
