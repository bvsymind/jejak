# Jejak — Pemutar Google Maps Timeline

Jejak mengubah riwayat lokasi Google Maps menjadi animasi perjalanan di atas peta satelit. Pilih satu hari atau satu tahun, ikuti rute dengan kamera otomatis, lalu simpan hasilnya sebagai **video MP4 vertikal 9:16**.

[Mulai cepat](#mulai-cepat) · [Android](#android) · [iPhone dan iPad](#iphone-dan-ipad) · [Kamera](#pengaturan-kamera) · [Ekspor MP4](#ekspor-mp4) · [Privasi](#privasi)

![Simulasi Sanur–Amed di Jejak. Garis hijau berakhir di posisi pemutar dan garis putus-putus menandai jeda rekaman.](docs/jejak.jpg)

*Rute simulasi di Bali. Citra [EOxCloudless](https://cloudless.eox.at/) oleh EOX IT Services GmbH, menggunakan data Copernicus Sentinel 2016 yang dimodifikasi. Citra diredupkan dan diberi lapisan rute. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*

## Mulai cepat

1. Unduh [`index.html`](index.html) dan buka file tersebut di Chrome atau Edge pada komputer. Aplikasi berjalan langsung tanpa instalasi, server, atau kunci API.
2. Tekan **Putar** untuk mencoba rute Sanur–Amed. Anda bisa mencoba kamera dan ekspor video sebelum membuka data pribadi.
3. Untuk memakai perjalanan sendiri, seret file JSON ke halaman atau klik **Pilih file**. Gunakan **Ganti file** untuk membuka ekspor lain.

> [!TIP]
> Jika Anda ingin melihat rute tanpa meminta citra wilayah perjalanan ke penyedia peta, klik **Satelit** hingga berubah menjadi **Kisi** sebelum memilih JSON.

## Cara mendapatkan file Timeline dari Google Maps

Buka **Google Maps → foto profil → Linimasa Anda** dan periksa satu tanggal yang Anda ingat. Gunakan perangkat dan akun yang menampilkan perjalanan tersebut. Riwayat di tiap perangkat bisa berbeda. Untuk Jejak, pilih **Ekspor data Linimasa**. Fitur pencadangan Google menyimpan salinan terenkripsi untuk pemulihan di Maps.

### Android

Mulai dari **Setelan ponsel**. Jalur ekspor ada di pengaturan lokasi Android.

1. Buka **Setelan** (*Settings*) → **Lokasi** (*Location*).
2. Pilih **Layanan lokasi** (*Location services*) → **Linimasa** (*Timeline*). Jika diminta, pilih akun Google yang sesuai.
3. Ketuk **Ekspor data Linimasa** (*Export Timeline data*) → **Lanjutkan**.
4. Pilih folder yang mudah ditemukan, misalnya **Unduhan**, lalu ketuk **Simpan**.
5. Tunggu pemberitahuan **Ekspor selesai**. Buka pengelola file dan cari file `.json` di folder tadi, misalnya `Timeline.json`.

Lihat [panduan resmi Google Maps untuk Android](https://support.google.com/maps/answer/6258979?co=GENIE.Platform%3DAndroid&hl=id) dan [contoh ekspor JSON di Komunitas Google Maps](https://support.google.com/maps/thread/450435733/cara-mendapatkan-salinan-data-linimasa-timeline-google-maps?hl=id).

### iPhone dan iPad

Mulai dari **aplikasi Google Maps** di iOS atau iPadOS.

1. Ketuk foto profil atau inisial di kanan atas, lalu pilih **Setelan** (*Settings*).
2. Di bagian **Setelan Akun**, buka **Konten pribadi** (*Personal content*). Jika menu itu tidak muncul, cari **Lokasi & Privasi** (*Location & Privacy*).
3. Pilih **Ekspor data Linimasa** (*Export Timeline data*).
4. Pada menu berbagi iOS, pilih **Simpan ke File** (*Save to Files*).
5. Pilih folder tujuan, lalu ketuk **Simpan** di kanan atas. Buka aplikasi **File** dan cari `location-history.json` di folder tersebut.

**Nama file tidak perlu diubah.** Jejak menerima file berekstensi `.json` selama isinya memuat data lokasi yang didukung.

Google mencantumkan **Konten pribadi** di [panduan iOS bahasa Indonesia](https://support.google.com/maps/answer/6258979?co=GENIE.Platform%3DiOS&hl=id) dan **Location & Privacy** di [panduan iOS bahasa Inggris](https://support.google.com/maps/answer/6258979?co=GENIE.Platform%3DiOS&hl=en).

Jika Jejak dibuka di komputer, salin file JSON dari ponsel ke komputer, misalnya lewat kabel USB atau AirDrop. Simpan di folder pribadi di luar repositori, lalu buka dengan **Pilih file**.

## Memutar dan membaca perjalanan

- **Tahun** langsung memilih semua perjalanan pada tahun tersebut. Pilih **Semua tahun** untuk melihat seluruh riwayat atau memilih tanggal lintas tahun.
- **Dari** dan **Sampai** mempersempit rentang. Untuk satu hari, isi keduanya dengan tanggal yang sama lalu klik **Terapkan**. Di ponsel, ketuk panah pada panel file untuk membuka filter.
- **Garis hijau** bertambah saat penanda bergerak. Bagian yang belum dilewati tetap tersembunyi.
- **Garis putus-putus** menandai jeda yang melebihi batas **Jeda lebih dari** atau lompatan lokasi yang sangat cepat. Batas awalnya 30 menit. Ubah nilainya lalu klik **Terapkan**.
- **Jarak terekam** menjumlahkan perkiraan jarak antartitik yang tersambung. Bagian putus tidak dihitung. Garis menghubungkan titik rekaman dan bisa berbeda dari jalan yang sebenarnya ditempuh.

Klik peta agar pintasan keyboard aktif. Tekan **Spasi** untuk memutar atau menjeda, **←** dan **→** untuk bergeser satu detik, serta **+** dan **−** untuk mengubah zoom. Kecepatan pemutar tersedia dari 0,5× sampai 8×.

## Pengaturan kamera

Klik ikon penggeser di samping **Ikuti posisi**. Menggeser atau memperbesar peta secara manual menghentikan pelacakan. Klik **Ikuti posisi** untuk mengaktifkannya kembali.

| Pengaturan | Fungsi |
| --- | --- |
| Zoom kamera | 0,5×–3×. Nilai 1× memakai jarak otomatis. |
| Kecepatan transisi zoom | 0,5×–2×. Mengatur seberapa cepat kamera mendekat atau menjauh. |
| Putar peta mengikuti arah perjalanan | Mengarahkan perjalanan ke atas layar saat kamera mengikuti penanda. |
| Kecepatan rotasi | 0,5×–2×. Muncul saat rotasi aktif dan mengatur kecepatan belok secara terpisah dari zoom. |

**Atur ulang** mengembalikan ketiga penggeser ke 1× dan mematikan rotasi.

## Ekspor MP4

1. Terapkan filter dan periksa rentang tanggal. Jejak mengekspor seluruh rentang terpilih, termasuk saat pemutar dijeda di tengah.
2. Klik **Ekspor MP4**. Pilih **720 × 1280** atau **1080 × 1920**, lalu pilih durasi **10, 15, 30, 60, atau 120 detik**.
3. Periksa pratinjau. Pengaturan zoom dan rotasi mengikuti pemutar dan bisa diubah di sini. Matikan **Ikuti posisi dengan zoom otomatis** jika ingin bingkai peta tetap diam.
4. Klik **Buat video**, biarkan tab terbuka sampai selesai, lalu klik **Unduh MP4**.

Video berformat potret 9:16 dengan target 30 fps dan tanpa suara. **Durasi video** menentukan panjang hasil ekspor. Kecepatan pemutar dan gerak kamera tidak mengubah durasi yang dipilih.

## Privasi

Jejak membaca JSON dan membuat video di peramban. Kode aplikasi tidak mengunggah file JSON. Halaman memuat Tailwind CSS dari CDN dan mode satelit meminta gambar wilayah yang terlihat dari EOX. Mode **Kisi** dapat digunakan tanpa koneksi internet.

> [!WARNING]
> Riwayat lokasi dapat mengungkap rumah, tempat kerja, dan kebiasaan harian. Jangan sertakan JSON pribadi dalam commit, GitHub Issues, atau contoh data. Periksa rute, tanggal, dan jam yang terlihat sebelum membagikan video.

## Pemecahan masalah

| Kendala | Langkah yang bisa dicoba |
| --- | --- |
| Menu ekspor tidak muncul | Perbarui Google Maps, cek akun dan perangkat yang menyimpan riwayat, lalu ikuti petunjuk sesuai platform di atas. Google menyatakan Linimasa tidak tersedia di Android Go. |
| JSON tidak terbaca | Pilih hasil ekspor langsung dari perangkat. Arsip ZIP, file setelan, dan cadangan terenkripsi tidak memuat jalur dalam format yang bisa langsung dibaca Jejak. |
| Tahun tidak bisa dipilih atau rute kosong | Jejak memerlukan sedikitnya dua titik dengan koordinat dan waktu yang valid. Perluas rentang tanggal atau pilih **Semua tahun**. |
| Citra satelit tidak lengkap | Periksa koneksi dan coba lagi. Gunakan **Kisi** untuk melanjutkan tanpa citra satelit. |
| Pembuatan MP4 gagal | Coba Chrome atau Edge terbaru di komputer, resolusi 720 × 1280, dan durasi yang lebih singkat. Dukungan perekaman MP4 bergantung pada peramban dan perangkat. |

## Catatan pengembangan

Seluruh logika aplikasi dan gaya lokal berada di [`index.html`](index.html). Gambar di [`docs/`](docs/) hanya digunakan untuk dokumentasi.

- **Pembacaan data** menggunakan Web Worker. Jejak memprioritaskan `timelinePath` dalam `semanticSegments` atau larik segmen. Jika titiknya kurang dari dua, pembaca mencoba `locations`, `rawSignals`, lalu data aktivitas dan kunjungan yang dikenali.
- **Peta dan animasi** menggunakan Canvas 2D, proyeksi Web Mercator, serta citra [EOxCloudless 2016](https://cloudless.eox.at/documentation/faq).
- **Video** menggunakan WebCodecs untuk H.264 dan penyusunan MP4 di JavaScript. Jika jalur ini tidak tersedia, Jejak mencoba MediaRecorder dengan dukungan MP4.

Untuk melaporkan masalah, sertakan versi peramban, langkah reproduksi, serta contoh data buatan atau tangkapan layar dari rute simulasi.
