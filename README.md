<div align="center">

# NBA Street V3 untuk Android

**Port tidak resmi NBA Street V3 (Xbox) ke Android lewat rekompilasi statis.**
Dibangun dengan XboxXBE-Recomp, Vulkan, dan SDL3.

![Pengunjung](https://komarev.com/ghpvc/?username=PrdnID-NSV3-Android&label=Pengunjung&color=blue&style=for-the-badge)
![Total Download](https://img.shields.io/github/downloads/PrdnID/NSV3-Android/total?label=Total%20Download&style=for-the-badge&color=brightgreen&v=2)
![Versi Rilis](https://img.shields.io/github/v/release/PrdnID/NSV3-Android?label=Versi%20Rilis&style=for-the-badge&color=orange&v=2)
![Lisensi](https://img.shields.io/github/license/PrdnID/NSV3-Android?label=Lisensi&style=for-the-badge)

[⬇️ Download](https://github.com/PrdnID/NSV3-Android/releases) •
[🐞 Laporkan Bug](https://github.com/PrdnID/NSV3-Android/issues)

</div>

---

## ❤️ Support Pengembang

Proyek ini dikerjakan secara mandiri dan gratis. Kalau kamu terhibur dan ingin mendukung pengembangan selanjutnya, traktir pengembang lewat tautan di bawah ini. Dukungan sekecil apa pun sangat berarti.

[![Support di Sociabuzz](https://img.shields.io/badge/Support%20Pengembang-Sociabuzz-ff6b35?style=for-the-badge)](https://sociabuzz.com/prdnid)

👉 **https://sociabuzz.com/prdnid**

Dukungan lain yang tidak kalah membantu: beri ⭐ pada repo ini, laporkan bug, dan bagikan hasil tes HP kamu.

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
| Chipset | Snapdragon 700-series / setara | Snapdragon 8-series / Dimensity 8000+ / setara |
| Penyimpanan kosong | 2 GB | 4 GB |
| Kontrol | Layar sentuh | Gamepad Bluetooth / USB |

**Yang kamu butuhkan sendiri:**

- Disc **NBA Street V3 untuk Xbox (original)** resmi milik pribadi
- **Region disc: NTSC-U/C** (Amerika Serikat dan Kanada)
- File `default.xbe` hasil dump dari disc tersebut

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

[☕ Support Pengembang](https://sociabuzz.com/prdnid)

</div>
