---
cover: ../.gitbook/assets/pos-1.jpg
coverY: 0
layout:
  width: default
  cover:
    visible: true
    size: full
    mask: none
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
tags:
  - latest
---

# PixelOS Official

**PixelOS** adalah Custom ROM berbasis Android yang menawarkan pengalaman bersih ala Google Pixel ringan, cepat, stabil, dan bebas bloatware. ROM ini menjadi pilihan populer untuk Redmi Note 10 Pro / Pro Max karena performanya yang halus, desain minimalis, serta optimasi sistem yang baik.

PixelOS cocok untuk pengguna yang menginginkan:

* Tampilan dan pengalaman seperti Google Pixel
* Performa yang lebih ringan dibanding MIUI
* Sistem bebas iklan dan aplikasi bawaan
* ROM stabil untuk penggunaan harian

***

{% hint style="success" icon="circle-user" %}
Maintainer

* Aryan
* Zohaib
{% endhint %}

{% columns %}
{% column %}
{% embed url="https://t.me/aryanschat" %}
Support Group
{% endembed %}
{% endcolumn %}

{% column %}
{% embed url="https://pixelos.net/download/sweet" %}
PixelOS Web
{% endembed %}
{% endcolumn %}
{% endcolumns %}

{% columns %}
{% column %}
{% embed url="https://blog.pixelos.net/" %}
PixelOS Docs
{% endembed %}
{% endcolumn %}

{% column %}
{% embed url="https://blog.pixelos.net/docs/resources/Screenshots" %}
Screenshot PixelOS
{% endembed %}
{% endcolumn %}
{% endcolumns %}

{% embed url="https://paypal.me/whyredfire" %}
Help keep PixelOS active by donating. Any amount is appreciated.
{% endembed %}

***

## **Download Latest**

{% hint style="warning" %}
Untuk **PixelOS android 16** di sarankan untuk install menggunakan **PixelOS Recovery.**
{% endhint %}

{% columns %}
{% column %}
{% embed url="https://pixelos.net/download/sweet" %}
Download Latest Build (QPR2)
{% endembed %}
{% endcolumn %}

{% column %}

{% endcolumn %}
{% endcolumns %}

***

### Installation Guide

{% hint style="danger" %}
### Caution

* **Backup** semua data penting, karena data akan terformat.
* **Sign out** Mi Account, Jika anda saat ini di MIUI ROM.
* **Sign out** semua akun Google untuk menghindari _Factory Reset Protection_ _(FRP)_.
* **Tidak perlu flash GApps,** Karena PixelOS sudah include GApps.
{% endhint %}

{% hint style="info" %}
#### Note

