# 🛠️ QuickLook

> **Kısa Açıklama:** Dosyayı açmadan Space tuşuyla anında önizlemen; macOS Quick Look deneyimini Windows'a taşır.

4.5.x · Windows 10/11 · GPL-3.0 · Verimlilik

---

## 📌 Genel Bakış

QuickLook, Dosya Gezgini, masaüstü ve Aç/Kaydet pencerelerinde seçili dosyayı tek tuşla önizlemeni sağlar. Resim, PDF, video, metin ve Office dosyalarını ayrı program açmadan hızlıca kontrol etmek isteyenler için idealdir. Windows'un yerleşik önizlemesinden farklı olarak ok tuşlarıyla klasördeki diğer dosyalar arasında gezinebilirsin.

![QuickLook önizleme akışı (çizim)](assets/quicklook/quicklook.png)

*Çizim: Claude ile üretildi*


---

## ✨ Öne Çıkan Özellikler

- **Space ile önizleme** - Dosyayı seç, Space'e bas, anında gör
- **Ok tuşlarıyla gezinme** - Aynı klasördeki dosyalar arasında hızlı geçiş
- **Çok format desteği** - Resim, PDF, video, ses, metin, arşiv ve daha fazlası
- **Plugin desteği** - Office, e-kitap, klasör listesi gibi ek görüntüleyiciler
- **Arka planda çalışır** - Sistem tepsisinde; ihtiyaç anında devreye girer
- **Ücretsiz** - Açık kaynak, reklamsız

---

## 📥 İndirme ve Kurulum

### Yöntem 1: Microsoft Store ( Önerilen )

1. Microsoft Store'u aç
2. **QuickLook** ara (yayıncı: Paddy Xu)
3. **Al** veya **Yükle** butonuna tıkla

[Store bağlantısı](https://apps.microsoft.com/detail/9NV4BS3L1H4S)

> Otomatik güncelleme ve kolay kaldırma için Store sürümü uygundur; ancak resmi karşılaştırmaya göre Store (appx) sürümü Aç/Kaydet pencerelerinde önizleme **yapmaz** ve taşınabilir mod sunmaz. Resmî wiki tam özellik için `.msi` kurucusunu önerir (Chocolatey'de de var).

### Yöntem 2: WinGet (Terminal)

```powershell
winget install QL-Win.QuickLook
```

Scoop kullanıyorsan: `scoop bucket add extras` ardından `scoop install quicklook`.

### Yöntem 3: UniGetUI

> UniGetUI açıkken arama çubuğuna **QuickLook** yaz ve kur.

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

1. **Çalıştığını kontrol et:** Kurulumdan sonra sistem tepsisinde QuickLook simgesi görünmeli
2. **Başlangıçta aç:** Ayarlardan Windows ile birlikte başlatmayı etkinleştir
3. **Test et:** Herhangi bir dosyayı seç → Space

> 💡 Plugin kurulumu: QuickLook çalışırken `.qlplugin` dosyasını seç, Space'e bas, **Install** butonuna tıkla ve QuickLook'u yeniden başlat.

---

## 🚀 Temel Kullanım

### Dosya önizleme

1. Dosya Gezgini veya masaüstünde bir dosyayı seç
2. **Space** tuşuna bas - önizleme penceresi açılır
3. **↑ ↓ ← →** ile aynı klasördeki diğer dosyalara geç
4. **Space** veya **Esc** ile kapat

### Klavye kısayolları


| Kısayol           | İşlev                             |
| ----------------- | --------------------------------- |
| `Space`           | Önizlemeyi aç / kapat             |
| `Esc`             | Önizlemeyi kapat                  |
| `Enter`           | Dosyayı varsayılan uygulamayla aç |
| `↑ ↓ ← →`         | Diğer dosyalara geç               |
| `Ctrl + Tekerlek` | PDF yakınlaştırma                 |


---

## ⚠️ Bilinen Sorunlar ve Çözümleri


| Sorun                          | Neden Olur              | Çözüm                                                                                  |
| ------------------------------ | ----------------------- | -------------------------------------------------------------------------------------- |
| Space çalışmıyor               | Odak başka pencerede    | Explorer'a tıkla; Everything arama kutusu açıksa kapat                                 |
| Önizleme açılmıyor             | Servis durmuş           | QuickLook'u yeniden başlat; gerekirse WinGet sürümünü dene                             |
| Win11 donma / şeffaflık hatası | Görüntü API uyumsuzluğu | kurulu sürümde `%APPDATA%\pooi.moe\QuickLook\QuickLook.config` (XML; Store sürümünde konum farklıdır, resmi `OPTIONS.md`'ye bak) içinde `<UseTransparency>False</UseTransparency>` yaz |



---

## 🔗 Faydalı Bağlantılar

- 🏪 [Microsoft Store](https://apps.microsoft.com/detail/9NV4BS3L1H4S)
- 💾 [GitHub Sayfası](https://github.com/QL-Win/QuickLook)
- 📦 [Son Sürüm (Release)](https://github.com/QL-Win/QuickLook/releases/latest)
- 🔌 [Plugin Listesi](https://github.com/QL-Win)

---

## 📝 Notlar

> Store sürümünde Aç/Kaydet penceresi önizlemesi yoktur (resmi wiki); sorun yaşarsan GitHub (`.msi`) veya WinGet sürümünü dene. Ok tuşlarıyla gezinme, önizleme penceresi odakta olmasa da çalışır. Windows Defender bazen QuickLook'u yanlış pozitif olarak işaretleyebilir - resmi kaynaktan indirdiğinden emin ol.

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

*Son güncelleme: 2026-11-29*
