# 🛠️ UniGetUI

> **Kısa Açıklama:** WinGet, Chocolatey, Scoop ve diğer paket yöneticilerini tek grafik arayüzden kurman, güncellemen ve kaldırmanı sağlar.

Güncel · Windows 10/11 · Ücretsiz / açık kaynak · Sistem Araçları

---

## 📌 Genel Bakış

UniGetUI (eski adı WingetUI; Mart 2026'dan beri Devolutions tarafından sürdürülüyor, MIT lisanslı ve ücretsiz), Windows'ta komut satırı bilgisi gerektirmeden yazılım kurulumu ve güncellemesi yapmanı sağlar. WinGet, Chocolatey, Scoop, pip, npm ve .NET Tool paketlerini tek yerden yönetir. Bu repodaki diğer uygulama rehberlerinde geçen "UniGetUI ile kur" yöntemi bu aracı kullanır.

![UniGetUI yazılım güncellemeleri ekranı](assets/unigetui/unigetui.png)

*Kaynak: https://github.com/Devolutions/UniGetUI (media/UniGetUI-Image.png) · Lisans: MIT*


---

## ✨ Öne Çıkan Özellikler

- **Tek arayüz** - Birden fazla paket yöneticisini birleştirir
- **Arama ve keşif** - Paket adı veya açıklama ile ara
- **Toplu işlem** - Birden fazla paketi aynı anda kur, güncelle veya kaldır
- **Otomatik güncelleme** - Güncelleme bildirimi ve zamanlanmış kontrol
- **Export/Import ve yedek** - Paket listesini dışa aktar, yerel dosyaya veya gizli GitHub Gist'e yedekle, başka PC'ye aktar
- **Paket başına seçenekler** - Her pakete özel kurulum anahtarı, eski sürüm kurma, güncellemeyi atlama
- **Türkçe dil desteği** - 30+ dil arasında Türkçe mevcut

---

## 📥 İndirme ve Kurulum

### Yöntem 1: Microsoft Store ( Önerilen )

1. Microsoft Store'u aç
2. **UniGetUI** ara (yayıncı: Devolutions)
3. **Al** veya **Yükle** butonuna tıkla

> Otomatik güncelleme için Store sürümü tercih edilir.

### Yöntem 2: WinGet (Terminal)

```powershell
winget install --exact --id Devolutions.UniGetUI
```

> Eski paket adı `MartiCliment.UniGetUI` artık geçerli değil; `Devolutions.UniGetUI` kullan.

### Yöntem 3: GitHub Release

1. [GitHub Releases](https://github.com/Devolutions/UniGetUI/releases) sayfasına git
2. `UniGetUI.Installer.x64.exe` (ARM64 için `UniGetUI.Installer.arm64.exe`) indir; kurulum gerektirmeyen taşınabilir `.zip` paketleri de var
3. Çalıştır

Scoop ve Chocolatey ile de kurulur: `scoop bucket add extras` + `scoop install extras/unigetui` veya `choco install unigetui`.

> ⚠️ Resmî sürüm yalnızca [devolutions.net/unigetui](https://devolutions.net/unigetui/) ve GitHub deposundadır; `wingetui.com` ve `unigetui.com` sahte sitelerdir, projenin README'si de bunlara karşı uyarır.

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

1. **Yönetici izni:** İlk açılışta UAC onayını ver
2. **Dil:** Ayarlar → Dil → **Türkçe** seç
3. **Winget kontrolü:** Ana ekranda Winget'in algılandığını doğrula; algılanmıyorsa [App Installer](https://apps.microsoft.com/detail/9NBLGGH4NNS1) güncelle
4. **Güncelleme kontrolü:** Ayarlar → otomatik güncelleme bildirimini aç

> 💡 Çoğu kullanıcı yalnızca WinGet yeterli; Chocolatey ve Scoop isteğe bağlı ek paket kaynaklarıdır.

---

## 🚀 Temel Kullanım

### Paket kurma

1. UniGetUI'yi aç
2. Arama çubuğuna uygulama adını yaz (ör. **Everything**, **VLC**)
3. Paketi seç → **Yükle** / **Install**
4. Kurulum tamamlanınca listede görünür

**Örnek kontrol:** Aramada aynı adla iki satır çıkarsa satıra tıklayıp **paket kimliği**, **kaynak** ve **yayıncı** bilgilerini karşılaştır. İndirmek istediğin resmî paketle eşleşen satırı seç ve kurulumdan önce kaynağı son kez doğrula.

### Paket güncelleme ve kaldırma

1. Sol menüden **Güncellemeler** veya **Yüklü paketler** sekmesine git
2. Güncellenecek paketleri seç → **Güncelle**
3. Kaldırmak için pakete sağ tık → **Kaldır**

### Klavye kısayolları

| Kısayol | İşlev |
| ------- | ----- |
| `Ctrl + F` | Arama |
| `Ctrl + R` / `F5` | Listeyi yenile |
| `Ctrl + A` | Listedeki tümünü seç |

---

## ⚠️ Bilinen Sorunlar ve Çözümleri

| Sorun | Neden Olur | Çözüm |
| ----- | ---------- | ----- |
| Paket kurulamıyor | Winget veya izin sorunu | Terminali yönetici aç; `winget install --id Paket.Adı` ile dene |
| Winget algılanmıyor | App Installer eski | Microsoft Store'dan App Installer güncelle |
| Erişim reddedildi | UAC / antivirus | UniGetUI'yi yönetici olarak çalıştır; güvenlik duvarı istisnası ekle |
| Açılmıyor / çöküyor | Bozuk kurulum veya eski sürüm | Güncel kurucuyu (`UniGetUI.Installer.x64.exe`, ARM64 için `.arm64.exe`) yeniden çalıştır; resmi sürümler NativeAOT derlemesidir, ayrıca .NET kurmak gerekmez (kaynak: resmi README) |
| Yavaş arama | Önbellek | Ayarlardan önbelleği temizle ve listeyi yenile |

---

## 🔗 Faydalı Bağlantılar

- 🌐 [Resmi Web Sitesi](https://devolutions.net/unigetui/)
- 💾 [GitHub Sayfası](https://github.com/Devolutions/UniGetUI)
- 📖 [Dokümantasyon](https://github.com/Devolutions/UniGetUI/wiki)

---

## 📝 Notlar

> Bir paket UniGetUI'de kurulmazsa sorun çoğu zaman WinGet kaynağındadır - aynı komutu PowerShell'de `winget install --id ...` ile dene. npm/pip paketleri geliştirici araçları içindir; günlük yazılım kurulumu için WinGet yeterlidir.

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
