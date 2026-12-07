# Find Device storage corrupt

{% hint style="danger" %}
Do With Your Own Risk!!
{% endhint %}

## Metode 1 <a href="#metode-2" id="metode-2"></a>

{% hint style="success" %}
* Root Required
* Testing from AOSP 14 to MIUI
{% endhint %}

Sebelum flash MIUI ROM:

* Hapus semua isi folder **“fdsd”** _(Gunakan file manager seperti MT Mnanager atau sejenisnya)_\
  `mnt/vendor/persist/fdsd`
* Reboot system
* Reboot ke TWRP/OrangeFox
* Flash MIUI ROM
* Done!

***

## Metode 2 <a href="#metode-1" id="metode-1"></a>

1. Flash [Orangefox R11.1\_3](https://onboardcloud.dl.sourceforge.net/project/orangefox-releases/sweet/04122023/OrangeFox-R11.1_3-Unofficial-sweet.zip)
2. Flash [PixelOS A12](https://cloud03.faultx.workers.dev/0:/PixelOS_sweet-12.1-20220812-0031.zip?a=view)
   * Flash ROM PixelOS
   * Format data ➜ YES
   * Reboot system
3. Flash [ROM MIUI 13 / 14](../miui-rom-and-miflash-tools/download-miui-rom.md) Type: Recovery
   * Flash ROM MIUI
   * Format data ➜ YES
   * Reboot system
4. Done!
