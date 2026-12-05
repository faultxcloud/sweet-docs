# Debloat

## Apa Itu Debloat?  <a href="#apa-itu-debloat" id="apa-itu-debloat"></a>

**Debloat** adalah proses menghapus atau menonaktifkan aplikasi bawaan (bloatware) yang dianggap tidak perlu oleh pengguna.\
**Bloatware** biasanya berasal dari pabrikan, operator, atau aplikasi sistem yang jarang dipakai namun memakan ruang penyimpanan, RAM, dan sumber daya.

Debloat bertujuan membuat perangkat lebih ringan, lebih cepat, dan lebih hemat baterai.

## Keuntungan Debloat  <a href="#keuntungan-debloat" id="keuntungan-debloat"></a>

* Mengurangi penggunaan RAM
* Memperbaiki performa perangkat
* Menghemat baterai
* Mengurangi notifikasi dan proses latar belakang

## Risiko Debloat  <a href="#risiko-debloat" id="risiko-debloat"></a>

Menghapus aplikasi penting dapat menyebabkan error Fitur tertentu mungkin berhenti berfungsi Jika dilakukan tanpa pengetahuan, bisa menyebabkan sistem tidak stabil

## Kesimpulan  <a href="#kesimpulan" id="kesimpulan"></a>

Debloat adalah cara untuk menghilangkan aplikasi bawaan yang tidak diperlukan, sehingga sistem menjadi lebih ringan. Namun, harus berhati-hati karena beberapa aplikasi sistem penting tidak boleh dihapus.

***

{% hint style="danger" %}
I am not responsible for anything happened to your device do at your own risk!

***

Saya tidak bertanggung jawab atas apapun yang terjadi pada perangkat kamu, lakukan dengan risiko kamu sendiri!
{% endhint %}

## Menggunakan Tools

{% hint style="success" %}
Pastikan _Developer Options_ sudah aktif.
{% endhint %}

### XiaomiADBFastbootTools

**Requirement:**

