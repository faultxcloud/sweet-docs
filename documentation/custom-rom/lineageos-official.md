---
cover: ../.gitbook/assets/LOS-1.jpg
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

# LineageOS Official

**LineageOS** adalah Custom ROM open‑source yang dikenal karena stabilitas, keamanan, dan kesederhanaannya. ROM ini menawarkan pengalaman Android murni (AOSP) tanpa bloatware, dengan penekanan pada privasi dan kinerja yang konsisten.

Untuk Redmi Note 10 Pro / Pro Max, LineageOS menjadi pilihan populer karena:

* Ringan, stabil, dan cocok untuk penggunaan harian
* Tidak ada aplikasi bawaan yang tidak diperlukan
* Fokus pada privasi dengan fitur seperti LineageOS Privacy Guard / Permission Hub
* Dukungan komunitas besar dan update rutin

LineageOS sangat cocok bagi pengguna yang mencari pengalaman Android bersih, stabil, dan terpercaya tanpa modifikasi berlebihan.

<details>

<summary><strong>LineageOS Version and Android Mapping</strong> </summary>

* **LineageOS 23.2 / 23.0:** Android 16
* **LineageOS 22.1 / 22:** Android 15
* **LineageOS 21:** Android 14
* **LineageOS 20:** Android 13
* **LineageOS 19.1:** Android 12L
* **LineageOS 18.1:** Android 11
* **LineageOS 17.1:** Android 10
* **LineageOS 16.0:** Android 9.0
* **LineageOS 15.1:** Android 8.1&#x20;
* **LineageOS 14.1:** Android 7.1

</details>

***

{% hint style="success" icon="circle-user" %}
Maintainers

* basamaryan (Aryan)
* danielml3 (Daniel)
{% endhint %}

{% columns %}
{% column width="41.66666666666667%" %}
{% embed url="https://t.me/lineagesweet" %}
{% endcolumn %}

{% column width="58.33333333333333%" %}
{% embed url="https://xdaforums.com/t/rom-15-official-lineageos-22-for-redmi-note-10-pro-redmi-note-10-pro-max.4713978/" %}
{% endcolumn %}
{% endcolumns %}

{% columns %}
{% column %}
{% embed url="https://wiki.lineageos.org/devices/sweet/" %}
{% endcolumn %}

{% column %}

{% endcolumn %}
{% endcolumns %}

## Download

### LineageOS 23.2

{% embed url="https://download.lineageos.org/devices/sweet/builds" %}

***

## Installation guide

{% hint style="danger" %}
### Caution

* **Backup** semua data penting, karena data akan terformat (terhapus).
* **Sign out** Mi Account, Jika kamu saat ini di MIUI ROM.
* **Sign out** semua akun Google untuk menghindari **Factory Reset Protection (FRP)**.
{% endhint %}

{% hint style="success" %}
### GApps Recommendations&#x20;

