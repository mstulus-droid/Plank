# Prompt visual Plank

Dari **Sisir Visual Rhadzor**, audit 44 alamat yang dipotret 11 September 2026.
Peta seluruh project ada di `../PROMPT-VISUAL-2026-09-12.md`.

Cara pakai: buka sesi Claude Code di folder ini, lalu minta "kerjakan isi PROMPT-VISUAL.md".

> **Folder ini yang tayang di plank.rhadzor.id**, bukan folder `../Plank`. Yang itu versi
> lama tanpa git. Kalau salah folder, kerjamu tidak akan pernah tayang.

---

Kamu memperbaiki Plank (plank.rhadzor.id), penuntun latihan perut 160 detik dengan delapan pose. Satu berkas besar: `index.html` (±85 KB), gambar pose `1_high_plank.png` sampai `8_boat_pose.png`, PWA lengkap. Kerjakan berurutan, verifikasi dengan pengukuran, dan jangan commit atau push di tengah jalan. Commit dan push cuma sekali, di langkah penutup paling bawah, sesudah semuanya terbukti beres.

Audit 11 September 2026 memberi cap **Siap dipoles** dengan catatan "prioritas rendah" — jadi kerjakan ini kalau memang sedang ada waktu, bukan mengejar tenggat. Temuannya satu: rapi dan jelas, tapi **kartu kaca ungu-biru di atas gradasi gelap termasuk ciri template.**

Pekerjaannya memang cuma itu, dan saya tidak mau tambal-sulam warna.

Pelajaran mahal dari tiga putaran revisi halaman Jasa Website (Agustus 2026): kalau sebuah tampilan terasa template, yang salah bukan warnanya, tapi seluruh sistemnya. **Ganti palet, bentuk komponen, dan tipografi sekaligus.** Menurunkan opasitas kartu kaca dan menukar ungu jadi biru tua akan menghasilkan template yang sama, cuma lebih sopan.

Bacalah skill `frontend-design` lebih dulu, dan pakai `gudang-kemampuan` untuk membuka Taste Skill sebagai pemeriksa hasil.

Yang dilarang, semuanya sudah jadi klise: gelap dengan aksen neon, judul bergradasi, kartu kaca, krem + serif + terakota, dan krem + hijau + tombol pill. Kalau sebuah pilihan terasa aman, curigai justru karena itu.

**Arah yang saya mau berangkat dari satu kenyataan yang menentukan segalanya, dan yang tampilan sekarang abaikan sepenuhnya: orang memakai aplikasi ini sambil telentang atau menahan pose plank di lantai.** HP-nya tergeletak sekitar satu meter dari mata, miring, dan si pemakai sedang gemetar menahan badan. Dia tidak sedang duduk santai membaca kartu kaca yang cantik.

Itu bukan selera, itu batasan teknis, dan batasan itu yang akan membunuh klise dengan sendirinya:

- Hitungan mundur harus terbaca dari satu meter. Artinya sangat besar — puluhan, bukan belasan piksel. Angka itu layarnya, bukan hiasan di atas kartu.
- Kontras harus tinggi. Teks tipis di atas kaca buram gagal total di lantai ruang tamu yang lampunya dari atas, apalagi kalau layarnya kena pantulan.
- Yang harus langsung terlihat cuma tiga: pose apa sekarang, sisa berapa detik, dan apa berikutnya. Sisanya boleh menyingkir.
- Tombol dipencet dengan jari yang berkeringat, sambil buru-buru. Besar, dan jauh dari tepi layar yang gampang tersenggol telapak tangan.

Kalau sebuah keputusan desain tidak lolos ujian "terbaca dari satu meter sambil menahan plank", buang.

Untuk gerak dan peralihan antar pose, bacalah juga skill `apple-design`. Yang saya cari bukan animasi yang ramai, tapi peralihan yang jelas memberi tahu bahwa pose berganti — orang yang sedang menahan badan tidak sempat membaca, dia cuma sempat melihat.

Yang saya minta: satu elemen tanda tangan yang lahir dari isi aplikasi ini, dan tulis di laporan kenapa elemen itu tidak akan masuk akal kalau dipindah ke aplikasi lain.

Jangan merusak yang sudah jalan: musik yang dimuat sesuai permintaan, gambar pose, suara penuntun (TTS), setelan latihan yang bisa diubah dan tersimpan, dan PWA-nya. Semuanya pernah dikerjakan dan pernah rusak — jangan dihidupkan lagi.

