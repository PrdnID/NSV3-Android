<div align="center">

# NBA Street V3 untuk Android

**Port tidak resmi NBA Street V3 (Xbox) ke Android lewat rekompilasi statis.**
Dibangun dengan XboxXBE-Recomp, Vulkan, dan SDL3.

![Dilihat](https://komarev.com/ghpvc/?username=PrdnID-NSV3-Android&label=Dilihat&color=blue&style=for-the-badge)
![Unduh](https://img.shields.io/github/downloads/PrdnID/NSV3-Android/total?label=Unduh&style=for-the-badge&color=brightgreen&v=3)
![Rilis](https://img.shields.io/github/v/release/PrdnID/NSV3-Android?label=Rilis&style=for-the-badge&color=orange&v=3)

[⬇️ Download](https://github.com/PrdnID/NSV3-Android/releases) •
[🐞 Laporkan Bug](https://github.com/PrdnID/NSV3-Android/issues)

</div>

---

## ❤️ Support Pengembang

<div align="center">
Proyek ini dikerjakan secara mandiri dan gratis. Kalau kamu terhibur dan ingin mendukung pengembangan selanjutnya, traktir pengembang lewat tautan di bawah ini. Dukungan sekecil apa pun sangat berarti.

<br>
<br>
  
[![Support Sociabuzz](https://img.shields.io/badge/Support-Sociabuzz-ff6b35?style=for-the-badge)](https://sociabuzz.com/prdnid)

Dukungan lain yang tidak kalah membantu: beri ⭐ pada repo ini, laporkan bug, dan bagikan hasil tes HP kamu.
</div>

---

## 📖 Tentang Proyek

Proyek ini membawa **NBA Street V3** versi Xbox ke Android dengan teknik **rekompilasi statis**: kode game diterjemahkan ke kode native, bukan dijalankan lewat emulator penuh. Grafis memakai **Vulkan**, sedangkan input, audio, dan windowing memakai **SDL3**.

> ⚠️ Ini proyek **tidak resmi** dan tidak berafiliasi dengan EA, NBA, Microsoft, atau pihak lain mana pun.

---

## 📋 Minimum Requirement

> Angka di bawah adalah panduan umum. Sesuaikan dengan hasil pengujian terbaru.

| Komponen | Minimum | Disarankan |
| --- | --- | --- |
| Android | 8.0 (API 26) | 12 atau lebih baru |
| Arsitektur | ARM64 (arm64-v8a) | ARM64 (arm64-v8a) |
| Grafis | Vulkan 1.1 | Vulkan 1.3 |
| RAM | 4 GB | 6 GB atau lebih |
| Chipset | Helio G99 / Snapdragon 732G / setara | Tensor G2 / Dimensity 8100 / Snapdragon 7 Gen 3 / Setara|
| Penyimpanan kosong | 2 GB | 4 GB |
| Kontrol | Layar sentuh | Gamepad Bluetooth / USB |

**Yang kamu butuhkan sendiri:**

- Disc **NBA Street V3 untuk Xbox (original)** resmi milik pribadi
- **Region disc: NTSC-U/C** (Amerika Serikat dan Kanada)

| Region disc | Negara | Didukung |
| --- | --- | --- |
| NTSC-U/C | Amerika Serikat dan Kanada | ✅ Ya |
| PAL | Eropa dan Australia | ❌ Belum |

> Cara mengenali disc: versi NTSC-U/C memakai logo rating **ESRB** (huruf "E") dan tertulis **NTSC**, sedangkan versi PAL memakai logo rating **PEGI** dan tertulis **PAL**. Disc dari region lain tidak dijamin berjalan.

---

## 🚀 Cara Pakai

1. **Download** APK terbaru dari halaman [Releases](https://github.com/PrdnID/NSV3-Android/releases).
2. **Install** APK di perangkat Android kamu (aktifkan *Install dari sumber tidak dikenal* bila diminta).
3. **Siapkan `default.xbe`** dari disc resmi milik kamu.
4. **Pilih file** `default.xbe` saat aplikasi pertama kali dibuka.
5. Selesai, selamat bermain! 🏀

---

## 📱 Hasil Test HP

Hasil di bawah dikirim oleh pengguna dan sudah ditinjau pengembang.

[![Kirim Hasil Test HP](https://img.shields.io/badge/Kirim%20Hasil%20Test%20HP%20Kamu-isi%20formulir-2ea44f?style=for-the-badge)](https://github.com/PrdnID/NSV3-Android/issues/new?template=hasil-test-hp.yml)

Klik tombol di atas, isi formulirnya, lalu kirim. Setelah disetujui pengembang, perangkat kamu otomatis masuk ke tabel ini. Butuh akun GitHub gratis.

**Keterangan status:** ✅ Lancar · 🟡 Ada kendala · ❌ Tidak berjalan

<!-- TEST-HP:START -->

| Perangkat | Chipset | RAM | Android | Versi App | Setelan | FPS | Status | Catatan |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Google Pixel 7a | Google Tensor G2 | 8 GB | - | - | 1080p / Ultra | 60 | ✅ Lancar | - |
| Samsung A07 | Helio G99 | 4 | 16 | Terbaru | 720/Origina | 60 | ✅ Lancar | - |

<!-- TEST-HP:END -->

---

## 🐞 Melapor Bug

Saat membuka issue, sertakan:

- Model perangkat, chipset, RAM, dan versi Android
- Versi aplikasi
- Langkah untuk mengulang masalah
- Log atau rekaman layar bila ada

---

## ⚖️ Legal

- Proyek ini dirilis di bawah lisensi **GPL-3.0**.
- Repo ini **tidak berisi** file game, BIOS, atau aset berhak cipta apa pun.
- Kamu wajib memiliki **disc resmi** dan membuat dump sendiri secara sah.
- Tidak ada dukungan untuk pembajakan, dan permintaan berkas game tidak akan dilayani.
- NBA Street adalah merek dagang pemiliknya masing-masing.

---

<div align="center">

Dibuat dengan ❤️ oleh [PrdnID](https://github.com/PrdnID)

[![Facebook](https://img.shields.io/badge/FB-N%20Yoga%20P-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/nandayogapradana.pradana) [![Telegram](https://img.shields.io/badge/Tele-PrdnID-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/PrdnID)
[![Gmail](https://img.shields.io/badge/Gmail-Prdn%20Studios-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Prdn.Studios@gmail.com)
</div>
