[English](README.md) · [한국어](README.ko.md) · Bahasa Indonesia

# Weverse DM Archiver (UNIS Exclusive)

> **DM UNIS sudah ditutup pada 2 Oktober 2026, tapi belum terlambat.** Pesan, foto, video, dan voice
> note lama masih bisa diarsipkan. Masih pakai versi sebelum 1.8.0? Ambil
> [unduhan terbaru](https://github.com/Hauitsu/weverse-dm-archiver/releases/latest/download/weverse-dm-archiver.zip) -
> versi lama bisa kehilangan login-mu.

![Weverse DM Archiver - DM Weverse-mu, disimpan sebagai halaman yang bisa dibuka offline](assets/01-hero.svg)

Simpan DM Weverse-mu ke komputermu sendiri sebagai halaman yang bisa dibuka kapan saja: offline, di
browser apa pun, dengan setiap pesan, foto, video, dan voice note sesuai urutan dikirimnya.

- **Tidak ada yang perlu di-install.** Node.js dan ffmpeg sudah ada di dalam unduhannya.
- **Tidak ada yang diunggah.** Tanpa akun, tanpa pelacakan. Hasilnya berkas biasa di diskmu sendiri.
- **Gratis dan open source** (MIT). Berjalan di Windows 10 dan 11.

## Mulai cepat

![Langkah: klik dua kali START.bat, pilih room, tekan Mulai, login, buka DM](assets/02-how-it-works.svg)

1. **Unduh** [zip-nya](https://github.com/Hauitsu/weverse-dm-archiver/releases/latest/download/weverse-dm-archiver.zip)
   lalu unzip ke folder milikmu sendiri, misalnya `D:\weverse-archive`. Arsipnya disimpan di dalam
   folder itu, jadi hindari `Program Files` - Desktop, Documents, atau drive lain aman.
2. **Klik dua kali `START.bat`.** Halaman alat ini terbuka di browser-mu. Sebuah jendela console kecil
   juga terbuka: biarkan saja, karena menutupnya akan menghentikan alat ini.
3. **Pilih room-mu lalu tekan Mulai (Start)**, kemudian konfirmasi popup singkatnya.
4. **Login ke Weverse** di jendela browser baru yang terbuka. Kalau muncul bar cookie, klik **Accept**
   dulu, kalau tidak login-nya bisa hilang. Lalu kembali ke halaman alat ini dan tekan
   **I'm logged in - continue**. Tombol ini ditekan di setiap proses, meskipun kamu masih login.
5. **Tunggu.** Satu room penuh butuh waktu. Kalau sudah selesai, tekan **Buka DM** untuk membacanya.

Kamu bisa menekan **Stop**, atau menutup semuanya, kapan saja. Setiap halaman disimpan begitu tiba,
jadi proses berikutnya lanjut dari tempat terakhir berhenti.

### Susah login?

- **Jangan tutup jendela login-nya.** Kalau ditutup, jendela baru terbuka dan kamu harus login lagi.
- **Alat ini bilang kamu belum login?** Login lagi di jendela yang sama lalu tekan tombolnya lagi.
- **Masih belum bisa?** Tekan **Stop**, buka **Pengaturan lanjutan**, pilih browser lain, lalu tekan
  **Mulai** lagi. Kamu perlu login lagi di browser baru itu; akun Google-mu tidak terpengaruh.

## Isi yang kamu dapat

![Sekali jalan menghasilkan halaman privat, halaman publik, berkas media dan zip untuk dibagikan](assets/03-what-you-get.svg)

- **Seluruh percakapan dalam satu halaman.** Kedua sisi, dengan foto, video, dan voice note di posisi
  aslinya, dan waktu dalam zona waktumu sendiri. Klik dua kali untuk membukanya; tanpa internet.
- **Salinan yang aman dibagikan.** Hanya pesan artis, dengan nickname-mu diganti di semua tempat -
  termasuk saat artis mengetikkannya.
- **Zip dari salinan itu**, supaya satu room bisa dikirim sebagai satu berkas.
- **Versi teks dan versi data** (Markdown dan JSONL), kalau kamu butuh.

Semuanya disimpan di dalam folder alat ini.

![Halaman arsip dengan tema terang](assets/preview-light.png)

![Halaman arsip yang sama dengan tema gelap](assets/preview-dark.png)

![Fitur di setiap halaman room: lompat ke tanggal, terjemahan, hari bersama, opsi pesan, media, tema](assets/07-same-in-every-room.svg)

Di halaman itu kamu bisa lompat ke bulan mana pun, berganti antara teks asli dan terjemahan bahasa
Inggris, melihat semua foto dan video di galeri, mem-bookmark pesan, dan memilih tema terang atau
gelap.

## Apakah aman?

![Salinan privat menyimpan kedua sisi; salinan untuk dibagikan hanya sisi artis dan menyembunyikan nickname-mu](assets/05-private-public.svg)

- **Hanya membaca.** Tidak pernah memposting, menghapus, memberi reaksi, atau mengikuti.
- **Sengaja lambat.** Satu room pada satu waktu, jeda 1,5-3 detik antarhalaman. Kalau Weverse bilang
  "terlalu banyak permintaan", alat ini berhenti, bukan memaksa.
- **Memakai jendela browser sendiri**, terpisah dari browser yang biasa kamu pakai. Login-mu tidak
  pernah disimpan ke berkas atau log.
- **Tidak ada yang keluar dari komputermu.** Mau diapakan berkasnya, kamu yang menentukan.

Tidak ada alat yang bisa menjanjikan risiko nol. [FAQ](docs/FAQ.md) berisi jawaban jujurnya, dan apa
yang bisa dilakukan kalau kamu ragu.

## Perlu diketahui

- **Ruang disk:** sekitar 2,5 GB per room, hampir semuanya foto dan video. Satu room nyata selama
  18 bulan berisi 9.574 pesan dan 1.478 berkas media. Untuk zip yang lebih kecil, pilih
  **Kualitas rendah** di popup **Bagikan** room itu; arsipmu tetap menyimpan aslinya.
- **Hanya room milikmu.** Alat ini membaca apa yang akunmu memang sudah bisa lihat, dan tidak menembus
  keanggotaan atau pembayaran.
- **Bookmark tersimpan di browser-mu.** Pakai **Ekspor JSON** di tab bookmark halaman itu untuk
  menyimpan salinannya.
- **Memindahkan arsip:** salin seluruh folder alat ini. Halamannya butuh berkas media di sebelahnya.
- **Tidak berafiliasi** dengan Weverse atau HYBE. Ini alat buatan fans yang tidak resmi.

## Bantuan lain

Dokumen di bawah ini berbahasa Inggris.

- [Mulai cepat, lengkap](docs/QUICK-START.md) - setiap langkah, opsi, dan pesan error
- [FAQ](docs/FAQ.md) - keamanan akun, ukuran berkas, berbagi, zona waktu
- [Catatan teknis](docs/TECHNICAL.md) - cara kerjanya, command line, berkas yang ditulis, macOS dan
  Linux
- [Roadmap](docs/ROADMAP.md) - apa yang sudah selesai dan apa yang direncanakan

## Berkontribusi

ID room untuk grup lain, terjemahan alat ini, dan laporan bug sangat diterima. **Penguji di macOS dan
Linux paling dicari**: alat ini baru pernah dijalankan di Windows. Lihat
[Catatan teknis](docs/TECHNICAL.md#macos-and-linux) untuk cara mencobanya dan apa yang perlu
dilaporkan.

## Lisensi

MIT - lihat `LICENSE`.
