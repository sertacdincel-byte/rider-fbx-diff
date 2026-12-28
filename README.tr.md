<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="src/main/resources/META-INF/pluginIcon_dark.svg">
  <img src="src/main/resources/META-INF/pluginIcon.svg" width="96" height="96" alt="FBX Diff Viewer ikonu">
</picture>

# FBX Diff Viewer

**`.fbx` modellerini Rider içinde 3D gör, iki sürümü yan yana karşılaştır.**

[![Son sürüm](https://img.shields.io/github/v/release/sertacdincel-byte/rider-fbx-diff?label=s%C3%BCr%C3%BCm&color=3574F0)](https://github.com/sertacdincel-byte/rider-fbx-diff/releases/latest) ![Rider 2026.2+](https://img.shields.io/badge/Rider-2026.2%2B-6C707E)

<a href="README.md">English</a> · <b>Türkçe</b>

[Kurulum](#kurulum) · [Kullanım](#kullanım) · [Sorun giderme](#sorun-giderme) · [Değişiklikler](CHANGELOG.md)

</div>

<div align="center">
  <img src="docs/images/diff.png" width="860" alt="Örnek bir modelin iki sürümü yan yana, altında istatistikler">
  <br>
  <sub>Örnek bir modelin iki sürümü yan yana, altında istatistikler</sub>
</div>

## Ne işe yarar

Bir FBX dosyasının Git diff'i normalde *"Cannot show diff for an unknown file type"* hatasıyla biter. Bu eklenti onun yerine birlikte hareket eden iki 3D görünüm ve neyin değiştiğini söyleyen bir tablo açar: üçgenler, vertex'ler, kemikler, LOD'lar, materyaller ve animasyonlar.

Her şey IDE'nin gömülü tarayıcısında, yerelde çalışır. Hiçbir veri bilgisayarından dışarı çıkmaz.

## Özellikler

| Özellik | Ne sağlar |
|---|---|
| **Yan yana 3D diff** | Bir `.fbx` dosyasının iki taraflı her diff'inde, kameraları senkron iki görünüm |
| **Tek dosya görüntüleyici** | Editörde açılan `.fbx` için aynı görüntüleyici |
| **Gölgelendirme ve katmanlar** | Clay, Original ve Normals gölgelendirme, wireframe, iskelet, zemin ızgarası, döndürme düzeltmesi |
| **Mesh tablosu** | Üçgen, vertex (≈ Unity), benzersiz pozisyon, kemik, blend shape, UV set ve materyal: eski → yeni, fark ve yüzde ile; sıralama, filtreleme, "Only changed" |
| **LOD özeti** | `_LOD<n>` ekleri algılanır; seviye başına toplamlar ve LOD filtresi |
| **Animasyon ve materyaller** | Klip oynatma, klip süreleri ve track sayıları, materyal kullanımı |

## Gereksinimler

| Ne | Sürüm ya da ayrıntı |
|---|---|
| **Rider** | 2026.2 (build 262) veya üstü |
| **FBX dosyaları** | 7.x, binary ya da ASCII, dosya başına en fazla 256 MB |
| **İşletim sistemi** | Windows 11'de geliştirildi. İşletim sistemine özel kod yok; macOS ve Linux denenmedi. |

## Kurulum

### Önerilen: eklenti deposundan

Bir kez kur, güncellemeler Rider üzerinden kendiliğinden gelsin.

1. Rider'da **Settings → Plugins** ekranını aç, üstteki **⚙** simgesine tıkla ve **Manage Plugin Repositories…** seç.
2. **+** düğmesine bas, şu adresi yapıştır ve **OK** de:

   ```
   https://github.com/sertacdincel-byte/rider-fbx-diff/releases/latest/download/updatePlugins.xml
   ```

3. **Marketplace** sekmesinde **FBX Diff Viewer** ara ve **Install**'a bas.
4. Rider'ı yeniden başlat.

**1.1.0'dan eski bir sürüm mü kurulu?** 1.1.0 yeni bir eklenti kimliği taşıdığı için Rider onu kendiliğinden güncellemez. Yukarıdaki adımları bir kez uygula, yeni sürüm eskisinin yerine geçer.

**Çalışıyor mu?** Git log'da FBX değiştiren bir commit seç, dosyaya sağ tıkla ve **Show Diff** de. İki model yan yana açılmalı.

<details>
<summary><b>Zip dosyasından kurulum</b></summary>

<br>

1. [Son sürümden](https://github.com/sertacdincel-byte/rider-fbx-diff/releases/latest) `FbxDiff-<sürüm>.zip` dosyasını indir. Zip'i açma.
2. **Settings → Plugins → ⚙ → Install Plugin from Disk…** seç ve zip'i göster.
3. Rider'ı yeniden başlat.

Bu yolla güncellemeler kendiliğinden gelmez.

</details>

<details>
<summary><b>Kaldırma</b></summary>

<br>

**Settings → Plugins → Installed → FBX Diff Viewer → Uninstall**, ardından Rider'ı yeniden başlat.

</details>

## Kullanım

- **İki sürümü karşılaştır:** Git log → **Show Diff**, Commit görünümü, **Compare with Branch…** ya da **Compare Files**.
- **Tek dosyaya bak:** Bir `.fbx` dosyasını editörde aç.
- **Mesh bul:** Tablodaki satırına tıkla, iki görünümde de vurgulanır.
- **Tek bir LOD göster:** LOD tablosundaki satırına tıkla ya da araç çubuğundaki filtreyi kullan.
- **Kamerayı sıfırla:** `F`'ye ya da **Frame**'e bas. Model yan yatıyorsa **Rotate**'i kullan.
- **Yerleşimi değiştir:** Ayırıcıyı sürükle ya da 3D + istatistik, sadece 3D ve sadece istatistik arasında geç.

## Bilmekte fayda var

- Texture'lar yüklenmez, bu yüzden *Original* gölgelendirme yalnızca materyal renklerini gösterir.
- "Vertices (≈Unity)" Unity'nin import sonrası sayısına yakındır ama birebir aynı değildir; vertex birleştirme gibi import ayarları Unity'nin sayısını değiştirebilir.
- LOD eki olmayan mesh'ler LOD0 sayılır.
- FBX'in üç yönlü merge'inde IDE'nin normal merge penceresi kullanılır.

## Sorun giderme

| Belirti | Çözüm |
|---|---|
| Diff hâlâ "Cannot show diff for an unknown file type" diyor | Eklentinin **Settings → Plugins → Installed** altında etkin olduğunu kontrol et ve yeniden başlat. **Settings → Editor → File Types** altında `*.fbx`, **FBX** türüne ait olmalı. |
| 3D yerine düz binary diff açılıyor | Diff araç çubuğundaki görüntüleyici seçiminden **FBX model viewer**'ı seç. |
| "3D preview unavailable: …" | WebGL başlatılamadı; istatistikler yine çalışır. **Help → Find Action → Registry…** içinde `ide.browser.jcef.gpu.disable` kapalı olmalı, sonra yeniden başlat. Uzak masaüstü ve eski ekran kartı sürücüleri de buna yol açabilir. |
| "…needs the embedded browser (JCEF)…" | IDE, JCEF içermeyen bir Java runtime ile çalışıyor. Paketle gelene geri dön: **Help → Find Action → Choose Boot Java Runtime for the IDE**. |
| "Could not read FBX: …" | Dosya desteklenmiyor; örneğin FBX 6.x ya da bozuk bir export. |
| Bir görünüm "Receiving…" ya da "Parsing FBX…" yazısında kalıyor | Dosya çok büyük ya da alışılmadık. Log'a bak. |
| *FBX Diff Viewer* Marketplace sekmesinde çıkmıyor | **Manage Plugin Repositories…** altındaki adresi ve bilgisayarının github.com'a erişebildiğini kontrol et. |

Çözülmedi mi? **Help → Show Log in Explorer** ile `idea.log`'u aç, `fbxdiff` ara ve [bir issue aç](https://github.com/sertacdincel-byte/rider-fbx-diff/issues).

## Geliştirme

Derleme, sürüm çıkarma ve kodun nasıl çalıştığı: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) (İngilizce). Sürümlerdeki değişiklikler: [CHANGELOG.md](CHANGELOG.md) (İngilizce).

Pakete gömülü üçüncü taraf lisansları: [THIRD_PARTY_NOTICES.txt](src/main/resources/META-INF/THIRD_PARTY_NOTICES.txt).
