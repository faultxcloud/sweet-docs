# TWRP

## TWRP Official

{% hint style="success" %}
[Nebrassy](https://dl.twrp.me/sweet/)

&#x20;<i class="fa-android">:android:</i> 11 - 12 | <i class="fa-file-code">:file-code:</i> .img&#x20;
{% endhint %}

| Version     | Link                                                           |
| ----------- | -------------------------------------------------------------- |
| 3.7.1\_12-0 | [Download](https://dl.twrp.me/sweet/twrp-3.7.1_12-0-sweet.img) |
| 3.7.0\_12-0 | [Download](https://dl.twrp.me/sweet/twrp-3.7.0_12-0-sweet.img) |
| 3.6.2\_11-0 | [Download](https://dl.twrp.me/sweet/twrp-3.6.2_11-0-sweet.img) |
| 3.6.1\_11-0 | [Download](https://dl.twrp.me/sweet/twrp-3.6.1_11-0-sweet.img) |
| 3.6.0\_11-0 | [Download](https://dl.twrp.me/sweet/twrp-3.6.0_11-0-sweet.img) |

***

## TWRP Unofficial

### Kewl TWRP

{% hint style="success" icon="circle-user" %}
Pulkit&#x20;

<i class="fa-android">:android:</i> 12 - 13 | <i class="fa-file-code">:file-code:</i> .img
{% endhint %}

<a href="https://sourceforge.net/projects/android-sweet/files/recovery/" class="button primary medium">Download</a>

***

### TWRP by Aryan

{% hint style="success" icon="circle-user" %}
Aryan

&#x20;<i class="fa-android">:android:</i> 12 - 13 | <i class="fa-file-code">:file-code:</i> .img
{% endhint %}

<a href="https://sourceforge.net/projects/twrp-releases/files/Sweet/" class="button primary medium">Download</a>

***

## Installation

{% hint style="info" %}
#### Note

* Bootloader sudah Terbuka (UBL).
* Siapkan PC/Laptop, kabel USB, [adb-and-fastboot.md](../tools/adb-and-fastboot.md "mention"), dan file `twrp.img` untuk Redmi Note 10 Pro (_sweet_).
{% endhint %}

***

{% stepper %}
{% step %}
### Masuk Fastboot Mode

Matikan HP. Tekan & tahan **Volume Bawah + Power** sampai muncul logo Fastboot. Hubungkan HP ke laptop.
{% endstep %}

{% step %}
### Flash via PC / Laptop

Ketik `fastboot flash recovery` (beri spasi sekali), lalu drag (seret) dan drop (lepas) file TWRP dari Windows Explorer langsung ke dalam jendela CMD. Tekan Enter.
{% endstep %}

{% step %}
### Reboot to TWRP

Setelah sukses, masuk ke TWRP dengan cara Tekan & tahan **Volume Atas + Power** sampai muncul logo TWRP
{% endstep %}
{% endstepper %}
