---
tags:
  - warning
---

# TEE Broken

## Apa Itu TEE Broken?  <a href="#apa-itu-tee-broken" id="apa-itu-tee-broken"></a>

TEE (Trusted Execution Environment) adalah bagian khusus di prosesor yang menyimpan data keamanan seperti fingerprint, Widevine, dan Play Integrity. TEE Broken berarti ruang keamanan ini rusak atau tidak berfungsi.

## Dampak TEE Broken  <a href="#dampak-tee-broken" id="dampak-tee-broken"></a>

Widevine turun ke L3 (tidak bisa streaming HD) Fingerprint gagal atau tidak bisa digunakan Play Integrity / Safety API gagal Aplikasi keamanan bermasalah.

## Penyebab Umum  <a href="#penyebab-umum" id="penyebab-umum"></a>

* Flash ROM yang tidak sesuai
* Downgrade firmware
* Partisi rusak
* Salah mem-flash keybox atau file keamanan
* Flash file `persist.img`
* Dan lain-lain

## Bisa Diperbaiki?  <a href="#bisa-diperbaiki" id="bisa-diperbaiki"></a>

Kadang bisa (melalui flash firmware atau pemulihan key),\
tapi jika rusak pada hardware TEE → tidak bisa diperbaiki kecuali ganti mainboard.

{% hint style="info" %}
Untuk cek TEE bisa menggunakan aplikasi Momo: [Download](https://faultxcloud.github.io/fx.rn10p.docs/assets/apk/Momo_4.4.1.apk)\
Android Key Attestation Test App: [Download](https://github.com/vvb2060/KeyAttestation/releases/download/v1.8.4/KeyAttestation-v1.8.4.apk)
{% endhint %}

***

## <i class="fa-rectangle-terminal">:rectangle-terminal:</i> Fix TEE Broken <a href="#fix-tee-broken" id="fix-tee-broken"></a>

{% hint style="danger" %}
**Risiko Penggunaan Keybox Leak & Lock Bootloader (LBL)**

Jika kamu menggunakan file keybox.xml dari sumber yang tidak resmi (bocor/leak) untuk memperbaiki TEE dan mengunci kembali _bootloader_ (Relock), harap perhatikan risiko berikut:

1. Pencabutan Akses (Revoked): Google menggunakan metode pengecekan Server-Side. Artinya, server Google secara rutin mencocokkan identitas file tersebut dengan database mereka. Jika file terdeteksi sebagai bocoran, Google akan langsung mencabut izinnya secara otomatis dari pusat.
2. Perangkat Tidak Tersertifikasi: Begitu akses dicabut oleh server, perangkat kamu akan langsung berstatus "Device is not certified" di Google Play Store.
3. Terjebak di Kondisi LBL: Karena kondisi _bootloader_ sudah terkunci (Locked), kamu tidak bisa lagi melakukan modifikasi sistem dengan mudah untuk memperbaikinya. Akibatnya, aplikasi perbankan, dompet digital, dan aplikasi penting lainnya (kemungkinan) tidak akan bisa digunakan secara normal kecuali _bootloader_ dibuka kembali.

Intinya: Keamanan ini dikontrol langsung oleh server Google. Meskipun hari ini terlihat aman, status sertifikasi bisa hilang kapan saja tanpa pemberitahuan jika Google memperbarui daftar blokir mereka.

Testing: **19 Juni 2024**
{% endhint %}

{% hint style="warning" %}
Rename `keybox.xml` to `sw.xml`
{% endhint %}

* Flash [Engineering ROM](../engineering-rom.md) using [MiFlash Tools](../tools/xiaomi-tools.md#miflash-tools) (flash all)
* Enable Developer Options
* Make sure the sw.xml file is located in the same folder.
*   Open CMD/Terminal and execute the command below:&#x20;

    ```
      adb root
    ```

    ```
      adb remount
    ```

    ```
      adb reboot
    ```

    ```
      adb shell mkdir -p /data/nativetest64/qti_keymaster_tests/
    ```

    ```
      adb push sw.xml /data/nativetest64/qti_keymaster_tests/
    ```

    ```
      adb shell LD_LIBRARY_PATH=/vendor/lib64/hw KmInstallKeybox /data/nativetest64/qti_keymaster_tests/sw.xml sw true
      
    ```
*   If the message says: `TEE done Installkeybox is done!` , it means it’s correct<br>

    <figure><img src="https://faultxcloud.github.io/fx.rn10p.docs/assets/images/fix-tee/6-tee.jpeg" alt=""><figcaption></figcaption></figure>
* Flash the Stock ROM MIUI using MiFlash
* Done!

<sub>_Thanks_</sub> [<sub>_chiteroman_</sub>](https://github.com/chiteroman)

***

<details>

<summary><i class="fa-camera-viewfinder">:camera-viewfinder:</i> Dokumentasi saat saya Fix TEE Broken</summary>

<div><figure><img src="../.gitbook/assets/1-tee.jpeg" alt="" width="360"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/2-tee.jpeg" alt="" width="360"><figcaption></figcaption></figure></div>

<div><figure><img src="../.gitbook/assets/3-tee.jpeg" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/4-tee.jpeg" alt=""><figcaption></figcaption></figure></div>

<div><figure><img src="../.gitbook/assets/5-tee.jpeg" alt="" width="360"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/6-tee.jpeg" alt=""><figcaption></figcaption></figure></div>

</details>

***

\
<br>
