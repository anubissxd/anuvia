<p align="center">
  <img src="tanitim/kapak.webp" alt="Anuvia oyun kütüphanesi">
</p>

<p align="center">
  <a href="https://github.com/anubissxd/anuvia/releases/latest"><img src="tanitim/indir.png" width="260" alt="Anuvia'yı indir"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/anubissxd/anuvia?label=s%C3%BCr%C3%BCm&labelColor=141112&color=a31526" alt="Son sürüm">
  <img src="https://img.shields.io/badge/Windows-11-a31526?labelColor=141112" alt="Windows 11">
  <img src="https://img.shields.io/badge/dil-T%C3%BCrk%C3%A7e-a31526?labelColor=141112" alt="Dil: Türkçe">
</p>

Anuvia, Windows için bir oyun başlatıcısıdır. Bilgisayardaki oyunları ve uygulamaları farklı mağazalardan toplar, tek kütüphanede gösterir ve oradan açar. Oyun sürelerini sayar, oyun içinde performans göstergeleri sunar, mod paketlerini ve mağaza indirimlerini aynı pencerede toplar.

## İçindekiler

- [Özellikler](#özellikler)
- [Desteklenen mağazalar](#desteklenen-mağazalar)
- [Kurulum](#kurulum)
- [Sistem gereksinimleri](#sistem-gereksinimleri)
- [Güncelleme ve kaldırma](#güncelleme-ve-kaldırma)
- [Gizlilik ve güvenlik](#gizlilik-ve-güvenlik)
- [Sık sorulan sorular](#sık-sorulan-sorular)
- [Kullanım koşulları](#kullanım-koşulları)
- [Hata bildirimi](#hata-bildirimi)

## Özellikler

### Uygulamalar

Oyunlar, uygulamalar ve başlatıcılar tek sayfada, kapaklarıyla listelenir; seçilen oyunun görseli, logosu, toplam süresi ve ortalama FPS değeri öne çıkar. Mağaza hesaplarında bulunan ama kurulu olmayan oyunlar ayrı bölümde durur. Oyunlar favorilere eklenebilir, gizlenebilir ve aranabilir. Aynı oyun birden fazla mağazada varsa hangisinden açılacağı seçilir.

Liste türe göre süzülür (Hepsi, Oyunlar, Uygulamalar, Başlatıcılar) ve sıralanır (Alfabetik, Favoriler önce, Son açılanlar, En çok oynananlar, En çok yer kaplayanlar). Son sıralamada her oyunun diskte kapladığı yer ve en son ne zaman oynandığı kapağın altında yazar. Office, Adobe, Discord ve Spotify gibi programlar da bu listededir. Mağaza başlatıcıları buradan açılır, indirilir ve kaldırılır.

**Ne oynasam?** düğmesi, uzun süredir oynanmayanlara öncelik vererek kurulu oyunlardan birini seçer. **Özet** düğmesi, seçilen ayın ya da yılın oyun sürelerini paylaşılabilir tek bir görselde toplar.

### Oyun içi göstergeler

<img src="tanitim/gosterge.webp" alt="Tuş göstergesi, kontrolcü göstergesi, oyun değerleri ve tepsi paneli">

- **Oyun değerleri:** FPS, ping ve paket kaybı. İstenirse %1 düşük FPS, görüntü gecikmesi, işlemci, ekran kartı, bellek ve sıcaklık eklenir.
- **Tuş göstergesi:** %60'tan %100'e klavye düzenleri ve fare. Basılan tuşlar yanar.
- **Kontrolcü göstergesi:** Xbox ve PlayStation düzenleri. Tür, takılı kontrolcüye göre seçilir. Başka markaların DirectInput kontrolcüleri de okunur.
- **Çalan şarkı:** Oyun sırasında şarkı değiştiğinde kapağı, adı ve sanatçısı köşede birkaç saniye görünür.
- **Yer ve opaklık:** Tuş ve kontrolcü göstergesi oyun sırasında, fare imleci görünürken sürüklenerek taşınır. Opaklığı ayarlardan seçilir.
- **Oyuna göre hafıza:** Her oyun kendi göstergesini ve göstergenin yerini hatırlar.

### Modlar

- **Atölye:** Abone olunan Steam Atölyesi öğeleri, oyuna göre ayrılmış.
- **Mod Paketleri:** AnuPacks, Modrinth ve CurseForge paketleri ile Steam koleksiyonları.

### Fırsatlar

<img src="tanitim/firsatlar.webp" alt="Fırsatlar sayfası">

Epic Games'in ücretsiz oyunları, Steam ve Epic indirimleri ile Steam istek listesi tek sayfada bulunur. Aynı anda iki mağazada da indirimde olan oyunların fiyatları **Karşılaştırma** bölümünde yan yana gösterilir. Fiyatların yanında Merkez Bankası kuruyla hesaplanmış Türk lirası karşılığı yazar. İstek listesindeki bir oyun indirime girince ve Epic Games yeni bir oyunu ücretsiz verince bildirim gelir.

### Diğer sayfalar

| Bölüm | İçerik |
|---|---|
| Medya | Aynı anda çalan bütün oynatıcılar ve tuşları, karışık çalma ve tekrar, Spotify çalma listelerini tek tıkla başlatma, ses çıkışı seçimi, her uygulama için ayrı ses düzeyi |
| Cihazlar | Bağlı klavye, fare, kulaklık ve kontrolcüler; Logitech, Razer, SteelSeries, HyperX, Corsair, ASUS ROG, ATK, Attack Shark, AULA gibi markaların ve Bluetooth cihazların desteklenen modellerinde şarj düzeyi ve düşük şarj uyarısı |
| Cihazlar: Bilgisayar | İşlemci, ekran kartı, bellek ve disk bilgisi; hız testleri, disk ve pil sağlığı |
| Discord durumu | Oynanan oyunu profilde gösterir. Valorant, League of Legends, Roblox ve Minecraft için ayrıntı ekler |
| Tepsi paneli | Fare, klavye, kulaklık ve kontrolcü şarjları ile gösterge düğmeleri. Pencere kapalıyken yaklaşık 3 MB bellek kullanır |

## Desteklenen mağazalar

| Oyun mağazaları | Mod ve paket kaynakları |
|---|---|
| Steam, Epic Games, EA App, Ubisoft Connect, Riot Client, Xbox, GOG Galaxy, Battle.net, Rockstar Games, Amazon Games, itch.io, Humble, Roblox | AnuPacks, Modrinth, CurseForge, Steam Atölyesi |

## Kurulum

1. [Son sürüm](https://github.com/anubissxd/anuvia/releases/latest) sayfasını açın.
2. **Assets** başlığının altındaki `Anuvia-Kurulum-….exe` dosyasını indirin.
3. Dosyayı çalıştırın. Kurulum tamamlanınca Anuvia açılır.

> [!NOTE]
> Kurulum dosyası dijital olarak imzalı değildir. Windows bu nedenle ilk çalıştırmada uyarı gösterebilir. Kuruluma devam etmek için **Ek bilgi**, ardından **Yine de çalıştır** seçilir.

## Sistem gereksinimleri

| | |
|---|---|
| İşletim sistemi | Windows 11, 64 bit |
| Ek bileşen | Microsoft Edge WebView2. Eksikse Anuvia, Microsoft'un indirme sayfasını açar |
| Disk alanı | Yaklaşık 7 MB; kapak görselleri için ek alan |
| İnternet | Kapaklar, fırsatlar, mod paketleri ve güncellemeler için gerekir |

## Güncelleme ve kaldırma

Yeni bir sürüm yayınlandığında Anuvia bunu bildirir ve güncellemeyi kendisi kurar. Ayarlar, oyun süreleri ve favoriler korunur.

Kaldırmak için Windows'ta **Ayarlar > Uygulamalar > Yüklü uygulamalar** listesinden Anuvia seçilir.

## Gizlilik ve güvenlik

- Ayarlar, oyun süreleri ve favoriler bilgisayarda, `%APPDATA%\anuvia` klasöründe saklanır.
- Tuş göstergesi basılan tuşları yalnız ekranda gösterir, kaydetmez.
- FPS değeri, Windows'un olay kayıtlarından [PresentMon](https://github.com/GameTechDev/PresentMon) ile okunur. Oyunun belleğine ve dosyalarına dokunulmaz.
- Kablosuz cihazların şarjını okuyan bölüm [BatteryTray](https://github.com/qu1ncky/BatteryTray) projesinden alınmıştır (MIT). Cihazlara yalnız soru sorulur, ayarları değiştirilmez.
- Anuvia hesap istemez, reklam göstermez ve kullanım istatistiği toplamaz.
- Steam üzerinde değişiklik yapan özellikler kapalı gelir, açılmadan önce riski anlatılır.
- Güncelleme dosyası kurulmadan önce SHA-512 özetiyle doğrulanır.

## Sık sorulan sorular

<details>
<summary>Pencereyi kapatınca Anuvia neden çalışmaya devam ediyor?</summary>
<br>
Anuvia, saatin yanındaki simgelere iner; süre sayma, Discord durumu ve göstergeler çalışmayı sürdürür. Bu davranış Ayarlar'dan kapatılabilir. Tamamen kapatmak için simgeye tıklanıp <b>Anuvia'dan çık</b> seçilir.
</details>

<details>
<summary>Gösterge oyunun üstünde görünmüyor, ne yapılmalı?</summary>
<br>
Özel tam ekran kullanan oyunlar başka pencerelerin üstte durmasına izin vermez. Oyunun görüntü ayarından <b>kenarlıksız pencere</b> seçilir.
</details>

<details>
<summary>FPS göstergesi neden bir kez izin istiyor?</summary>
<br>
Windows, kare bilgisini yalnız <b>Performans Günlüğü Kullanıcıları</b> grubundaki hesaplara açar. Anuvia izin verildiğinde hesabı bu gruba ekler. Değişikliğin geçerli olması için oturumun kapatılıp açılması gerekebilir.
</details>

## Kullanım koşulları

Anuvia ilk açılışta [Kullanım Koşulları](KULLANIM-KOSULLARI.md)'nın kabul edilmesini ister. Metin sonradan Ayarlar'dan da okunabilir.

Sürüm notları [Releases](https://github.com/anubissxd/anuvia/releases) sayfasındadır.

## Hata bildirimi

Hatalar ve öneriler [Issues](https://github.com/anubissxd/anuvia/issues) sayfasından iletilir. Bildirimde Anuvia'nın sürümü, Windows sürümü ve sorunun hangi adımda çıktığı yazılmalıdır.

---

<sub>Anuvia bağımsız bir projedir; adı geçen mağaza ve oyunların sahipleriyle bağlantısı yoktur. Oyun adları, logoları ve kapakları kendi sahiplerine aittir.</sub>
