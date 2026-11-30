# 🛠️ EarTrumpet

> **Kısa Açıklama:** Windows'ta her uygulamanın ses seviyesini ayrı ayrı kontrol etmeni ve çıkış cihazını hızlıca değiştirmeni sağlar.

Güncel · Windows 10/11 · Ücretsiz · Sistem Araçları

---

## 📌 Genel Bakış

EarTrumpet, Windows'un varsayılan ses karıştırıcısının ötesinde uygulama bazlı ses kontrolü sunar. Discord, tarayıcı, oyun ve medya oynatıcısının sesini birbirinden bağımsız ayarlayabilir; kulaklık, hoparlör veya HDMI çıkışı arasında geçiş yapabilirsin. Microsoft Store Community Choice Awards 2022 kazananıdır.

![EarTrumpet tepsi simgesi eylemleri (çizim)](assets/eartrumpet/eartrumpet.png)

*Çizim: Claude ile üretildi*


---

## ✨ Öne Çıkan Özellikler

- **Uygulama bazlı ses** - Her programın seviyesi ayrı kaydırıcı
- **Cihaz yönetimi** - Varsayılan çıkış/giriş cihazını hızlı değiştir
- **Uygulamayı başka cihaza taşıma** - Bir uygulamanın sesini (ör. Discord) varsayılandan farklı bir çıkış cihazına yönlendir
- **Yapılandırılabilir kısayollar** - Ayarlardan klavye kısayolları tanımlanabilir
- **Sistem tepsisi** - Bildirim alanından anında erişim
- **Görsel ses çubukları** - Hangi uygulamanın ses verdiğini gör
- **Tema desteği** - Açık, koyu veya sistem teması
- **Ücretsiz** - Microsoft Store'dan güvenle kurulabilir

---

## 📥 İndirme ve Kurulum

### Yöntem 1: Microsoft Store ( Önerilen )

1. Microsoft Store'u aç
2. **EarTrumpet** ara (yayıncı: File-New-Project)
3. **Al** veya **Yükle** butonuna tıkla

[Direkt Store bağlantısı](https://www.microsoft.com/store/productId/9NBLGGH516XP)

> Otomatik güncelleme ve kolay kaldırma için Store sürümü tercih edilir.

### Yöntem 2: WinGet (Terminal)

```powershell
winget install File-New-Project.EarTrumpet
```

### Yöntem 3: UniGetUI

> UniGetUI açıkken arama çubuğuna **EarTrumpet** yaz ve kur.

### Yöntem 4: Chocolatey

```powershell
choco install eartrumpet
```

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

1. **Simgeyi sabitle:** Kurulumdan sonra bildirim alanındaki EarTrumpet simgesini görünür tut (gizliyse ok işaretine tıkla → sürükle).
2. **Başlangıçta aç (isteğe bağlı):** Ayarlar → Windows ile birlikte başlat.
3. **Tema:** Ayarlardan açık/koyu veya sistem temasını seç.

> 💡 **İpucu:** EarTrumpet ses yükseltmez; yalnızca Windows ses seviyesini uygulama bazında ayırır. Ek amplifikasyon için Volume Master gibi araçlar ayrı düşünülmeli.

---

## 🚀 Temel Kullanım

1. **Uygulama sesi:** Sistem tepsisindeki EarTrumpet simgesine tıkla. Ses çalan uygulamayı bul ve yalnız o kaydırıcıyı değiştir.
2. **Çıkış:** Karıştırıcının üst bölümündeki çıkış seçimini aç ve hedef ses aygıtını seç.

Tepsi simgesinde sol tık karıştırıcıyı, sağ tık ayarları açar. Tekerlek ana çıkış sesini değiştirir.

---

## ⚠️ Bilinen Sorunlar ve Çözümleri


| Sorun | Neden Olur | Çözüm |
| ----- | ---------- | ----- |
| EarTrumpet açılmıyor | Servis veya Store sorunu | Windows'u yeniden başlat; Store'dan güncelle |
| Ses kontrolü çalışmıyor | Windows Audio servisi | `services.msc` → Windows Audio → Yeniden Başlat |
| Uygulama listede yok | Uygulama ses üretmiyor | Sesli bir uygulama çalıştır; listeyi yenile |
| Kısayol çalışmıyor | Başka uygulama ile çakışma | Ayarlardan kısayolu yeniden tanımla |


---

## 🔗 Faydalı Bağlantılar

- 🏪 [Microsoft Store](https://www.microsoft.com/store/productId/9NBLGGH516XP)
- 💾 [GitHub Sayfası](https://github.com/File-New-Project/EarTrumpet)

---

## 📝 Notlar

> EarTrumpet Windows ses API'sini kullanır; ses sürücüsü veya üçüncü parti ses yazılımı çakışmalarında sorun çıkabilir. Volume Master ile birlikte kullanıldığında toplam ses çok yüksek olabilir - her iki kaydırıcıyı da kontrol et.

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
