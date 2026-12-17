# TypeTale · Catatan rilis

[简体中文](../../README.md#更新日志) · [繁體中文](../zh-Hant/CHANGELOG.md) · [English](../en-US/CHANGELOG.md) · [日本語](../ja-JP/CHANGELOG.md) · [한국어](../ko-KR/CHANGELOG.md) · [Español](../es-ES/CHANGELOG.md)<br>
[Português](../pt-BR/CHANGELOG.md) · [Tiếng Việt](../vi-VN/CHANGELOG.md) · [Français](../fr-FR/CHANGELOG.md) · [Deutsch](../de-DE/CHANGELOG.md) · **Bahasa Indonesia** · [Русский](../ru-RU/CHANGELOG.md)

[Kembali ke TypeTale](./README.md) · [Seluruh riwayat dalam bahasa Mandarin sederhana](../../README.md#更新日志)

## v9.1.103

### 1. Model dan pembuatan konten

**1.1** HappyWan tersedia dalam versi diskon, standar, dan Prime untuk klip 2–45 detik pada 480p, 720p, dan 1080p.

| CNY per detik saat rilis | 480p | 720p | 1080p |
| --- | ---: | ---: | ---: |
| HappyWan (Versi diskon) | 0.15 | 0.30 | 0.60 |
| HappyWan | 0.26 | 0.51 | 1.02 |
| HappyWan Prime | 0.43 | 0.86 | 1.71 |

**1.2** Mode Cepat dan Kualitas Tinggi memilih model gambar yang tersedia dan beralih otomatis jika gagal. Model baru mencakup MiniMax H3 serta omni-image-2.6 (flare dan sunburst).

**1.3** Model bahasa mendapat mode Kualitas Tinggi dan Hemat. Daftar rekomendasi yang lebih ringkas mencakup MiniMax-M4 dan step-5. Pilihan lama tetap berlaku.

**1.4** Kedua mode video dengan referensi mendukung prompt bingkai awal dan akhir. Nama keluarga model Jimeng CLI diperjelas.

**1.5** Konversi video lebih kompatibel, layar hitam dapat diperbaiki saat diperlukan, dan bingkai akhir diekstrak lebih akurat.

**1.6** Status adegan tidak lagi tertahan saat platform melaporkan kegagalan pembuatan video.

### 2. Dari teks ke video

**2.1** Proyek baru memakai satu prompt per adegan dengan gaya visual dan instruksi tanpa takarir. Proyek lama tidak berubah.

**2.2** Untuk pengambilan berurutan dalam latar yang sama, tangkapan latar sebelumnya menggantikan lampiran video otomatis.

**2.3** Beri penilaian di bawah versi video. Layar besar menampilkan area lebih luas untuk video, ide, dan hasil ekstraksi.

**2.4** Pembuatan ide dilanjutkan saat proyek dibuka kembali. Batas total dua jam per kelompok video dihapus.

**2.5** Memperbaiki aset tertukar antarproyek, kegagalan memuat model dan estimasi saat harga terlambat, penggabungan adegan, dan analisis pencahayaan.

### 3. TypeTale Agent dan kreasi AI

**3.1** Seret gambar atau video ke halaman pembuatan. Agen mengenali media dan membuat proyek.

**3.2** Dukungan MiniMax-M4 dan step-5 serta pemuatan daftar obrolan lebih cepat.

### 4. Tampilan khusus dan lokakarya

**4.1** Lanjutkan pekerjaan di obrolan baru. Riwayat lama diarsipkan untuk dibaca. Konteks lebih pendek menghemat pemakaian.

**4.2** Aktifkan atau pasang plugin yang dibutuhkan tampilan dengan satu klik. Terbitkan dependensi privat bersama tampilan.

### 5. Kanvas, Jimeng CLI, dan Skill

**5.1** Memperbaiki pembuatan gambar pada kanvas lokal, perpanjangan sesi, dan penyimpanan. Waktu tunggu pengiriman tugas menjadi 3 menit.

**5.2** Jimeng CLI menunggu hasil atau pembatalan manual tanpa batas waktu.

**5.3** Memperbaiki indikator progres, penyambungan tugas aktif, dan laporan keliru tentang kegagalan membuat proyek.

### 6. Remiks video, konversi naskah, dan ekspor

**6.1** Atur durasi maksimum tiap pengambilan. Deteksi durasi dan ekstraksi bingkai, takarir, serta audio lebih andal.

**6.2** Konversi naskah menampilkan progres dan menangani batas waktu respons. Memperbaiki pemisah templat terenkripsi, pemulihan analisis, dan kelanjutan setelah mulai ulang.

**6.3** Memperbaiki penyematan takarir MP4 dan gambar acuan. Folder kosong tidak terbuka saat tidak ada media untuk diekspor.

## v9.1.88

### 1. Tampilan khusus dan pasar

**1.1** Tambahkan tampilan ke proyek, bilah samping, pengaturan, pustaka, dan halaman pembuatan proyek.

**1.2** Buat dan ubah tampilan lewat obrolan AI di lokakarya, termasuk setelah pemasangan.

**1.3** Terbitkan, beli, pasang, perbarui, atau hapus tampilan dari pasar.

**1.4** Tekan lama untuk mengurutkan tombol bilah samping, pemilih tampilan, pustaka, dan pengaturan. Sembunyikan atau pulihkan tombol bawaan.

### 2. Kanvas

**2.1** Kanvas lokal lebih cepat dibuka dan dialihkan serta dapat memuat tampilan khusus.

### 3. Penyuntingan dan ekspor

**3.1** Ekspor MP4 langsung dengan pilihan resolusi, laju bingkai, audio asli, sulih suara, musik, dan takarir.

**3.2** Ditambahkan transisi, pengaturan kecepatan, takarir, efek pudar, dan impor media lokal.

**3.3** Beralih antara Eleven Music v2 dan MiniMax Music 2.6 dengan estimasi langsung.

**3.4** Pratinjau dan gambar mini mempertahankan rasio gambar termasuk potret.

**3.5** Memperbaiki video panjang terpotong, pemutaran yang berlanjut setelah pindah halaman, volume musik, dan mode senyap.

**3.6** Peningkatan resolusi saat ekspor dipercepat dan kesalahan pemilihan beberapa kolom diperbaiki.

### 4. Bahasa

**4.1** Total 12 bahasa setelah penambahan Mandarin tradisional, Inggris, Jepang, Korea, Spanyol, Portugis, Prancis, Jerman, Vietnam, Indonesia, dan Rusia.

**4.2** Ekspor templat dan impor paket di pengaturan. Pembaruan mempertahankan paket bahasa.

### 5. Model dan alat video

**5.1** TypeTale menambahkan Seedance 2.5 Flash untuk video dan model bahasa berikut.

- OmniO-6.2-astra / OmniO-6.2-sol
- qwen4-max / qwen3.8-flash / qwen3.8-omni-flash
- GLM 5.2 / 5.3 / 5.3 Flash

**5.2** Opsi kesinambungan video, deteksi dan penghapusan takarir otomatis, serta peningkatan resolusi di cloud.

### 6. TypeTale Agent

**6.1** Terbuka untuk semua pengguna. F1 menggantikan tombol di bilah judul untuk beralih antara ruang kerja dan Agen.

**6.2** Tema terang dan gelap, rujukan @, penyertaan kartu terpilih di kanan, tab, dan pelengkapan otomatis.

**6.3** Tugas latar belakang, biaya per giliran, dan notifikasi selesai. Secara bawaan hanya tindakan berbayar yang meminta konfirmasi.

**6.4** Salin Skill ke alat AI eksternal dengan satu klik. Impor arsip atau folder dengan menyeret atau menempelkan.

### 7. Dari teks ke video

**7.1** Pilih model gambar dan video serta durasi maksimum. Jika batas baru lebih pendek, kembali ke model lama atau proses hanya klip yang sesuai.

**7.2** Unduh semua gambar aset dan simpan otomatis. Beralih versi video tiap adegan, jeda dan lanjutkan pembuatan prompt.

**7.3** Varian tokoh dapat memakai gambar utama. Adegan tanpa gambar acuan dilewati dengan pemberitahuan sebelum pengguna menyetujui kelanjutan.

**7.4** Memperbaiki pratinjau suara, progres setelah kembali ke halaman, dan koneksi yang terputus saat konversi panjang.

### 8. Berkarya dengan Skill

**8.1** Pemeriksaan kualitas dihapus. Tersisa penulisan naskah, ekstraksi aset, dan penyusunan adegan. Prompt tetap bisa disempurnakan.

**8.2** Daftar resmi hanya berisi Skill pilihan dan fungsi asisten.

### 9. Perbaikan dan peningkatan lainnya

**9.1** Halaman pengolahan teks dan pintasannya dihapus.

**9.2** Filter templat prompt menurut status resmi, enkripsi, atau kategori model. Buat kategori sendiri.

**9.3** Lampirkan hingga 9 gambar atau video dan lihat media balasan dukungan.

**9.4** Aplikasi dimulai lebih cepat. Memperbaiki filter saat bilah diciutkan, duplikasi tokoh, latar, properti, dan ringkasan biaya.

**9.5** Ditambahkan 80 pilihan suara.

**9.6** Ubah durasi di bawah tombol pembuatan.

**9.7** Klik kanan tindakan satu adegan untuk membuka dialog pemrosesan massal.

## v9.1.69

### 1. Kanvas

**1.1** Kanvas web tersemat memakai akun dan fitur yang sama dengan versi web.

**1.2** Semua adegan tampil saat dibuka. Klik kanan untuk menemukan adegan pada kanvas.

**1.3** Buat adegan pada kanvas. Gambar tokoh, latar, dan properti tersinkron dua arah.

### 2. Model video

**2.1** MiniMax H3 Express seharga 0,01 CNY per detik menawarkan proses cepat dan murah dengan kualitas dasar. Hanya teks dan referensi visual pada 480p atau 608p, tanpa referensi audio.

**2.2** MiniMax H3 Pro tersedia pada 480p, 768p, 1080p, dan 2K. Pilihan 768p tidak kembali ke 480p.

**2.3** Versi promo minimal 3 detik dan tidak mendukung bingkai awal dan akhir atau sinkronisasi bibir. Pengaturan lama disesuaikan otomatis.

**2.4** Resolusi, rasio, dan durasi tersinkron antarproyek terbuka dengan model sama.

### 3. Tokoh, latar, dan properti

**3.1** Hapus beberapa aset sekaligus dan pindahkan gambar ke tempat sampah.

**3.2** Impor dan ekspor JSON untuk memindahkan aset antarkomputer.

**3.3** Membuka kembali proyek tidak mengirim ulang gambar yang masih diproses.

### 4. Dari teks ke video

**4.1** Gaya dikelompokkan menjadi aksi langsung, 3D, dan 2D. Proyek lama mempertahankan gaya yang dihentikan.

**4.2** Penyusunan adegan mengikuti rasio pilihan. Durasi yang belum ditentukan diperkirakan dari dialog tanpa menggabungkan adegan per 5 detik.

**4.3** Percobaan ulang, koneksi putus, dan tugas tertunda tidak menggandakan proses atau biaya adegan yang sudah dikirim atau selesai.

**4.4** Menggunakan video sebelumnya tetap mempertahankan gambar acuan.

**4.5** Video tetap terlihat setelah selesai dan dibuka kembali. Pekerjaan yang terhenti dapat dilanjutkan.

**4.6** Tombol dinonaktifkan selama proses sebelumnya tanpa notifikasi berulang.

**4.7** Alur berhenti dan menjelaskan jika gambar acuan, saldo, atau kunci tidak tersedia.

### 5. Berkarya dengan Skill

**5.1** Tulis naskah, ekstrak aset, susun adegan, lalu buat proyek.

**5.2** Jika digabungkan, teks tiap adegan sesuai dengan naskah. Skill pertama menentukan format.

**5.3** Pembatalan langsung menghentikan biaya. Pekerjaan tersisa dapat dilanjutkan.

### 6. Asisten AI

**6.1** Bandingkan teks dan prompt lalu batalkan perubahan satu per satu.

**6.2** Giliran berakhir saat tugas masuk antrean. Hasil kembali ke obrolan setelah selesai.

**6.3** Asisten bisa mencari di web.

### 7. Inferensi, pembuatan konten, dan akun

**7.1** Adegan sebelum dan sesudah kembali menyertakan prompt masing-masing.

**7.2** Prompt terpotong tidak disimpan. Hasil yang sudah diterima tetap tersimpan meski koneksi terputus.

**7.3** Unduhan bukan video ditandai gagal. Video rusak dapat diunduh ulang.

**7.4** Saldo terlihat dengan kunci TypeTale. Isi ulang berdekatan tidak lagi meminta login berulang.

**7.5** Progres halaman utama menghitung adegan yang videonya sudah jadi.

[Seluruh riwayat dalam bahasa Mandarin sederhana](../../README.md#更新日志) · [Kembali ke TypeTale](./README.md)