Audit juga mencatat di HP 30% teks di bawah 12 px dan 32% tombol di bawah 40 px. Dengan arah di atas, dua angka itu seharusnya beres dengan sendirinya. Tetap ukur, jangan diasumsikan.

---

## Cara verifikasi

Jalankan server lokal lewat `Buka Aplikasi Lokal.bat`, lalu potret dengan Playwright versi Python yang sudah terpasang di mesin ini (set `PYTHONIOENCODING=utf-8`) di **1366x860** dan **390x844**. Lihat sendiri screenshot-nya, jangan hanya percaya bahwa kodenya benar.

Potret juga **saat latihan sedang berjalan**, bukan cuma layar depannya — pose ke-1, ke-4, dan ke-8, plus saat jeda antar pose. Di situ aplikasi ini sebenarnya dipakai.

Untuk angka teks kecil dan tombol kecil, pakai potongan JS `PERIKSA_JS` di `../_tools/sisir/potret.py` apa adanya — itu yang dipakai audit, jadi hasilnya bisa dibandingkan dengan 30% dan 32% di atas.

Uji ukuran layar mendatar (landscape) juga, karena HP yang tergeletak di lantai sering berakhir miring.

Kalau tampilan berubah, naikkan versi cache service worker-nya supaya orang tidak menerima campuran lama dan baru. Jangan menguji ke plank.rhadzor.id: zona rhadzor.id kena rate-limit Cloudflare (Error 1015).

Naskah antarmuka apa pun yang kamu ubah harus lewat skill `bahasa-rhadzor` sebelum dianggap selesai.

## Laporkan di akhir

Sistem visual baru yang kamu pilih (palet, bentuk komponen, tipografi — ketiganya), elemen tanda tangan beserta alasannya, screenshot saat latihan berjalan di 390 px, angka teks kecil dan tombol kecil sebelum dan sesudah, dan bukti musik, TTS, gambar pose, serta PWA masih jalan.

---

## Langkah penutup: perbarui lembar audit, lalu push

Dua langkah ini bagian dari pekerjaan, bukan tambahan. Saya sudah memintanya di muka, jadi tidak perlu bertanya lagi — tapi kerjakan hanya sesudah semua di atas terbukti beres lewat pengukuran, bukan sesudah kodenya selesai ditulis.

### 1. Perbarui lembar Sisir Visual

Alamatnya: <https://claude.ai/code/artifact/a0d869f7-0e29-456e-bdc4-f31e61dbc954>

**Baca dulu versi yang sedang tayang** lewat tool Artifact (`action: "read"` dengan url itu), lalu bangun perubahanmu di atas versi itu. Sesi lain ikut menyunting lembar yang sama, dan menerbitkan dari salinan lama akan ditolak — atau lebih buruk, menimpa kerja orang. Salinan kerja lokalnya ada di `../_tools/sisir/laporan-2026-09-12.html`, tapi yang tayang tetap yang menentukan.

Yang diubah di lembar itu:

- Kartu **Plank** diberi `data-status="beres"`, capnya jadi `&#10003; Beres`, dan di bawah isinya ditambahkan `<p class="beres-tanda">` — centang hijau besar berisi tanggal dan angka hasil ukur ulang. Tiru persis bentuk yang sudah dipakai kartu Kaleindo dan Chronica Islamica.
- Baris `.ukur` diisi angka hasil ukurmu sendiri, bukan angka 11 September yang sudah basi.
- Satu entri baru di bagian **Sudah dikerjakan**: apa saja yang berubah, angka sebelum-sesudah dalam `<dl class="banding">`, dan satu kalimat jujur soal skill mana yang ternyata dipakai — termasuk kalau skill yang disarankan lembar ini ternyata tidak terpakai. Dua entri yang sudah ada memakai pola itu; ikuti.
- **Plank** dikeluarkan dari daftar **Kerjakan dulu**, lalu hitungan di kepala (batang dan legenda), jumlah di tabel skill, dan catatan kaki disesuaikan.

Jangan menambah gambar baru ke lembar itu kecuali memang memotret ulang lewat `../_tools/sisir/potret.py` — berkasnya sudah 1,3 MB karena gambarnya ditanam sebagai data URI.

### 2. Commit dan push

Commit pekerjaanmu di repo ini dengan pesan Bahasa Indonesia yang menyebut apa yang berubah dan kenapa, lalu push. Hook global akan mencatat push itu ke SuperNote dengan sendirinya — **jangan menulis catatan push manual**, nanti kembar.

Kalau ada perubahan milik saya yang belum ter-commit di folder ini, jangan diikutkan: stage berkas yang kamu sentuh saja, jangan `git add -A`.

