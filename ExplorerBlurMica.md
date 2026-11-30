# 🛠️ ExplorerBlurMica

> **Kısa Açıklama:** Windows Dosya Gezgini'ne blur, Acrylic veya Mica efekti ekleyerek şeffaf, modern bir görünüm sağlar.

2.1.0 · Windows 10/11 · Ücretsiz (depo LGPL-3.0; 2.0'dan beri tam kaynak yayımlanmıyor) · Görsel / Kişiselleştirme

---

## 📌 Genel Bakış

ExplorerBlurMica, yalnızca **Dosya Gezgini** pencerelerine cam benzeri arka plan efektleri uygular. Windows 11'in Mica görünümünü Explorer'a taşımak veya Windows 10'da Acrylic efekti kullanmak isteyenler için pratik bir çözümdür. StartAllBack, OldNewExplorer ve üçüncü parti temalarla uyumludur.

> Tüm sistem genelinde blur istiyorsan geliştiricinin **DWMBlurGlass** projesine bak.

> ⚠️ **Güven notu:** ExplorerBlurMica, Dosya Gezgini'ne (explorer.exe) bir DLL yükleyerek çalışır ve geliştirici 2.0.0 sürümünden beri tam kaynak kodunu yayımlamıyor; yani yüklenen kodu dışarıdan denetlemek mümkün değil. Yalnız resmi [GitHub Releases](https://github.com/Maplespe/ExplorerBlurMica/releases) sayfasından indir; Explorer çöküyor ya da antivirüs uyarı veriyorsa kaldırıp ilk sürüme dön.

![ExplorerBlurMica ile Dosya Gezgini'nde Mica/blur efekti (Çince arayüz)](assets/explorerblurmica/ebm.jpg)

*Kaynak: https://github.com/Maplespe/ExplorerBlurMica (screenshot/012949.png) · Lisans: LGPL-3.0*


---

## ✨ Öne Çıkan Özellikler

- **Blur / Acrylic / Mica** - Beş farklı efekt türü (`effect=0`–`4`)
- **Açık/koyu mod uyumu** - Sistem temasına göre renk ayarı
- **RGBA renk kontrolü** - Karışım rengini ve şeffaflığı ince ayarla
- **Temiz arayüz** - Adres çubuğu, scrollbar ve WinUI arka planlarını kaldır
- **Hafif kurulum** - DLL kaydı; arka planda çalışan ayrı bir uygulama yok
- **Ücretsiz** - GitHub'dan indirilir; geliştirici 2.0.0'dan beri tam kaynak kodu yayımlamadığını belirtiyor

---

## 📥 İndirme ve Kurulum

> WinGet veya Store paketi yok; kurulum GitHub Release üzerinden yapılır.

### Yöntem 1: GitHub Release ( Önerilen )

1. [Release sayfasından](https://github.com/Maplespe/ExplorerBlurMica/releases/latest) `Release_x64.zip` indir
2. Arşivi `C:\Program Files\ExplorerBlurMica` gibi kalıcı bir klasöre çıkar
3. `register.cmd` dosyasını **yönetici olarak** çalıştır
4. Açık Dosya Gezgini pencerelerini kapatıp yeniden aç

### Kaldırma

1. `uninstall.cmd` dosyasını **yönetici olarak** çalıştır
2. Klasörü sil

> Explorer çökerse `ESC` tuşunu basılı tutarak Gezgini aç, ardından kaldır.

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

Kurulumdan sonra aynı klasördeki `config.ini` dosyasını düzenle. Kaydettikten sonra Gezgini yeniden aç.

### Efekt seçimi

| Görünüm | İlk tercih |
| --- | --- |
| Arkadaki içeriği bulanık görmek | Blur |
| Renkli ve yarı saydam bir görünüm | Acrylic |
| Duvar kâğıdından ton alan görünüm | Mica |

Değişiklik sorun çıkarırsa varsayılan ayara dön ve Explorer’ı yeniden başlat. Sorun sürerse bu rehberdeki **Kaldırma** bölümüne bak.

| `effect` | Efekt        | Uyumluluk           |
| -------- | ------------ | ------------------- |
| `0`      | Blur         | Win11 22H2'ye kadar |
| `1`      | Acrylic      | Win10 ve Win11      |
| `2`      | Mica         | Yalnızca Win11      |
| `3`      | Blur (Clear) | Win10 ve Win11      |
| `4`      | MicaAlt      | Yalnızca Win11      |

### Önerilen ayarlarım

<details markdown="1">
<summary>Doğukan’ın kişisel ayar örneği</summary>

```ini
[config]
effect=1
clearAddress=true
clearBarBg=true
clearWinUIBg=true
showLine=true

[light]
r=255
g=255
b=255
a=200

[dark]
r=0
g=0
b=0
a=120
```

- **Acrylic (`effect=1`)** - Win10/11'de en dengeli seçenek
- **Temizleme seçenekleri** - Adres çubuğu, scrollbar ve WinUI arka planı kaldırılır (`clearBarBg=true` iken kaydırma çubuğunu sistem değil eklenti çizer; görünümü sistemdekinden farklı olabilir)
- `**showLine=true`** - Sol panel (TreeView) ile dosya listesi arasındaki ayırıcı çizgiyi gösterir; çizgi istemiyorsan `false` yap
- **Renkler** - Açık modda beyaz ton, koyu modda siyah ton; `a` değeri şeffaflığı belirler (0–255)

> 💡 Performans sorununda `a` değerini düşürmeyi veya başka bir efekt türünü dene (`effect=0` Blur, Win11 22H2 sonrasında çalışmaz).

</details>

---

## 🚀 Temel Kullanım

### Efektin devreye girmesi

1. Kurulumdan sonra yeni bir Dosya Gezgini penceresi aç
2. Efekt birkaç saniye içinde görünür
3. Değişiklik yoksa `config.ini`'yi kontrol et ve pencereleri tamamen kapatıp aç

### Ayar değiştirme

1. Kurulum klasöründeki `config.ini` dosyasını Not Defteri ile aç
2. `effect`, `clearAddress`, `[light]` / `[dark]` bölümlerini düzenle
3. Kaydet → Dosya Gezgini pencerelerini kapatıp yeniden aç

---

## ⚠️ Bilinen Sorunlar ve Çözümleri


| Sorun            | Neden Olur              | Çözüm                                                                            |
| ---------------- | ----------------------- | -------------------------------------------------------------------------------- |
| Efekt görünmüyor | Eski pencere oturumu    | Tüm Gezgini pencerelerini kapat; gerekirse `register.cmd`'yi tekrar çalıştır     |
| Explorer çöküyor | Uyumsuz efekt veya ayar | `ESC` basılı tut → `uninstall.cmd` çalıştır → `config.ini`'yi varsayılana döndür |
| Renkler yanlış   | Hatalı RGBA değeri      | `r/g/b/a` değerlerinin 0–255 arasında olduğundan emin ol                         |
| Mica çalışmıyor  | Win10 veya eski Win11   | `effect=1` (Acrylic) veya `effect=3` dene                                        |
| Performans düşük | Yoğun blur/Mica         | `a` değerini düşür veya başka bir efekt türü dene (`effect=0` yeni Win11'de yok) |


---

## 🔗 Faydalı Bağlantılar

- 💾 [GitHub Sayfası](https://github.com/Maplespe/ExplorerBlurMica)
- 📦 [Son Sürüm (Release)](https://github.com/Maplespe/ExplorerBlurMica/releases/latest)

---

## 📝 Notlar

> ExplorerBlurMica bir shell extension'dır; yönetici haklarıyla kayıt edilir ve Explorer sürecine müdahale eder. Windows güncellemelerinden sonra efekt kaybolursa `register.cmd`'yi yeniden çalıştırmak yeterli olabilir. Son sürüm 2.1.0 (Ekim 2026); yeni Windows sürümlerinde uyumluluk sorunu yaşarsan GitHub Issues sayfasını kontrol et.

---

## ⚠️ Sorumluluk Reddi

Bu repository yalnızca bilgilendirme amaçlıdır. Burada önerilen uygulamalar ve eklentiler:

- **Kendi sorumluluğunuzda kullanın**: Uygulamaların sisteminizde neden olabileceği herhangi bir sorun, veri kaybı veya sistem hasarından sorumlu değiliz
- **Resmi kaynaklardan indirin**: Mutlaka uygulamaları resmi web sitelerinden veya güvenilir kaynaklardan indirin
- **Güncellik garantisi yoktur**: Uygulama bilgileri zaman içinde güncelliğini yitirebilir
- **Virüs/malware kontrolü yapın**: İndirdiğiniz dosyaları güvenlik yazılımınızla tarayın
- **Sistem yedeklemesi alın**: Önemli verilerinizi yedeklemeden yeni yazılım kurmayın
- **Lisans koşullarına dikkat edin**: Her uygulamanın kendi lisans koşulları vardır
- **Kişisel veri güvenliği**: Uygulamaların gizlilik politikalarını inceleyin

**Kullanım öncesi mutlaka araştırma yapın ve bu uygulamaları kendi riskinizle kullanın.**

---

*Son güncelleme: 2026-11-30*
