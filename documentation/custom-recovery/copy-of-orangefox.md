---
hidden: true
tags:
  - latest
---

# Copy of OrangeFox

## OrangeFox Official

{% hint style="success" icon="circle-user" %}
Mostafameesr

[XDA](https://xdaforums.com/t/recovery-12-16-official-orangefox-recovery-project-for-redmi-note-10-pro-sweet.4785214/) • [Support](https://t.me/ProjectNeom_Support)
{% endhint %}

### R12.x.x

{% hint style="info" %}
You must flash the zip file for this release; do not just flash the recovery image in the zip file.
{% endhint %}

Support android: 12 - 17

* Full support for Android 12, 13, 14, 15, 16, and 17 Decryption.
* Universal File System Support: Fully supports both EROFS and EXT4 partitions.
* Supports MIUI / HyperOS OTA updates.

<details>

<summary>Installation Instructions</summary>

If you are on stock recovery or fastboot:\
1\. Download the `recovery.img` file.\
2\. Reboot your device to fastboot mode.\
3\. Open CMD/Terminal and run:&#x20;

{% code title="" %}
```
fastboot flash recovery recovery.img
```
{% endcode %}

4\. Reboot to recovery:&#x20;

{% code title="" %}
```
fastboot reboot recovery
```
{% endcode %}

If you already have a custom recovery (TWRP/OrangeFox):\
1\. Download the OrangeFox `.zip` file.\
2\. Flash it exactly like a normal ROM zip.\
3\. The device will automatically reboot into the new OrangeFox recovery.

</details>

<a href="https://orangefox.download/device/61e6c2efeff912e9c6328516" class="button primary medium">Download OrangeFox R12.x.x</a>

***

## OrangeFox Unofficial

{% hint style="success" icon="circle-user" %}
[Aryan](https://github.com/basamaryan/android_device_xiaomi_sweet-TWRP/releases/tag/R11.1_7)
{% endhint %}

### R11.1\_7

{% hint style="info" %}
**Changelog:**\
• Synced the latest OrangeFox sources\
• Updated the Magisk addon to v27.0\
• Cleaned-up and enabled some new OrangeFox settings\
• Updated the kernel
{% endhint %}

<a href="https://github.com/basamaryan/android_device_xiaomi_sweet-TWRP/releases/download/R11.1_7/OrangeFox-R11.1_7-Unofficial-sweet-EROFSCompression.zip" class="button primary medium">Download R11.1_7 (EROFSCompression)</a>

***

### R11.1\_6

{% hint style="info" %}
**Changelog:**\
• Synced the latest OrangeFox source\
• Added support for Android 14 decryption\
• Fixed an issue where some apps had issues with the storage permission
{% endhint %}

| R11.1\_6 (PixelOS Official) | SDcardFS deprecated, FUSE passthrough, EROFS, and F2FS compression. | [Downlaod](https://github.com/basamaryan/android_device_xiaomi_sweet-TWRP/releases/download/R11.1_6/OrangeFox-R11.1_6-Unofficial-sweet-EROFSCompression.zip) |
| --------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R11.1\_6 (MIUI / crDroid)   | MIUI / custom ROMs like crDroid (official)                          | [Download](https://github.com/basamaryan/android_device_xiaomi_sweet-TWRP/releases/download/R11.1_6/OrangeFox-R11.1_6-Unofficial-sweet-MIUI.zip)             |
| R11.1\_6 (LineageOS)        | (LineageOS Official) SDcardFS deprecated and FUSE passthrough.      | [Download](https://github.com/basamaryan/android_device_xiaomi_sweet-TWRP/releases/download/R11.1_6/OrangeFox-R11.1_6-Unofficial-sweet.zip)                  |

#### Archive (Aryan)

{% embed url="https://github.com/basamaryan/android_device_xiaomi_sweet-TWRP/releases/" %}

{% embed url="https://sourceforge.net/projects/orangefox-releases/files/sweet/" %}

***

## Installation

{% hint style="danger" %}
Selalu **backup** data penting! menghindari dari hal yang tidak diinginkan.
{% endhint %}

### Persiapan Awal  <a href="#persiapan-awal" id="persiapan-awal"></a>

Sebelum memulai, pastikan kamu sudah menyiapkan hal-hal berikut:

* Bootloader Terbuka (Unlocked): Pastikan statusnya sudah <mark style="color:$primary;">**Unlocked**</mark>.
* PC / Laptop dan kabel  USB original yang sehat.
* [Driver ADB & Fastboot](../tools/adb-and-fastboot.md): Terinstal di PC / Laptop.&#x20;
* File TWRP : [Download](twrp.md)
* File OrangeFox OrangeFox `.zip`&#x20;
  * Jika kamu tetap ingin menggunakan MIUI gunakan OrangeFox R12.x.x / OrangeFox\_R11.1\_6-MIUI by Aryan
* Baterai: Minimal  50% untuk menghindari mati mendadak.

***

{% stepper %}
{% step %}
### Persiapan File&#x20;

* Copy file `.zip` OrangeFox yang utuh ke dalam MicroSD atau Penyimpanan Internal HP kamu.
* Pastikan file TWRP sudah di download.
{% endstep %}

{% step %}
### Masuk ke Mode Fastboot&#x20;

* Matikan Redmi Note 10 Pro kamu.
* Tekan dan tahan **Tombol Power** + **Volume Bawah** secara bersamaan sampai muncul logo kelinci Mi (Fastboot).
* Hubungkan HP ke PC / Laptop menggunakan kabel USB.
{% endstep %}

{% step %}
### Flash Recovery melalui PC&#x20;

1. Buka CMD / **Command Prompt**&#x20;
2.  Cek apakah perangkat terdeteksi dengan mengetik: _(Jika muncul kode angka / huruf, berarti terkoneksi)._<br>

    <pre data-title=""><code> fastboot devices
    </code></pre>
3.  Ketik perintah berikut untuk memasang recovery: \
    _&#x44;rag & Drop / tarik file twrp.img ke cmd setelah perintah: fastboot flash recovery. hasilnya akan seperti di bawah ini (pastikan spasinya perhatiin!)_

    <pre data-title=""><code>fastboot flash recovery twrp-x.x.x_xx-x-sweet.img
    </code></pre>
4. Setelah selesai (muncul tulisan Finished), jangan langsung restart. Kamu harus masuk ke recovery secara manual.
{% endstep %}

{% step %}
### Booting ke OrangeFox&#x20;

* Tekan dan tahan **Tombol Power** + **Volume Atas** pada HP.
* Segera setelah logo MI muncul, lepas tombol Power tetapi tetap tahan **Volume Atas** sampai logo TWRP muncul.

Jika tidak bisa masuk TWRP, coba kamu langsung boot ke TWRP dengan perintah seperti ini: _(Drag & Drop file twrp.img ke cmd)_

```
fastboot boot twrp-x.x.x_xx-x-sweet.img
```

_Otomatis hp akan reboot dan masuk ke TWRP._
{% endstep %}

{% step %}
### Flash OrangeFox&#x20;

Agar OrangeFox tidak hilang/agar permanen (tertimpa recovery bawaan) saat HP dinyalakan, kamu harus melakukan flash file zip-nya di dalam OrangeFox:

1. Di menu OrangeFox, cari file `.zip` OrangeFox yang kamu copy tadi di penyimpanan internal/MicroSD.
2. Pilih file tersebut, lalu **Swipe to Install**.
3. OrangeFox akan menginstal dirinya sendiri dan otomatis melakukan _reboot_ kembali ke recovery.
4. Setelah masuk kembali ke OrangeFox, pilih menu **Reboot > System**.
5. Done!
{% endstep %}
{% endstepper %}
