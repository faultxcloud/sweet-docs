# Freeze AOSP ROM

{% hint style="danger" %}
### Caution

I am not responsible for anything happened to your device do at your own risk!
{% endhint %}

Beberapa user mengalami freeze di custom ROM base AOSP, dan solusinya adalah _Erase System Dynamic Partition_.\
Lalu Flash ulang ROM AOSP.

***

{% hint style="warning" %}
### Warning

* Pastikan PC / Laptop sudah terinstall [ADB & Fastboot Driver](../tools/adb-and-fastboot.md).
* Jangan lupa **Backup Data** karena akan menghapus semua data.
* Siapkan ROM AOSP yang akan di install.
{% endhint %}

* Reboot ke Custom Recovery (TWRP / Orangefox)
* Pilih **Reboot**
* Pilih **Fastboot**
* Open Terminal / CMD (Windows / macOS / Linux) and Run this command:&#x20;

{% code title="" %}
```
fastboot erase vendor
```
{% endcode %}

{% code title="" %}
```
fastboot erase system
```
{% endcode %}

* Flash ROM AOSP
* Done

