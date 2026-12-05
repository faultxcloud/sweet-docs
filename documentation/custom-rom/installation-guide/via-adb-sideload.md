---
description: Install LineageOS with adb sideload
---

# via adb sideload

Metode ini juga bisa digunakan saat kamu mau install/flash ROM PixelOS atau yang lain, dengan memperhatikan 2 File: ROM `.zip` dan Recovery `.img`&#x20;

Untuk ROM seperti PixelOS / _Pixel Goodies_ tidak perlu install GApps, karen sudah termasuk / _include_ di ROM-nya.

### Persiapan

{% hint style="danger" %}
### Caution

* **Backup** semua data penting, karena data akan terformat.
* **Sign out** Mi Account, Jika anda saat ini di MIUI ROM.
* **Sign out** semua akun Google untuk menghindari **FRP** _(Factory Reset Protection)_.
{% endhint %}

* Laptop/PC yang sudah terinstall [ADB & Fastboot Driver](../../tools/adb-and-fastboot.md).
* Kabel data USB yang berkualitas (pakai bawaan lebih bagus).
*   File [LineageOS Official ](https://download.lineageos.org/devices/sweet/builds)untuk `sweet`.\
    Download 2 File: **ROM `.zip`** dan **Recovery `.img`** <br>

    <figure><img src="https://faultxcloud.github.io/fx.rn10p.docs/assets/images/install-los-pict/los-download.png" alt="" width="563"><figcaption></figcaption></figure>
* File [Firmware](/broken/pages/tOAW7l7APsPSSAValUMv) .zip
* File [GApps](../../gapps.md) (opsional, karena LineageOS murni tidak ada Play Store-nya).
* File [Magisk](https://github.com/topjohnwu/Magisk/releases) (Opsional)

{% hint style="info" %}
Rename semua file `.zip` yang dibutuhkan

* File ROM: lineage-xx.x-xxxx-nightly-sweet-signed.zip <i class="fa-arrow-right">:arrow-right:</i> **rom.zip**
* File Firmware: fw\_sweet\_miui\_xxxxx\_13.0.zip <i class="fa-arrow-right">:arrow-right:</i> **fw.zip**
* GApps: MindTheGapps-15.0.0-arm64-xxxxx.zip <i class="fa-arrow-right">:arrow-right:</i> **gapps.zip**
* Magisk: Magisk.apk <i class="fa-arrow-right">:arrow-right:</i> **magisk.zip**

<img src="https://faultxcloud.github.io/fx.rn10p.docs/assets/images/install-los-pict/1-los.png" alt="" data-size="original">
{% endhint %}

{% hint style="warning" %}
Kumpulkan semua file menjadi satu folder dengan nama misal "LineageOS" agar mudah saat proses flashing.
{% endhint %}

Buka CMD / Terminal arahkan folder yang tadi kita buat “LineageOS” ke Terminal/CMD

* Ketikan perintah: `cd` spasi lalu drag & drop / Tarik folder **LineageOS** ke Terminal/CMD lalu Enter
* Ketikan `dir` Enter
*   Jika sudah seperti gambar (contoh) dibawah ini, maka lanjut ke step berikutnya.<br>

    <figure><img src="https://faultxcloud.github.io/fx.rn10p.docs/assets/images/install-los-pict/2-los.png" alt="" width="563"><figcaption></figcaption></figure>

***

## Langkah-Langkah Eksekusi

{% stepper %}
{% step %}
### Masuk ke Fastboot Mode

Matikan HP, lalu tekan **Power + Volume Bawah**.

Sampai ada keterangan **“FASTBOOT”**, lalu hubungkan device ke komputer dengan kabel USB.
{% endstep %}

{% step %}
### Verifikasi Fastboot Mode

Pastikan Device kamu sudah terhubung ke komputer dengan benar, dan masukan perintah:

{% code title="" %}
```
fastboot devices
```
{% endcode %}

Pastikan `Device ID` muncul
{% endstep %}

{% step %}
### Install Recovery

Masukkan perintah ini:

{% code title="" %}
```
fastboot flash recovery recovery.img
```
{% endcode %}

Tunggu sampai proses install recovery selesai dengan tulisan **“Done”** di terminal / CMD.
{% endstep %}

{% step %}
### Reboot ke Recovery

Reboot device ke Recovery Mode Tekan dan tahan tombol **Power + Volume Atas**.&#x20;

Saat Logo “MI” muncul langsung lepaskan tombol **Power**.

<figure><img src="https://faultxcloud.github.io/fx.rn10p.docs/assets/images/install-los-pict/los-recovery.jpeg" alt="" width="375"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Format Data

Pilih <i class="fa-arrow-right">:arrow-right:</i> **Factory Reset** <i class="fa-arrow-right">:arrow-right:</i> **Format data / factory reset** <i class="fa-arrow-right">:arrow-right:</i> **Format data.** Ini akan menghapus enkripsi dan menghapus semua file yang tersimpan di penyimpanan internal, serta memformat partisi cache device kamu (jika kamu memilikinya).
{% endstep %}

{% step %}
### Reboot ke Recovery

Reboot device ke Recovery Mode Tekan dan tahan tombol **Power + Volume Atas**.&#x20;

Saat Logo “MI” muncul langsung lepaskan tombol **Power**.
{% endstep %}

{% step %}
### Verifikasi adb sideload

Jika sudah masuk ke Recovery

Pilih <i class="fa-arrow-right">:arrow-right:</i> **Apply update** <i class="fa-arrow-right">:arrow-right:</i> **Apply from ADB**

Cek untuk memastikan ADB Sideload terdeteksi di komputer, masukkan perintah:

{% code title="" %}
```
adb devices
```
{% endcode %}

Pastikan kembali jika berhasil terdeteksi akan seperti ini hasilnya:

{% code title="" %}
```
List of devices attached
fe4afbea        sideload ← terdeteksi
```
{% endcode %}

<figure><img src="https://faultxcloud.github.io/fx.rn10p.docs/assets/images/install-los-pict/sideload.png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Flash Firmware

Masukkan perintah ini:

{% code title="" %}
```
adb -d sideload fw.zip
```
{% endcode %}

Tunggu proses install firmware berjalan, nanti akan muncul keterangan:

_Signature verification failed_\
_Install anyway?_

Pilih <i class="fa-arrow-right">:arrow-right:</i> **YES**

<figure><img src="https://faultxcloud.github.io/fx.rn10p.docs/assets/images/install-los-pict/verifiaction-los.jpeg" alt="" width="375"><figcaption></figcaption></figure>

Proses akan dilanjutkan kembali, dan jika sudah selesai proses install firmware otomatis akan kembali ke menu utama recovery.
{% endstep %}

{% step %}
### Reboot ke Recovery

Pilih **Advanced** <i class="fa-arrow-right">:arrow-right:</i> **Reboot to recovery**


{% endstep %}

{% step %}
### Flash ROM

Jika sudah masuk ke Recovery

Pilih <i class="fa-arrow-right">:arrow-right:</i> **Apply update** <i class="fa-arrow-right">:arrow-right:</i> **Apply from ADB**

Masukkan perintah ini untuk flash ROM:

{% code title="" %}
```
adb -d sideload rom.zip
```
{% endcode %}

Tunggu proses instalasi & pastikan keterangan yang ada di device seperti:

`Install completed with status 0`

Proses install rom LineageOS sudah berhasil.
{% endstep %}

{% step %}
### Flash GApps

Pilih <i class="fa-arrow-right">:arrow-right:</i> **Apply update** <i class="fa-arrow-right">:arrow-right:</i> **Apply from ADB**

Masukkan perintah ini untuk flash ROM:

{% code title="" %}
```
adb -d sideload gapps.zip
```
{% endcode %}

Tunggu proses install GApps berjalan, nanti akan muncul keterangan:

_Signature verification failed_\
_Install anyway?_

Pilih <i class="fa-arrow-right">:arrow-right:</i> **YES**

Proses akan dilanjutkan kembali, dan jika sudah selesai proses install GApps otomatis akan kembali ke menu utama recovery.
{% endstep %}

{% step %}
### Install Magisk (Optional)

Caranya sama seperti flash GApps diatas
{% endstep %}

{% step %}
### Format Data

Pilih <i class="fa-arrow-right">:arrow-right:</i> **Factory Reset** <i class="fa-arrow-right">:arrow-right:</i> **Format data / factory reset** <i class="fa-arrow-right">:arrow-right:</i> **Format data.**&#x20;
{% endstep %}

{% step %}
### Reboot

Pilih **Reboot system now** untuk booting ke LineageOS.
{% endstep %}
{% endstepper %}

***







