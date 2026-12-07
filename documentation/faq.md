---
description: >-
  FAQ (Frequently Asked Questions). Halaman ini menjawab pertanyaan yang paling
  sering diajukan mengenai Redmi Note 10 Pro.
icon: circle-question
---

# FAQ

### Pertanyaan Umum

<details>

<summary>Apakah Redmi Note 10 Pro mendukung 5G?</summary>

Tidak. Redmi Note 10 Pro (sweet) adalah perangkat 4G LTE. Kalau kamu butuh 5G, varian yang mendukung adalah Redmi Note 10 5G (camellian).

</details>

<details>

<summary>UBL atau Root menghilangkan garansi? </summary>

Secara aturan iya. Tapi selama bukan kerusakan hardware mati total, kamu bisa _flash_ balik ke ROM Official dan _Relock Bootloader_ untuk klaim garansi lagi.

</details>

<details>

<summary>Bagaimana cara masuk ke Mode Fastboot atau Recovery?</summary>

* **Fastboot**: Matikan perangkat, lalu tekan dan tahan tombol **Power + Volume Bawah**.
* **Recovery**: Matikan perangkat, lalu tekan dan tahan tombol **Power + Volume Atas**.

</details>

<details>

<summary>Apakah perangkat ini memiliki LED Notifikasi? </summary>

Tidak ada. Sebagai gantinya, kamu bisa pakai fitur Always-on Display (AOD) atau efek cahaya tepi (Edge Lighting) yang ada di setelan tampilan.

</details>

<details>

<summary>Hardware Issues (HW issues)?</summary>

Hati-hati, Redmi Note 10 Pro punya isu hardware (CPU/Reball) di beberapa batch. Kalau sudah di-flash ulang tetap bermasalah, kemungkinan besar itu masalah hardware, bukan software yang kamu instal.

**Symptoms:**

_Audio, System UI isn’t responding, Video Recording, Camera, Sound Effects, Dan banyak hal yang bikin malfungsi_

[Read more](troubleshooting/hardware-issues.md)

</details>

<details>

<summary>Apakah saya bisa memperbaiki HW Issue (Reball CPU) disini?</summary>

Ya bisa, kamu segera kontak kami di [Fault.Repair](faultx-repair.md)

</details>

<details>

<summary>Cek harga spare parts resmi xiaomi</summary>

{% embed url="https://www.mi.co.id/id/support/spare-parts-price/?name=redmi-note-10-pro" %}

</details>

<details>

<summary>Apa perbedaan antara sweet dan sweetin?</summary>

Meskipun keduanya adalah keluarga Redmi Note 10 Pro, ada perbedaan spesifik tergantung wilayah pemasarannya:

* **sweet** (Global/Indonesia):
  * Kamera Utama: 108 MP.
  * NFC: Mendukung NFC (bisa cek saldo e-money).
  * Ketersediaan: Ini adalah varian yang resmi masuk ke Indonesia dan pasar Global.
* **sweetin** (India):
  * Kamera Utama: Ada dua versi di India. Varian "Pro" hanya menggunakan kamera 64 MP, sedangkan varian "Pro Max" baru menggunakan 108 MP.
  * NFC: Tidak memiliki hardware NFC.
  * Ketersediaan: Khusus untuk pasar India saja.

| Fitur        | sweet (Global/Indo)    | sweetin (India)            |
| ------------ | ---------------------- | -------------------------- |
| Kamera Utama | 108 MP                 | 64 MP (Pro) / 108 MP (Max) |
| NFC          | Ada                    | Tidak Ada                  |
| Region       | Global / ID / EEA / RU | IN (India Only)            |

{% hint style="warning" %}
Tentang ROM: Secara teknis, kamu bisa menginstal ROM _sweet_ ke perangkat _sweetin_ dan sebaliknya karena dasar hardware-nya hampir identik. Namun, jika kamu instal ROM _sweetin_ ke perangkat Indonesia (_sweet_), fitur NFC kamu akan hilang di sisi software. Jadi, pastikan selalu cek kode ROM sebelum _flashing_!
{% endhint %}

</details>

<details>

<summary>Apakah Redmi Note 10 Pro mendapatkan update ke HyperOS secara resmi?</summary>

Tidak.

</details>

<details>

<summary>Dimana saya bisa download Official MIUI untuk Redmi Note 10 Pro?</summary>

