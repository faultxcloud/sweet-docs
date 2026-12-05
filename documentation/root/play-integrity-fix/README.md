---
layout:
  width: default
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
---

# Play Integrity Fix

{% hint style="info" %}
## Notes

Tutorial ini dibuat untuk tujuan edukasi dan testing.

Gunakan dengan bijak dan pahami risiko penggunaan root pada perangkat Android.
{% endhint %}

## Play Integrity Fix (Magisk & KSU Next)

**Play Integrity** adalah sistem keamanan dari Google yang digunakan untuk memverifikasi apakah perangkat Android dalam kondisi aman, tidak dimodifikasi, dan memenuhi standar keamanan tertentu.

Root, unlocked bootloader, dan custom ROM biasanya menyebabkan device gagal verifikasi ini.

{% hint style="info" %}
#### Perlu dipahami

“Play Integrity Fix” adalah metode **bypass / spoofing**, bukan perbaikan sistem secara resmi.
{% endhint %}

<details>

<summary>Play Integrity Levels</summary>

*   **`MEETS_BASIC_INTEGRITY`**&#x20;

    Perangkat lulus pengecekan integritas dasar. Artinya, sistem tidak terdeteksi sebagai emulator dan tidak memiliki tanda-tanda manipulasi ringan (seperti tool debugging yang aktif).
*   **`MEETS_DEVICE_INTEGRITY`**&#x20;

    Target Utama. Menunjukkan perangkat menjalankan Android yang memiliki sertifikasi Google (GMS) dan memenuhi persyaratan kompatibilitas Android.
*   **`MEETS_STRONG_INTEGRITY`**&#x20;

    Perangkat memiliki perlindungan berbasis perangkat keras (seperti _Trusted Execution Environment_ atau _Secure Element_). Sangat sulit ditembus jika _bootloader_ dalam kondisi terbuka (_unlocked_).

</details>

***

### Update

{% hint style="info" %}
Android 10+ (SDK 29) is required
{% endhint %}

Pakai modul [AlwaysStrong](https://gitlab.com/Evokerr/AlwaysStrong) support Magisk, KSU/KSU (fork).

* Install Zygisk: [Zygisk Next](https://github.com/Dr-TSNG/ZygiskNext) / [ReZygisk](https://github.com/PerformanC/ReZygisk) / [NeoZygisk](https://github.com/JingMatrix/NeoZygisk) _(Pilih salah satu)._
* Download file ZIP terbaru dari bagian [**Releases**](https://gitlab.com/Evokerr/AlwaysStrong/-/releases). _(Pilih `AlwaysStrong-<ver>.zip`)_
* Flash file tersebut dan reboot.
* Buka Modul dan tap **Action** <i class="fa-play">:play:</i>
* Setelah itu cek atau [Verifikasi via Play Store (Tanpa App Tambahan)](./#verifikasi-via-play-store-tanpa-app-tambahan) <i class="fa-circle-down">:circle-down:</i>.

***

### Magisk

* Install module [ReZygisk](https://github.com/PerformanC/ReZygisk/releases/latest) _<mark style="color:$info;">(ReZygisk-vX.X.X-rc.X-release.zip)</mark>_
* Install module [Play Integrity Inject](https://github.com/KOWX712/PlayIntegrityFix/releases/latest) _<mark style="color:$info;">(PlayIntegrityFix\_vX.X-inject-s.zip)</mark>_ or [Play Integrity Fork](https://github.com/osm0sis/PlayIntegrityFork/releases/latest) _<mark style="color:$info;">(PlayIntegrityFork-v16.zip)</mark>_
* Install module [Tricky Store](https://github.com/5ec1cff/TrickyStore/releases/latest) _<mark style="color:$info;">(Tricky-Store-vX.X.X-XXX-XXXXXXX-release.zip)</mark>_
* Install module [Yurikey Manager](https://github.com/Yurii0307/yurikey/releases/latest) _<mark style="color:$info;">(Yurikey-vX.X.X.signed.zip)</mark>_
* Reboot
* Open Magisk manager > Modules > tap - Yurikey Mager > start/run
* Clear "Data" Play Store & Play Service
* Reboot
* Done!

***

### KernelSU Next

{% hint style="warning" %}
#### Warning

Pastikan kamu sudah menggunakan Custom Kernel yang sudah support **KernelSU Next.**
{% endhint %}

* Install KernelSU Next `.apk`
* Open KernelSU
* Install module [ReZygisk](https://github.com/PerformanC/ReZygisk/releases/latest) _<mark style="color:$info;">(ReZygisk-vX.X.X-rc.X-release.zip)</mark>_
* Install module [Play Integrity Inject](https://github.com/KOWX712/PlayIntegrityFix/releases/latest) _<mark style="color:$info;">(PlayIntegrityFix\_vX.X-inject-s.zip)</mark>_ or [Play Integrity Fork](https://github.com/osm0sis/PlayIntegrityFork/releases/latest) _<mark style="color:$info;">(PlayIntegrityFork-v16.zip)</mark>_
* Install module [Tricky Store](https://github.com/5ec1cff/TrickyStore/releases/latest) _<mark style="color:$info;">(Tricky-Store-vX.X.X-XXX-XXXXXXX-release.zip)</mark>_
* Install module [Yurikey Manager](https://github.com/Yurii0307/yurikey/releases/latest) _<mark style="color:$info;">(Yurikey-vX.X.X.signed.zip)</mark>_
* Reboot
* Open KSU manager > Modules > tap - Yurikey Mager > start/run
* Done!

***

<div><figure><img src="../../.gitbook/assets/Key Attestation.png" alt="" width="375"><figcaption><p>Android Key Attestation Test App - <a href="https://github.com/vvb2060/KeyAttestation/releases">Download</a></p></figcaption></figure> <figure><img src="../../.gitbook/assets/Screenshot_20260511-145150_Google Play Store.png" alt="" width="375"><figcaption><p>Play Integrity from Play Store</p></figcaption></figure></div>

***

## Verifikasi via Play Store (Tanpa App Tambahan)

Kamu juga bisa cek langsung dari **Play Store Developer Options**.

#### Cara Cek

{% stepper %}
{% step %}
#### Buka Play Store

Lalu pilih **Profile picture**.

<figure><img src="../../.gitbook/assets/ps1.png" alt="" width="375"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Pilih Settings

Scroll kebawah dan pilih **Settings**.

<figure><img src="../../.gitbook/assets/ps2.png" alt="" width="375"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Buka About

Tap **Play Store version** beberapa kali sampai **Developer mode aktif.**

Sampai muncul pesan, _**"You are now a developer!"**._

<figure><img src="../../.gitbook/assets/ps3.png" alt="" width="375"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Buka General

<figure><img src="../../.gitbook/assets/ps4.png" alt="" width="375"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Developer options

Masuk ke **Developer options**&#x20;

<figure><img src="../../.gitbook/assets/ps5.png" alt="" width="375"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Check Integrity

Pilih **Check Integrity** dan akan muncul **Play Integrity.**&#x20;

<div><figure><img src="../../.gitbook/assets/ps6.png" alt="" width="375"><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/ps7.png" alt="" width="375"><figcaption></figcaption></figure></div>
{% endstep %}
{% endstepper %}
