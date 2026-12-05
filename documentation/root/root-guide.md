# Root Guide

{% hint style="danger" %}
### Caution

* Bootloader HARUS sudah unlock
* Root berisiko (banking app, OTA, garansi,dll)
* Lakukan atas risiko sendiri
* Backup data penting (disarankan)
* Backup kernel bawaan / backup **`boot.img`** dan **`dtbo.img`**  via OrangeFox / TWRP
{% endhint %}

### Magisk / Lygisk

{% hint style="info" %}
Jika android 15 kebawah biasanya cukup rename `Magisk.apk` ke `Magisk.zip` dan install menggunakan Custom Recovery (Orangefox / TWRP)\
Lalu rename kembali `Magisk.zip` ke `Magisk.apk` dan install `Magisk.apk`, Selesai.
{% endhint %}

***

Persyaratan:

* `boot.img` = Ambil dan ekstrak `boot.img` yang berada di dalam file ROM `.zip` ke internal device kamu
* Download dan install [**Magisk**](https://github.com/topjohnwu/magisk/releases) `.apk`



Proses patch magisk `boot.img`&#x20;

<div><figure><img src="../.gitbook/assets/Screenshot_20260415-083630_Magisk.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/Screenshot_20260415-083800_Magisk.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/Screenshot_20260415-083803_Magisk.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/Screenshot_20260415-083809_Magisk.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/Screenshot_20260415-083835_Magisk.png" alt=""><figcaption></figcaption></figure></div>

Setelah proses patch selesai, dan menghasilkan file `magisk_patched-30700_Xxxxx.img` yang berhasil tersimpan di folder "**Download**".

Lanjut ke step berikutnya:

* Buka folder Download dan cari hasil patch magisk (`magisk_patched-30700_Xxxxx.img`) lalu pindahkan file tersebut ke PC
* Masuk ke mode Fastboot (**Power** + **Volume Down**) dan sambungkan device kamu ke PC
* Flash file hasil patch tersebut menggunakan CMD / Terminal dengan perintah:

{% code title="" %}
```
fastboot flash boot magisk_patched-30700_Xxxxx.img
```
{% endcode %}

<figure><img src="../.gitbook/assets/Screenshot 2026-04-15 at 08.49.29.png" alt="" width="563"><figcaption></figcaption></figure>

* Setelah proses flash, reboot device kamu
* Buka Magisk Manger, dan selesai Magisk sudah terinstall dengan benar.

<div><figure><img src="../.gitbook/assets/Screenshot_20260415-083630_Magisk-1.png" alt="" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/Screenshot_20260415-092012_Magisk-2.png" alt="" width="375"><figcaption></figcaption></figure></div>

***

### KernelSU Next

KernelSU Next (KSU Next) adalah metode root berbasis **kernel-level**, berbeda dengan Magisk yang berjalan di userspace.

{% hint style="danger" %}
### Caution

* Backup Kernel **`boot.img`** dan **`dtbo.img`** via OrangeFox / TWRP
{% endhint %}

{% hint style="info" %}
### Contoh

Menggunakan PixelOS Official

* Custom Kernel Vantom fork (Support KSU Next):  [\[AOSP\]VantomKernel-sweet-KSUN-v3.2.0-19042026.zip](https://t.me/mychannelneverdies/47)
* [KernelSU Next Manager](https://github.com/KernelSU-Next/KernelSU-Next/releases/download/v3.2.0/KernelSU_Next_v3.2.0-spoofed_33129-release.apk)
{% endhint %}

* Custom Kernel yang sudah support KernelSU Next lalu flash via OrangeFox / TWRP
* Install KernelSU Next Manager
* Done!