[download-miui-rom.md](miui-rom-and-miflash-tools/download-miui-rom.md "mention")

</details>

<details>

<summary>adb &#x26; fastboot tools / driver</summary>

[tools](tools/ "mention")

</details>

<details>

<summary>Apakah bisa UBL instan?</summary>

Tidak bisa.

</details>

<details>

<summary>Cara Unlock Bootloader (UBL) / Relock Bootloader (LBL)</summary>

[bootloader](bootloader/ "mention")

</details>

<details>

<summary>Cara Flash ROM MIUI agar tetap kondisi Unlock Bootlader (UBL)</summary>

[#install-stock-rom-miui-via-miflash](miui-rom-and-miflash-tools/download-miui-rom.md#install-stock-rom-miui-via-miflash "mention")

[#install-stock-rom-miui-via-orangefox](miui-rom-and-miflash-tools/download-miui-rom.md#install-stock-rom-miui-via-orangefox "mention")

</details>

<details>

<summary>Cara Debloat di MIUI</summary>

[debloat.md](tools/debloat.md "mention")

</details>

<details>

<summary>Install Custom Recovery (OrangeFox) agar Permanen di MIUI</summary>

[orangefox.md](custom-recovery/orangefox.md "mention")

</details>

<details>

<summary>Apa perbedaan antara versi Vanilla dan GApps?</summary>

Perbedaan mendasar terletak pada layanan Google (Google Mobile Services) yang disertakan di dalam file instalasi `.zip` ROM tersebut.&#x20;

| Fitur                  | Vanilla                               | GApps                              |
| ---------------------- | ------------------------------------- | ---------------------------------- |
| Google Play Store      | Tidak ada                             | Sudah terpasang                    |
| Layanan Latar Belakang | Minimal (Irit RAM/Baterai)            | Standar Google (Sinkronisasi, dsb) |
| Privasi                | Lebih tinggi (Tanpa pelacakan Google) | Standar Android pada umumnya       |
| Ukuran File ROM        | Lebih kecil                           | Lebih besar                        |
| Kemudahan              | Harus pasang GApps manual jika butuh  | Langsung pakai                     |

</details>

<details>

<summary>Backup Kernel</summary>

Backup Kernel menggunakan OrangeFox, dan pilih backup

* `boot.img`
* `dtbo.img`

</details>

<details>

<summary>Cara root</summary>

[root](root/ "mention")

</details>

<details>

<summary>Apa bisa flash rom SWEETK6A?</summary>

{% hint style="danger" %}
#### WARNING

Jangan coba-coba untuk flash ROM yang tidak sesuai, efeknya device akan Brick / HardBrick
{% endhint %}

Contoh Package Name <mark style="color:$info;">Fastboot ROM</mark> <mark style="color:$info;"></mark><mark style="color:$info;">`.tgz`</mark>**:**

* **Redmi Note 10 Pro (sweet)** \
  <mark style="color:$danger;">sweet</mark>\_id\_global\_images\_V14.0.2.0.TKFIDXM\_20230321.0000.00\_13.0\_id\_8e9aac828d
* **Redmi Note 12 Pro 4G (sweet\_k6a)** <mark style="color:$danger;">sweet\_k6a</mark>\_id\_global\_images\_V14.0.1.0.SHGIDXM\_20230629.0000.00\_12.0\_global\_5e9abd1e93

***

Contoh Package Name <mark style="color:$info;">Recovery ROM</mark> <mark style="color:$info;"></mark><mark style="color:$info;">`.zip`</mark>**:**

* **Redmi Note 10 Pro (sweet)**\
  miui\_<mark style="color:$danger;">SWEET</mark>IDGlobal\_V14.0.2.0.TKFIDXM\_df828d33c5\_13.0
* **Redmi Note 12 Pro 4G (sweet\_k6a)**\
  miui\_<mark style="color:$danger;">SWEETK6A</mark>IDGlobal\_V14.0.1.0.SHGIDXM\_e9571bd24f\_12.0

</details>

<details>

<summary>Apa itu EROFS?</summary>

**EROFS** (_Enhanced Read-Only File System_) adalah sistem penyimpanan modern yang awalnya dikembangkan oleh tim insinyur dari Huawei.

Teknologi ini dirancang khusus untuk meningkatkan performa perangkat Android dengan keunggulan utama:

* Kompresi Pintar: Menghemat ruang penyimpanan internal tanpa mengorbankan kecepatan akses data.
* Performa Lebih Cepat: Mempercepat waktu _booting_ dan durasi membuka aplikasi sistem dibandingkan format lama.
* Keamanan Terjamin: Bersifat _Read-Only_ (hanya baca), sehingga melindungi file sistem dari modifikasi yang tidak disengaja atau malware.

Karena efisiensinya, Huawei membawa proyek ini ke komunitas _Open Source_ sehingga kini menjadi standar di kernel Linux dan digunakan secara luas oleh berbagai vendor _smartphone_ serta pengembang _Custom ROM_.

</details>

<details>

<summary>Apa itu F2FS?</summary>

**F2FS** (_Flash-Friendly File System_) adalah sistem penyimpanan yang dirancang khusus untuk memori berbasis _flash_ (seperti UFS atau eMMC pada _smartphone_).

Berbeda dengan format lama, F2FS dibuat untuk memaksimalkan performa penyimpanan yang sering melakukan tulis-baca data.

* Kecepatan Tinggi: Proses instal aplikasi, _copy_ file, dan memuat data jadi jauh lebih instan.
* Anti-Lag: Dirancang agar HP tidak mudah lemot meskipun memori sudah mulai penuh.
* Awet: Memperpanjang umur chip memori dengan cara penulisan data yang lebih efisien.

Intinya: Jika EROFS mempercepat sistem (hanya baca), F2FS mempercepat penyimpanan data harian kamu (tulis-baca).

</details>

<details>

<summary>Berapa kapasitas maksimal microSD di Redmi Note 10 Pro?</summary>

Dukungan hingga **512 GB**

</details>

<details>

<summary>Backup Aplikasi dan Data</summary>

Tidak semua aplikasi dan data bisa dibackup, contoh app perbankan, authenticator, dll.

{% hint style="danger" %}
**Wajib sudah root**
{% endhint %}

Biasanya untuk backup aplikasi dan data menggunakan [**DataBackup**](https://github.com/XayahSuSuSu/Android-DataBackup/releases) <mark style="color:$info;">(DataBackup-X.X.XX-arm64-v8a-premium-release.apk)</mark>

</details>

<details>

<summary>Device saya mau di jual, apa yang harus saya lakukan agar aman?</summary>

* **Logout dari Akun Google:** Masuk ke Pengaturan > Akun > Hapus Akun Google. Jika tidak dilakukan, pembeli mungkin akan terkena _FRP (Factory Reset Protection)_.
* **Logout dari Akun Mi Account**: Pastikan Find Device sudah dimatikan dan akun sudah _logout_.
* **Hapus Enkripsi/Password:** Ubah kunci layar (PIN/Fingerprint) menjadi "None" untuk menghindari masalah akses saat proses _factory reset_.
* Jika kamu masih di posisi Custom ROM ada baiknya di kembalikan ke posisi ROM MIUI bawaan dan [_Lockbootlaoder (LBL)_](bootloader/relock-bootloader.md) dengan cara Flash menggunakan Miflash dan pilih _"Clean All and Lock"._\
  Jika pembeli ingin menggunakakan Device kamu untuk oprek saran saya Flash ke MIUI dengan Miflash dan pilih _"Clean All"_ saja agar bootloader tetap terbuka / unlock (UBL).

</details>

<details>

<summary>Fix - Find Device storage corrupt</summary>

Biasanya muncul saat setelah ganti rom dari base AOSP lalu ke MIUI, untuk solusinya bisa cek ini <i class="fa-circle-right">:circle-right:</i> [Read](troubleshooting/find-device-storage-corrupt.md)

</details>

<details>

<summary>Check File Corrupt</summary>

[Read](troubleshooting/check-file-corrupt.md)

</details>

<details>

<summary>Download Mirror dari SourceForge</summary>

[Read](troubleshooting/download-mirror-sourceforge.md)

</details>

<details>

<summary>Apa itu Play Integrity?</summary>

[Read](/broken/pages/YaNHZ9U368czqDWKCoL1)

</details>

<details>

<summary>Kenapa Play Store <em>"Device is not certified"</em>?</summary>

Ini biasanya terjadi setelah kamu _unlock bootloader_. Pastikan kamu pakai modul penyembunyi root terbaru dan pastikan status `MEETS_DEVICE_INTEGRITY` terpenuhi di Integrity Check.\
[play-integrity-fix](root/play-integrity-fix/ "mention")

</details>

<details>

<summary>Magisk vs KernelSU (fork): Mana yang lebih baik?</summary>

* **Magisk**: Lebih matang, dukungan modul sangat luas, bekerja melalui ramdisk.
* **KernelSU /** **(fork)**: Bekerja di level kernel, jauh lebih sulit dideteksi oleh aplikasi perbankan, tapi kamu butuh kernel yang kompatibel (Custom Kernel).

</details>

<details>

<summary>Apakah aman melakukan relock Bootloader di Custom ROM?</summary>

Sangat Tidak Disarankan. Melakukan _lock bootloader_ saat kamu masih pakai Custom ROM atau recovery modifikasi bisa bikin perangkat _hardbrick_. **Selalu balik ke MIUI resmi (Fastboot ROM) sebelum kamu melakukan relock.**

</details>

<details>

<summary>Apa itu TEE Broken dan apa dampaknya?</summary>

TEE (_Trusted Execution Environment_) adalah area aman di prosesor. Kalau statusnya _Broken_, biasanya fitur biometrik (sidik jari) bermasalah dan Widevine turun ke L3. Ini sering terjadi kalau partisi `persist` kamu rusak. Selengkapnya kamu bisa baca ini <i class="fa-square-right">:square-right:</i> [tee-broken.md](troubleshooting/tee-broken.md "mention")

</details>

<details>

<summary>Cara cek TEE</summary>

Download aplikasi [Momo](https://faultxcloud.github.io/fx.rn10p.docs/assets/apk/Momo_4.4.1.apk) `.apk`

Setelah download dan install lalu buka aplikasi Momo, maka nanti ada info yang di tampilkan

<div><figure><img src=".gitbook/assets/2-tee (1).jpeg" alt=""><figcaption></figcaption></figure> <figure><img src=".gitbook/assets/4-tee (1).jpeg" alt=""><figcaption></figcaption></figure></div>

</details>

<details>

<summary>Device sudah di fix TEE dan LBL (Lock Bootloader) Tapi "Device is not certified"</summary>

Ini masalah hardaware,&#x20;

**Solusi 1**: ampuh (permanen) ganti mesin (mainboard) yang masih sehat / yang belum kena masalah TEE Broken.

**Solusi 2**: Temporer device harus di root dan [Fix Play Integrity](root/play-integrity-fix/)

</details>

<details>

<summary>Kenapa Play Store "Device is not certified" padahal TEE aman? </summary>

Ini karena _Unlock Bootloader_. Walaupun TEE aman, Google tahu sistem sudah dimodifikasi. Kamu perlu pakai modul _Play Integrity Fix_ agar statusnya kembali _Certified_.

</details>

<details>

<summary>Sudah Lock Bootloader tapi tidak MEETS_STRONG_INTEGRITY? </summary>

_Strong Integrity_ butuh kondisi standar pabrik total. Kalau kamu sudah pernah modifikasi atau di Custom ROM, status ini hampir mustahil tembus karena Google mengecek kunci enkripsi di level hardware. Atau bisa karena TEE Broken.

</details>

<details>

<summary>Apakah support <i class="fa-usb-drive">:usb-drive:</i> OTG (FlashDisk/SSD/HDD)</summary>

Ya support.

</details>

<details>

<summary>Dimana saya bisa download MIUI.EU by EU Team?</summary>

[#miui](custom-rom/other-custom-rom.md#miui "mention")

</details>

<details>

<summary>Dimana saya bisa download Custom ROM untuk Redmi Note 10 Pro?</summary>

{% embed url="https://faultx.gitbook.io/rn10p-docs/custom-rom" %}

{% embed url="https://t.me/RedmiNote10ProIDUpdate" %}

</details>

<details>

<summary>Adakah portal / forum / group untuk Redmi Note 10 Pro?</summary>

[forums.md](community/forums.md "mention")

</details>

<details>

<summary>Kenapa saat charging lambat di Custom ROM base AOSP?</summary>

[charging-issues.md](troubleshooting/charging-issues.md "mention")

</details>

<details>

<summary>Mana Custom ROM yang Paling Stabil?</summary>

Custom ROM adalah proyek sukarela. Tidak ada jaminan kesempurnaan seperti software resmi pabrikan.&#x20;

Cobalah setiap ROM dan nilai sendiri, karena tidak bisa jadikan patokan orang lain. Karena setiap orang berbeda-beda menggunakan device ini.

</details>
