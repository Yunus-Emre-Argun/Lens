<div align="center">

<img src="docs/images/lens-icon.png" alt="Lens ikonu" width="120" />

# Lens

**Bir görsel ver, benzer ürünleri bulsun.**

Nevresim/tekstil desenleri için yapay zekâ destekli, tamamen yerel çalışan
görsel benzerlik arama uygulaması.

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6?logo=windows)
![.NET](https://img.shields.io/badge/.NET-8%20WPF-512BD4?logo=dotnet)
![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-CPU-005CED?logo=onnx)
![Model](https://img.shields.io/badge/model-CLIP%20ViT--B%2F16-F7931E)
![Durum](https://img.shields.io/badge/durum-pilot%20%2F%20MVP-yellow)

</div>

<p align="center">
  <img src="docs/images/lens-search.png" alt="Lens arama ekranı" width="100%" />
</p>

---

## 🧩 Problem → Çözüm

| 😩 Önce | ✅ Lens ile |
|---|---|
| Binlerce eski ürün görseli arasında "bunu daha önce üretmiş miydik?" sorusu elle, gözle aranıyor. | Görseli sürükle-bırak → saniyeler içinde en benzer adaylar **benzerlik yüzdesiyle** sıralanıyor. |
| Dosya adları tutarsız, metinle arama işe yaramıyor. | Arama **görselin kendisi** üzerinden yapılıyor; dosya adına ihtiyaç yok. |
| Bulut servisine ürün görseli göndermek istenmiyor. | Her şey **kullanıcının bilgisayarında** çalışıyor; internet gerekmiyor. |

> Lens kesin "bu ürün" kararı vermez — **en yakın adayları gösterir, son kararı kullanıcı verir.**
> Öncelik *recall*: doğru ürünü kaçırmak, birkaç fazla aday göstermekten daha kötü kabul edilir.

## ⚙️ Nasıl Çalışır?

```mermaid
flowchart LR
    A[🖼️ Sorgu görseli<br/>sürükle-bırak] --> B[🧠 AI modeli<br/>görseli vektöre çevirir]
    C[📁 Ürün klasörü<br/>yerel veya ağ] --> D[🗂️ Index<br/>tek sefer çıkarılır, cache'lenir]
    B --> E[📐 Cosine benzerlik]
    D --> E
    E --> F[🏆 Eşiği geçen<br/>en benzer sonuçlar]
```

1. **Klasörü seç** — ürün görsellerinin olduğu klasör (yerel ya da `\\sunucu\pay`).
2. **Indexle** — her görselin "parmak izi" (embedding) bir kez çıkarılır ve klasörün içine kaydedilir; ekip aynı index'i paylaşır.
3. **Ara** — sorgu görselini bırak, minimum benzerlik eşiğini ve sonuç sayısını seç.
4. **Karşılaştır** — sonuçlara tıklayıp büyük önizlemede yan yana incele.

## ✨ Öne Çıkanlar

- 🖱️ **Sürükle-bırak** ile sorgu, çift tıkla büyük önizleme
- 🎚️ **Minimum benzerlik (%)** ve **en fazla sonuç** ayarı
- 🔄 **Otomatik index güncelleme** — yeni/değişen/silinen dosyalar aramadan önce algılanır
- 🌐 **Ağ klasörü desteği** — paylaşılan index, tek-yazarlı kilit, atomik kayıt
- 🛡️ **Hata toleransı** — bozuk/desteklenmeyen dosyalar aramayı durdurmaz, ayrıca raporlanır
- 🔒 **Tamamen offline** — görseller hiçbir yere gönderilmez
- 📦 **Tek tıkla kurulum** — ClickOnce paketi, .NET kurulumu gerektirmez

## 🕰️ Gelişim

<table>
  <tr>
    <th>İlk MVP</th>
    <th>Güncel arayüz</th>
  </tr>
  <tr>
    <td><img src="docs/images/lens-mvp.png" alt="Lens ilk MVP arayüzü" /></td>
    <td><img src="docs/images/lens-search.png" alt="Lens güncel arayüz" /></td>
  </tr>
</table>

> Güncel ekran görüntüsündeki **model seçimi (DINOv2 Base)** ayrı bir pilot branch'te
> denenmektedir; ana uygulama şu an **CLIP ViT-B/16** kullanır.

## 🛠️ Teknoloji

| Katman | Kullanılan |
|---|---|
| Arayüz | C# · .NET 8 · WPF |
| AI çıkarımı | ONNX Runtime (CPU) · CLIP ViT-B/16 görüntü encoder'ı |
| Görsel işleme | SixLabors.ImageSharp |
| Arama | Cosine similarity (brute-force, binlerce görsel için yeterli) |
| Depolama | Klasör içinde JSON index (`.lens/index.json`) — veritabanı yok |
| Model deneyleri | Python (`benchmark/`) — yalnızca geliştirme aracı |

## 🚀 Hızlı Başlangıç

```bash
git clone https://github.com/Yunus-Emre-Argun/Lens.git
cd Lens
dotnet build Lens.sln
dotnet run --project src/Lens.Desktop
```

> ONNX model dosyası boyutu nedeniyle repoda yoktur; yerleştirme adımları:
> [`docs/DEVELOPMENT_SETUP.md`](docs/DEVELOPMENT_SETUP.md) · model bilgisi: [`docs/MODEL_CARD.md`](docs/MODEL_CARD.md)

## 📚 Daha Fazlası

<details>
<summary><b>Teknik dokümantasyon</b></summary>

| Doküman | İçerik |
|---|---|
| [`ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Mimari ve veri akışı |
| [`MODEL_CARD.md`](docs/MODEL_CARD.md) | CLIP ONNX modeli |
| [`DEVELOPMENT_SETUP.md`](docs/DEVELOPMENT_SETUP.md) | Geliştirme ortamı kurulumu |
| [`DEPLOYMENT.md`](docs/DEPLOYMENT.md) · [`CLICKONCE.md`](docs/CLICKONCE.md) | Dağıtım ve kurulum paketi |
| [`DECISIONS.md`](docs/DECISIONS.md) | Alınan / bekleyen kararlar |
| [`ROADMAP.md`](docs/ROADMAP.md) | Faz faz gelişim |
| [`PRODUCTION_CHECKLIST.md`](docs/PRODUCTION_CHECKLIST.md) | Production öncesi açık maddeler |
| [`DATA_PRIVACY.md`](docs/DATA_PRIVACY.md) | Veri gizliliği notu |
| [`CHANGELOG.md`](CHANGELOG.md) | Sürüm geçmişi |

</details>

<details>
<summary><b>Bilinen kısıtlar</b></summary>

- Proje pilot/MVP aşamasındadır; production onayı henüz yoktur.
- Gerçek ~5000 görsellik veri setinde ölçüm ve fabrika rollout'u bekliyor.
- Final model seçimi (CLIP) geri alınabilir bir karardır.
- `SixLabors.ImageSharp` ticari kullanım lisansı teyit edilmelidir ([`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)).
- Kapsam dışı: metin arama, login, ürün ekleme/CRUD, raporlama.

</details>
