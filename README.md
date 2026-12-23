<img src="./assets/baku.svg" width="100%" alt="Salam, dünya! Ibrahim Gasimzade · System Engineer. An audio signal travels between a laptop and a phone against the Baku skyline.">

I’m Ibrahim, a system engineer. I build Windows tools that save me a few clicks every day.

## [PodPong](https://github.com/gasimzadeibrahim/PodPong)

<a href="https://github.com/gasimzadeibrahim/PodPong"><img align="right" width="88" src="https://raw.githubusercontent.com/gasimzadeibrahim/PodPong/main/docs/logo.svg" alt="PodPong"></a>

Start a video on Windows 11 and PodPong connects your AirPods. After 15 seconds of silence, it lets go so your iPhone can pick them up. No trips to Bluetooth settings. No extra driver or cloud account.

**The interesting part is knowing when to do nothing.** A pause in a call can sound just like the end of a song. PodPong tracks call activity separately, so a quiet moment won’t disconnect your headphones.

I separated the switching logic from the hardware so I can replay the same call, pause and playback events in tests without pairing any devices.

`C#` · `.NET 10` · `Windows 11` · `Bluetooth`

[Source code](https://github.com/gasimzadeibrahim/PodPong/tree/main/src) · [How it works](https://github.com/gasimzadeibrahim/PodPong/blob/main/docs/ARCHITECTURE.md) · [Test report](https://github.com/gasimzadeibrahim/PodPong/blob/main/docs/TEST-REPORT.md) · [Design decisions](https://github.com/gasimzadeibrahim/PodPong/blob/main/DECISIONS.md)

<details>
<summary><strong>Azərbaycanca oxu</strong></summary>

Salam, mən İbrahiməm. Sistem mühəndisiyəm. Windows-da gündəlik işləri asanlaşdıran proqramlar hazırlayıram.

[PodPong](https://github.com/gasimzadeibrahim/PodPong) ilə AirPods-u kompüterdən telefona keçirmək üçün hər dəfə Bluetooth ayarlarını açmağa ehtiyac qalmır. Windows 11-də videonu işə salanda qulaqlıqlar kompüterə qoşulur. Kompüterdən 15 saniyə səs gəlməyəndə PodPong bağlantını kəsir ki, iPhone qulaqlıqlara qoşula bilsin.

**Bəs danışıq zamanı bir az sussaq?** PodPong zəngin davam edib-etmədiyini ayrıca yoxlayır. Ona görə də qısa fasilə zamanı qulaqlıqların bağlantısı kəsilmir.

Keçid məntiqini cihazlarla əlaqə saxlayan koddan ayırmışam. Beləliklə, eyni hadisələri telefon və qulaqlıq olmadan da təkrar sınaqdan keçirə bilirəm.

</details>
