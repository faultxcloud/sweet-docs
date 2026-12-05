---
description: Umumnya untuk flash ROM langkahnya seperti ini
---

# via OrangeFox

{% hint style="danger" %}
### Caution

* **Backup** semua data penting, karena data akan terformat.
* **Sign out** Mi Account, Jika anda saat ini di MIUI ROM.
* **Sign out** semua akun Google untuk menghindari **FRP** _(Factory Reset Protection)_.
{% endhint %}

{% hint style="info" %}
_<mark style="color:$info;">Disarankan jika kamu ingin install PixelOS Official & LineageOS Official (Android 16) menggunakan Recovery bawaan PixelOS Recovery / LineageOS Recovery).</mark>_
{% endhint %}

***

## Clean Flash

{% stepper %}
{% step %}
#### Masuk ke Recovery

Matikan HP kamu, lalu tekan dan tahan tombol **Power + Volume** Atas sampai muncul logo OrangeFox.
{% endstep %}

{% step %}
#### Format Data&#x20;

Agar sistem baru bisa terbaca dengan benar:

* Kembali ke menu Wipe.
* Pilih tab Format Data.
* Ketik `yes` lalu tekan centang/enter. _(Ingat: Ini akan menghapus semua file di memori internalmu!)_
{% endstep %}

{% step %}
#### Reboot ke Recovery

Setelah Format Data selesai, kamu Reboot lagi ke Recovery
{% endstep %}

{% step %}
#### Flash Firmware & ROM

* Masuk ke menu Files (ikon folder).
* Cari dan pilih file Firmware `.zip` (jika kamu belum update ke firmware terbaru), lalu swipe untuk flash.
* Setelah selesai, kembali dan pilih file ROM `.zip`.
* Swipe untuk install dan tunggu sampai prosesnya selesai.
{% endstep %}

{% step %}
#### Format Data

Agar sistem baru bisa terbaca dengan benar:

* Kembali ke menu Wipe.
* Pilih tab Format Data.
* Ketik `yes` lalu tekan centang/enter. _(Ingat: Ini akan menghapus semua file di memori internalmu!)_
{% endstep %}

{% step %}
#### Reboot System

* Setelah format selesai, pilih Reboot System.
* Booting pertama biasanya memakan waktu 2–5 menit. Tunggu sampai muncul logo setup Google.
{% endstep %}
{% endstepper %}

***

## Dirty Flash (Update)

{% stepper %}
{% step %}
#### Masuk ke Recovery

Matikan HP kamu, lalu tekan dan tahan tombol **Power + Volume** Atas sampai muncul logo OrangeFox.
{% endstep %}

{% step %}
#### Flash ROM

* Masuk ke menu Files (ikon folder).
* Cari dan pilih file ROM `.zip` , lalu swipe untuk flash.
* Tunggu sampai prosesnya selesai.
{% endstep %}

{% step %}
#### Reboot System

* Setelah Install selesai, pilih Reboot System.
* Booting pertama biasanya memakan waktu 2–5 menit.&#x20;
{% endstep %}
{% endstepper %}