* Install JDK for run `.jar`  (Windows, Mac, Linux): [**Download**](https://www.oracle.com/asean/java/technologies/downloads/)
* Adb Driver:

<details>

<summary><i class="fa-apple">:apple:</i> macOS</summary>

* Install [Homebrew](https://brew.sh/)
*   Install _Android platform tools_<br>

    ```
    brew install android-platform-tools
    ```

</details>

<details>

<summary><i class="fa-linux">:linux:</i> Linux</summary>

Install _Android platform tools_ on your PC :

Debian Base:

```
sudo apt install android-sdk-platform-tools
```

Arch-Linux Base:

```
sudo pacman -S android-tools
```

Red Hat Base:

```
sudo yum install android-tools
```

OpenSUSE Base:

```
sudo zypper install android-tools
```

</details>

<details>

<summary><i class="fa-microsoft">:microsoft:</i> Windows</summary>

[adb-and-fastboot.md](adb-and-fastboot.md "mention")

</details>

<a href="https://cloud03.faultx.workers.dev/1:/XiaomiADBFastbootTools/XiaomiADBFastbootTools.jar?a=view" class="button primary medium" data-icon="arrow-down-to-bracket">Download</a><a href="https://www.mediafire.com/file/gm6bo0pu5sf1w25/XiaomiADBFastbootTools.zip/file" class="button primary medium">Mirror</a>

<figure><img src="https://faultxcloud.github.io/fx.rn10p.docs/assets/images/xiaomi-adb-fastboot-tools.png" alt=""><figcaption></figcaption></figure>

***

### Universal Android Debloater GUI

Install ADB:

<details>

<summary><i class="fa-apple">:apple:</i> macOS</summary>

* Install [Homebrew](https://brew.sh/)
*   Install _Android platform tools_<br>

    ```
    brew install android-platform-tools
    ```

</details>

<details>

<summary><i class="fa-linux">:linux:</i> Linux</summary>

Install _Android platform tools_ on your PC :

Debian Base:

```
sudo apt install android-sdk-platform-tools
```

Arch-Linux Base:

```
sudo pacman -S android-tools
```

Red Hat Base:

```
sudo yum install android-tools
```

OpenSUSE Base:

```
sudo zypper install android-tools
```

</details>

<details>

<summary><i class="fa-microsoft">:microsoft:</i> Windows</summary>

[adb-and-fastboot.md](adb-and-fastboot.md "mention")

</details>

<a href="https://github.com/0x192/universal-android-debloater" class="button primary medium" data-icon="github">Download</a>

<figure><img src="https://github.com/0x192/universal-android-debloater/raw/main/resources/screenshots/v0.5.0.png" alt=""><figcaption></figcaption></figure>

***

### Canta

Uninstall any Android app without root (with power of Shizuku). Debloat your device as you wish, no PC required.

<a href="https://github.com/samolego/Canta" class="button primary medium" data-icon="github">Download</a>

<div><figure><img src="https://github.com/samolego/Canta/raw/master/metadata/en-US/images/phoneScreenshots/screenshot-main.png" alt=""><figcaption></figcaption></figure> <figure><img src="https://github.com/samolego/Canta/raw/master/metadata/en-US/images/phoneScreenshots/screenshot-search.png" alt=""><figcaption></figcaption></figure> <figure><img src="https://github.com/samolego/Canta/raw/master/metadata/en-US/images/phoneScreenshots/screenshot-uninstall-dialog.png" alt=""><figcaption></figcaption></figure> <figure><img src="https://github.com/samolego/Canta/raw/master/metadata/en-US/images/phoneScreenshots/screenshot-app-description.png" alt=""><figcaption></figcaption></figure> <figure><img src="https://github.com/samolego/Canta/raw/master/metadata/en-US/images/phoneScreenshots/screenshot-uninstalled-list.png" alt=""><figcaption></figcaption></figure></div>

***

## <i class="fa-file-code">:file-code:</i> Menggunakan Script <a href="#script" id="script"></a>

{% embed url="https://github.com/TriHermawan/RedmiNote10Pro/tree/main/script" %}

{% hint style="warning" %}
Pastikan komputer kamu sudah terinstall [adb-fastboot (driver)](adb-and-fastboot.md) dengan benar.
{% endhint %}

### <i class="fa-microsoft">:microsoft:</i> Windows

Script batch untuk Operating System Windows

{% hint style="info" %}
Windows user = run `.bat`
{% endhint %}

<i class="fa-memo-circle-info">:memo-circle-info:</i> **MIUI 12 - 14**

[**Download**](https://github.com/TriHermawan/RedmiNote10Pro/tree/main/script)

<figure><img src="../.gitbook/assets/Screenshot 2026-12-05 at 10.13.54@2x.png" alt=""><figcaption></figcaption></figure>

### <i class="fa-apple">:apple:</i> macOS / <i class="fa-linux">:linux:</i> Linux

Script shell untuk Operating System macOS atau Linux.

Install ADB:

<details>

<summary><i class="fa-apple">:apple:</i> macOS</summary>

* Install [Homebrew](https://brew.sh/)
*   Install _Android platform tools_<br>

    ```
    brew install android-platform-tools
    ```

</details>

<details>

<summary><i class="fa-linux">:linux:</i> Linux</summary>

Install _Android platform tools_ on your PC :

Debian Base:

```
sudo apt install android-sdk-platform-tools
```

Arch-Linux Base:

```
sudo pacman -S android-tools
```

Red Hat Base:

```
sudo yum install android-tools
```

OpenSUSE Base:

```
sudo zypper install android-tools
```

</details>

<details>

<summary><i class="fa-microsoft">:microsoft:</i> Windows</summary>

[adb-and-fastboot.md](adb-and-fastboot.md "mention")

</details>

{% hint style="info" %}
Permission:

```
chmod +x .sh
```
{% endhint %}

<i class="fa-memo-circle-info">:memo-circle-info:</i> **MIUI 12 - 14**

[**Download**](https://github.com/TriHermawan/RedmiNote10Pro/tree/main/script)

<figure><img src="../.gitbook/assets/Screenshot 2026-12-05 at 10.13.54@2x.png" alt=""><figcaption></figcaption></figure>

***

### <i class="fa-brackets-curly">:brackets-curly:</i> Debloat Manual

<details>

<summary>script</summary>

```
## I am not responsible for anything happened to your device do at your own risk!
##
## adb shell pm uninstall --user 0 (package_name)
## ------------------------------------------------------------------------------

adb shell pm uninstall --user 0 com.miui.analytics
adb shell pm uninstall --user 0 com.miui.backup
adb shell pm uninstall --user 0 com.miui.calculator
adb shell pm uninstall --user 0 com.android.calendar
adb shell pm uninstall --user 0 com.bsp.catchlog
adb shell pm uninstall --user 0 com.miui.compass
adb shell pm uninstall --user 0 com.google.android.apps.wellbeing
adb shell pm uninstall --user 0 com.facebook.appmanager
adb shell pm uninstall --user 0 com.facebook.services
adb shell pm uninstall --user 0 com.facebook.system
adb shell pm uninstall --user 0 com.miui.bugreport
adb shell pm uninstall --user 0 com.xiaomi.mipicks
adb shell pm uninstall --user 0 com.google.android.googlequicksearchbox
adb shell pm uninstall --user 0 com.google.android.apps.googleassistant
adb shell pm uninstall --user 0 com.android.chrome
adb shell pm uninstall --user 0 com.google.android.apps.subscriptions.red
adb shell pm uninstall --user 0 com.miui.hybrid.accessory
# adb shell pm uninstall --user 0 com.xiaomi.joyose
adb shell pm uninstall --user 0 com.miui.msa.global
adb shell pm uninstall --user 0 com.google.android.feedback
adb shell pm uninstall --user 0 com.xiaomi.calendar
adb shell pm uninstall --user 0 com.xiaomi.payment
adb shell pm uninstall --user 0 com.xiaomi.midrop
adb shell pm uninstall --user 0 com.mipay.wallet.in
adb shell pm uninstall --user 0 com.miui.mishare.connectivity
adb shell pm uninstall --user 0 com.miui.videoplayer
adb shell pm uninstall --user 0 com.miui.player
adb shell pm uninstall --user 0 com.miui.notes
adb shell pm uninstall --user 0 com.miui.miservice
adb shell pm uninstall --user 0 com.tencent.soter.soterserver
adb shell pm uninstall --user 0 com.miui.wmsvc
adb shell pm uninstall --user 0 com.miui.yellowpage
adb shell pm uninstall --user 0 com.google.android.youtube
adb shell pm uninstall --user 0 com.amazon.appmanager
adb shell pm uninstall --user 0 com.android.providers.partnerbookmarks
adb shell pm uninstall --user 0 com.xiaomi.glgm

adb shell pm uninstall --user 0 com.google.android.apps.tachyon
adb shell pm uninstall --user 0 com.google.android.videos
adb shell pm uninstall --user 0 com.google.android.apps.youtube.music
adb shell pm uninstall --user 0 com.mi.globalminusscreen
adb shell pm uninstall --user 0 com.miui.daemon
adb shell pm uninstall --user 0 com.miui.cleanmaster
adb shell pm uninstall --user 0 com.miui.cleaner

# Miui.EU

adb shell pm uninstall --user 0 com.android.email
adb shell pm uninstall --user 0 com.google.ar.lens
adb shell pm uninstall --user 0 com.mi.health
adb shell pm uninstall --user 0 com.miui.huanji
adb shell pm uninstall --user 0 com.mi.globalbrowser
```

</details>
