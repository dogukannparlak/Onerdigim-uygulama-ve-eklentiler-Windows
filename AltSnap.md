# 🛠️ AltSnap

> **Kısa Açıklama:** Alt tuşuna basılı tutarak pencereleri başlık çubuğuna tıklamadan taşımanı ve yeniden boyutlandırmanı sağlar.

1.68 · Windows 10/11 · Ücretsiz · Sistem Araçları

---

## 📌 Genel Bakış

AltSnap, Linux'taki gibi **Alt + sürükle** ile pencere taşımayı Windows'a getirir. Başlık çubuğuna hassas tıklama zorunluluğu kalkar; pencere içinde istediğin yerden tutup hareket ettirebilirsin. [AltDrag](https://stefansundin.github.io/altdrag/)'in güncel ve sürdürülen sürümüdür.

![AltSnap pencere taşıma ve yeniden boyutlandırma kısayolları (çizim)](assets/altsnap/altsnap.png)

*Çizim: Claude ile üretildi*


---

## ✨ Öne Çıkan Özellikler

- **Alt + taşı** - Pencere içinde herhangi bir noktadan sürükle
- **Alt + yeniden boyutlandır** - Sağ tıkla; tıkladığın kenar/köşeye göre boyutlandır
- **Kenara sürükle** - Monitör kenarına götürünce yarım veya tam ekran yerleşir (Aero Snap)

---

## 📥 İndirme ve Kurulum

### Yöntem 1: GitHub Releases ( Önerilen )

1. [GitHub Releases](https://github.com/RamonUnch/AltSnap/releases) sayfasına git
2. Kurulum dosyasını indir ve kur: 64-bit için `AltSnap1.68-x64-inst.exe`, 32-bit için `AltSnap1.68-inst.exe` (kurulum gerektirmeyen taşınabilir `bin` zip paketleri de var; ARM64 için `bin_ARM64.zip`)

### Yöntem 2: WinGet (Terminal)

```powershell
winget install AltSnap.AltSnap
```

### Yöntem 3: UniGetUI

> UniGetUI açıkken arama çubuğuna **AltSnap** yaz ve kur.

---

## ⚙️ İlk Kurulum ve Önerilen Ayarlar

Ayarlar: Tepsi simgesine **çift tıkla**

1. **Simgeyi sabitle:** Bildirim alanında AltSnap simgesini her zaman görünür tut.
2. **Windows ile birlikte başlat:** General sekmesinden etkinleştir.
3. **Oyun öncesi kapat:** Tepsi simgesine **sol tık** - geçici olarak devre dışı kalır.

> 💡 **İpucu:** Pencere öne gelmezse sürüklerken **Ctrl** bas. Yönetici penceresi taşınmıyorsa tepsi menüsünden **Elevate** dene.

---

## 🚀 Temel Kullanım

### Pencere taşıma

1. **Alt** tuşuna basılı tut
2. Pencere içinde **sol tıkla** ve sürükle

### Pencere yeniden boyutlandırma

1. **Alt** tuşuna basılı tut
2. Pencere içinde **sağ tıkla** ve sürükle

### Kısayollar

| Kısayol | İşlev |
| ------- | ----- |
| `Alt` + sol tık + sürükle | Taşı |
| `Alt` + sağ tık + sürükle | Yeniden boyutlandır |
| `Ctrl` (sürüklerken) | Öne getir |
| Tepsi simgesi sol tık | Aç / kapat |

---

## ⚠️ Bilinen Sorunlar ve Çözümleri

| Sorun | Çözüm |
| ----- | ----- |
| Yönetici penceresi taşınmıyor | Tepsi menüsü → **Elevate** |
| Alt+Click çakışması (Photoshop, oyun vb.) | Tepsi simgesinden kapat veya Blacklist'e ekle |
| Antivirüs uyarısı | Geliştirici bazı motorlardaki uyarıların yanlış pozitif olduğunu belirtiyor; AltSnap başka uygulamalara DLL enjekte etmez. Resmi [GitHub Releases](https://github.com/RamonUnch/AltSnap/releases) kaynağından indir |

---

## 🔗 Faydalı Bağlantılar

- 💾 [GitHub Sayfası](https://github.com/RamonUnch/AltSnap)
- 📦 [İndirme (Releases)](https://github.com/RamonUnch/AltSnap/releases)
- 📖 [AltSnap Wiki](https://github.com/RamonUnch/AltSnap/wiki)

---

## 📝 Notlar

> Bazı gelişmiş seçenekler yalnız `AltSnap.ini` dosyasından açılır (tepsi simgesine orta tık). Birkaç gün alıştıktan sonra başlık çubuğuna tıklamak garip gelecek. Detaylı ayarlar ve gelişmiş özellikler için Wiki'ye bak.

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