[#mindthegapps](../gapps.md#mindthegapps "mention")
{% endhint %}

<details>

<summary>OrangeFox </summary>

{% hint style="warning" %}
Use LineageOS Recovery for LineageOS 23 (android 16)
{% endhint %}

For LineageOS 20 / 21 / 22.1 / 22.2 _<mark style="color:$info;">(Android 13 / 14 / 15)</mark>_

* Download & Flash [OrangeFox R11.1\_6 for LineageOS](https://github.com/basamaryan/android_device_xiaomi_sweet-TWRP/releases/download/R11.1_6/OrangeFox-R11.1_6-Unofficial-sweet.zip)
* Reboot to OrangeFox
* Flash [Broken link](/broken/pages/tOAW7l7APsPSSAValUMv "mention")
* Flash ROM
* Flash GApps: [#mindthegapps](../gapps.md#mindthegapps "mention")
* Format Data: **yes**
* Reboot system
* Done!

<i class="fa-circle-right">:circle-right:</i> [Detail instructions](installation-guide/via-orangefox.md)

</details>

<details>

<summary>ADB sideload</summary>

* Pastikan sudah terinstall [ADB & Fastboot Driver](https://faultx.gitbook.io/rn10p-docs/tools/adb-and-fastboot)
* Kabel data USB yang berkualitas (pakai bawaan lebih bagus).
* Download dan simpan di komputer File&#x20;
  * LineageOS Recovery `.img`
  * ROM `.zip`
  * GApps `.zip`

***

1. Masuk Fastboot Mode
2.  Install LineageOS Recovery `.img`

    <pre data-title=""><code>fastboot flash recovery recovery.img
    </code></pre>
3. Reboot ke Recovery
4.  Flash [Firmware](/broken/pages/tOAW7l7APsPSSAValUMv)\
    Pilih > Apply update > Apply from ADB\
    Jika muncul keterangan:

    _Signature verification failed Install anyway?_ Pilih **Yes**

    <pre data-title=""><code>adb -d sideload fw.zip
    </code></pre>
5.  Flash ROM

    <pre data-title=""><code>adb -d sideload rom.zip
    </code></pre>
6.  Flash GApps ([MindTheGapps](../gapps.md#mindthegapps))

    <pre data-title=""><code>adb -d sideload gapps.zip
    </code></pre>
7. Format Data\
   Pilih  Factory Reset > Format data / factory reset > Format data.
8. Reboot system

<i class="fa-circle-right">:circle-right:</i> [Detail instructions](installation-guide/via-adb-sideload.md)

</details>

<details>

<summary>Factory Reset Protection (FRP)</summary>

1. Boot recovery
2. Advanced -> Enable ADB
3. `adb shell wipe-frp`
4. adb reboot

</details>

<details>

<summary>Root (Optional)</summary>

[root-guide.md](../root/root-guide.md "mention")

</details>

***

## Previous Builds

### LineageOS 22.2

<table data-header-hidden><thead><tr><th width="239.720703125"></th><th></th></tr></thead><tbody><tr><td>Filename</td><td>lineage-22.2-20251009-nightly-sweet-signed.zip</td></tr><tr><td>Size</td><td>1.3 GB</td></tr><tr><td>SHA256</td><td><pre data-title=""><code>b7e8c52af3ab9a3993cb5fbe71ac522f1adb26b8516b9cba87e35638f4724694
</code></pre></td></tr><tr><td>Version</td><td>Android 15</td></tr><tr><td>Link</td><td><a href="https://b4.timschumi.net/lineage-archive/lineage-22.2-20251009-nightly-sweet-signed.zip">Download</a></td></tr></tbody></table>

### LineageOS 22.1

<table data-header-hidden><thead><tr><th width="239.720703125"></th><th></th></tr></thead><tbody><tr><td>Filename</td><td>lineage-22.1-20250410-nightly-sweet-signed.zip</td></tr><tr><td>Size</td><td>1.3 GB</td></tr><tr><td>SHA256</td><td><pre data-title=""><code>8672960a84cdc5ab1c5927a95dd213db0f627d4a56b87fdbb035bb7f66d7d0e2
</code></pre></td></tr><tr><td>Version</td><td>Android 15</td></tr><tr><td>Link</td><td><a href="https://b4.timschumi.net/lineage-archive/lineage-22.1-20250410-nightly-sweet-signed.zip">Download</a></td></tr></tbody></table>

### LineageOS 21.0&#x20;

<table data-header-hidden><thead><tr><th width="239.720703125"></th><th></th></tr></thead><tbody><tr><td>Filename</td><td>lineage-21.0-20250102-nightly-sweet-signed.zip</td></tr><tr><td>Size</td><td>1.3 GB</td></tr><tr><td>SHA256</td><td><pre data-title=""><code>e51033a41504a29606a26f3eeea0618a5718d928b2de66c7fc98ff48e74a9b1d
</code></pre></td></tr><tr><td>Version</td><td>Android 14</td></tr><tr><td>Link</td><td><a href="https://b4.timschumi.net/lineage-archive/lineage-21.0-20250102-nightly-sweet-signed.zip">Download</a></td></tr></tbody></table>

### LineageOS 20.0&#x20;

<table data-header-hidden><thead><tr><th width="239.720703125"></th><th></th></tr></thead><tbody><tr><td>Filename</td><td>lineage-20.0-20240516-nightly-sweet-signed.zip</td></tr><tr><td>Size</td><td>1.2 GB</td></tr><tr><td>SHA256</td><td><pre data-title=""><code>2da660cf44a0bd30e3d9711e4a3be63247c67dcf2a7d85b2a4bd261c7fa05042
</code></pre></td></tr><tr><td>Version</td><td>Android 13</td></tr><tr><td>Link</td><td><a href="https://b4.timschumi.net/lineage-archive/lineage-20.0-20240516-nightly-sweet-signed.zip">Download</a></td></tr></tbody></table>

***

### Archived

{% hint style="success" icon="box-archive" %}
[LineageOS Archived](archived/#lineageos-official-by-aryan--daniel)
{% endhint %}