**PixelOS Android 16** disarankan untuk install menggunakan <i class="fa-circle-right">:circle-right:</i> [**PixelOS Recovery**](https://sourceforge.net/projects/pixelos-releases/files/sixteen/sweet/recovery/)

Pastikan PixelOS Recovery `.img` sesuai tanggal Build ROM-nya.\
Contoh: Build **20260102**

* PixelOS Recovery: recovery-sweet\_**20260102**\_1012.img
* PixelOS ROM: PixelOS\_sweet-16.1-**20260102**-1012.zip
{% endhint %}

<details>

<summary>Clean Install (Android 16 - QPR2)</summary>

Untuk saat ini Install via sideload dan Update menggunakan PixelOS Recovery masih bug. Jadi pastikan kamu pakai **SDCard** untuk simpan file ROM, Firmware dan PixelOS Recovery.

* **Flash PixelOS Recovery** `.img`\
  Bisa Flash via OrangeFox / TWRP dan pastikan pilih _"Recovery"._
* **Reboot ke Recovery**\
  Setelah flash Recovery, Reboot ke Recovery.
* **Flash** [**Firmware**](/broken/pages/tOAW7l7APsPSSAValUMv)\
  Apply update <i class="fa-circle-arrow-right">:circle-arrow-right:</i> Choose from SDCard <i class="fa-circle-arrow-right">:circle-arrow-right:</i> Pilih Firmware `.zip` dan tunggu proses sampai selesai.
* **Flash ROM**\
  Apply update <i class="fa-circle-arrow-right">:circle-arrow-right:</i> Choose from SDCard <i class="fa-circle-arrow-right">:circle-arrow-right:</i> Pilih ROM `.zip` dan tunggu proses sampai selesai.
* **Format Data**\
  Pilih Factory reset <i class="fa-circle-arrow-right">:circle-arrow-right:</i> Format data / factory reset <i class="fa-circle-arrow-right">:circle-arrow-right:</i> Format data.\
  Setelah Format data selesai, kembali ke menu utama.
* **Reboot**\
  Pilih Reboot system now.

</details>

<details>

<summary>OrangeFox</summary>

<i class="fa-circle-right">:circle-right:</i> [OrangeFox **R11.1\_7**](https://github.com/basamaryan/android_device_xiaomi_sweet-TWRP/releases/download/R11.1_7/OrangeFox-R11.1_7-Unofficial-sweet-EROFSCompression.zip) for PixelOS Android 15 / 14 / 13

<i class="fa-circle-right">:circle-right:</i> [Orangefox **R11.1\_3**](https://onboardcloud.dl.sourceforge.net/project/orangefox-releases/sweet/04122023/OrangeFox-R11.1_3-Unofficial-sweet.zip) for PixelOS Android 12

***

* Reboot Recovery
* Flash [Firmware](https://faultx.gitbook.io/rn10p-docs/firmware/firmware-only)
* Flash ROM
* Format Data: **yes**
* Reboot system

</details>

<details>

<summary>ADB sideload</summary>

File yang harus di download dan simpan di laptop / PC:

* PixelOS ROM
* PixelOS Recovery `recovery-sweet_xxxxxxxx_xxxx.img`
* [adb-and-fastboot.md](../tools/adb-and-fastboot.md "mention")
* [Broken link](/broken/pages/tOAW7l7APsPSSAValUMv "mention")

***

<img src="https://faultxcloud.github.io/fx.rn10p.docs/assets/images/install-pos.png" alt="" width="563">

1. **Masuk Fastboot Mode**
   * Matikan HP
   * Tekan **Power + Volume Down**
   * Muncul tulisan FASTBOOT
2. **Install PixelOS Recovery**
   * Sambungkan HP ke laptop
   *   Buka CMD / Terminal, Lalu ketik perintah: _<mark style="color:$info;">device akan masuk PixelOS Recovery</mark>_<br>

       <pre data-title=""><code> fastboot flash recovery recovery.img
       </code></pre>

       <pre data-title=""><code> fastboot reboot recovery
       </code></pre>


   * Jika tidak otomatis masuk Recovery, tekan dan tahan tombol **Volume Up + tombol Power** sampai masuk Pixel Recovery.
3. **Flash MIUI 14 Firmware**
   * Di Recovery → pilih Apply update
   * Pilih **Apply from ADB**
   *   Di CMD / Terminal, ketik perintah:<br>

       <pre data-title=""><code> adb sideload firmware.zip
       </code></pre>
   * Tunggu proses install firmware berjalan, nanti akan muncul keterangan: \
     _&#x53;ignature verification failed_ _Install anyway?_
   * Pilih: **yes**
4. **Install ROM PixelOS**
   * Di Recovery → pilih Apply update
   * Pilih **Apply from ADB**
   *   Di CMD / Terminal, ketik:

       ```
       adb sideload PixelOS_sweet-xx.x-xxxxxxxx-xxx.zip
       ```

       Tunggu sampai 100%
5. **Format Data**
   * Saat proses install ROM sudah selesai, otomatis kembali ke menu utama recovery
   * Pilih Factory reset ➜ Format data / factory reset ➜ Format data
   * Jika sudah selesai Format Data, kembali ke menu utama reocevery
6. **Reboot**
   * Pilih Reboot system now.
   * Boot pertama 5–10 menit (sabar)
   * 🎉 PixelOS berhasil terinstall!

</details>

<details>

<summary>Dirty Flash / Update</summary>

1. Reboot Recovery
2. Flash ROM
3. Reboot system

</details>

<details>

<summary>Root <em><mark style="color:$info;">(Optional)</mark></em></summary>

[root-guide.md](../root/root-guide.md "mention")

</details>

<details>

<summary><i class="fa-seal-exclamation" style="color:yellow;">:seal-exclamation:</i> Manual update <em><mark style="color:$info;">(PixelOS Android 16)</mark></em></summary>

Untuk saat ini PixelOS Android 16 jika saat kamu update ROM error, kamu bisa update melalui dengan cara manual. Dan pastikan file ROM `.zip` disimpan di SDCard.

* Reboot to Recovery
* Apply update
* Choose from SDCard
* Pilih ROM `.zip` dan tunggu proses update ROM sampai selesai
* Reboot system now

</details>

***

## Previous Builds <a href="#previous-builds" id="previous-builds"></a>

### Android 16 (QPR1)

<table data-header-hidden><thead><tr><th></th><th></th></tr></thead><tbody><tr><td>Filename</td><td>PixelOS_sweet-16.1-20260114-2140.zip</td></tr><tr><td>Size</td><td>2.8 GB</td></tr><tr><td>MD5</td><td><p></p><pre><code>34b5785d590bc9cdfe6aa8f672f297ae
</code></pre></td></tr><tr><td>Build</td><td>2026-01-14</td></tr><tr><td>ROM</td><td><a href="https://sourceforge.net/projects/pixelos-releases/files/sixteen/sweet/PixelOS_sweet-16.1-20260114-2140.zip/download">Download</a></td></tr><tr><td>Recovery</td><td><a href="https://sourceforge.net/projects/pixelos-releases/files/sixteen/sweet/recovery/recovery-sweet_20260114_2140.img/download">Download</a> <mark style="color:$info;"><code>.img</code></mark></td></tr></tbody></table>

<i class="fa-box-archive">:box-archive:</i> [Previous Builds](https://sourceforge.net/projects/pixelos-releases/files/sixteen/sweet/)

***

### Android 15

<table data-header-hidden><thead><tr><th></th><th></th></tr></thead><tbody><tr><td>Filename</td><td>PixelOS_sweet-15.0-20250517-1357.zip</td></tr><tr><td>Size</td><td>2.6 GB</td></tr><tr><td>MD5</td><td><p></p><pre><code>9d9fdde18e524b033c027a14e2ac7e94
</code></pre></td></tr><tr><td>Build</td><td>2025-05-17</td></tr><tr><td>Download</td><td><a href="https://drive.usercontent.google.com/download?id=1YpuDEUgbP3y5iylS7z2PY7Fld28ALVlD&#x26;export=download">Latest version</a></td></tr></tbody></table>

<i class="fa-box-archive">:box-archive:</i> [Previous Builds](https://sourceforge.net/projects/pixelos-releases/files/fifteen/sweet/)

***

### Android 14

<table data-header-hidden><thead><tr><th></th><th></th></tr></thead><tbody><tr><td>Filename</td><td>PixelOS_sweet-14.0-20241026-0519.zip</td></tr><tr><td>Size</td><td>2.28 GB</td></tr><tr><td>MD5</td><td><pre data-title=""><code>e0c6e5913373c4bd4f403a99d6bf539a
</code></pre></td></tr><tr><td>Build</td><td>2024-10-26</td></tr><tr><td>Download</td><td><a href="https://drive.google.com/file/d/1xsrzvqmIC6cbAcMYiAV2P9A8AiUbPi5L/view?usp=sharing">Latest version</a></td></tr></tbody></table>

<i class="fa-box-archive">:box-archive:</i> [Previous Builds](https://sourceforge.net/projects/pixelos-releases/files/fourteen/sweet/)

***

### Android 13

<table data-header-hidden><thead><tr><th></th><th></th></tr></thead><tbody><tr><td>Filename</td><td>PixelOS_sweet-13.0-20230831-0536.zip</td></tr><tr><td>Size</td><td>1.91 GB</td></tr><tr><td>MD5</td><td><pre data-title=""><code>d4211e74fd672c5a4c751bda67ea1ec6
</code></pre></td></tr><tr><td>Build</td><td>2023-08-31</td></tr><tr><td>Download</td><td><a href="https://drive.usercontent.google.com/download?id=1RN0J4NZbcHDjpgi5OyZGEB1bW0qIDe7G&#x26;export=download">Latest version</a></td></tr></tbody></table>

<i class="fa-box-archive">:box-archive:</i> [Previous Builds](https://sourceforge.net/projects/pixelos-releases/files/thirteen/sweet/)

***

### Android 12.1

<table data-header-hidden><thead><tr><th></th><th></th></tr></thead><tbody><tr><td>Filename</td><td>PixelOS_sweet-12.1-20220812-0031.zip</td></tr><tr><td>Size</td><td>1.95 GB</td></tr><tr><td>MD5</td><td><pre data-title=""><code>ce4895f8a3cf2af7fd5b659986fea5ce
</code></pre></td></tr><tr><td>Build</td><td>2022-08-12</td></tr><tr><td>Download</td><td><a href="https://drive.usercontent.google.com/download?id=1CKOi4UePbGp-jtL7-F02aKPyQAQDfwR7&#x26;export=download">Latest version</a></td></tr></tbody></table>

<i class="fa-box-archive">:box-archive:</i> [Previous Builds](https://sourceforge.net/projects/pixelos-releases/files/twelve/sweet/)
