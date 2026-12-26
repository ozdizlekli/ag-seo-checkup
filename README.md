<p align="center">
  <img src="docs/banner.svg" alt="AG SEO Check Up" width="100%" />
</p>

<h1 align="center">AG SEO Check Up</h1>

<p align="center">
  <b>Bir URL girin; metin, teknik yapı ve yapay zekâ aramalarına uygunluk tek panelde incelensin.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8+-0f172a?style=flat-square&logo=php&logoColor=777BB4" alt="PHP" />
  <img src="https://img.shields.io/badge/MySQL-PDO-0f172a?style=flat-square&logo=mysql&logoColor=4479A1" alt="MySQL" />
  <img src="https://img.shields.io/badge/JavaScript-ES6-0f172a?style=flat-square&logo=javascript&logoColor=F7DF1E" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-CDN-0f172a?style=flat-square&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Chart.js-grafik-0f172a?style=flat-square&logo=chartdotjs&logoColor=FF6384" alt="Chart.js" />
  <img src="https://img.shields.io/badge/Google_Gemini-API-0f172a?style=flat-square&logo=googlegemini&logoColor=8E75B2" alt="Gemini" />
  <img src="https://img.shields.io/badge/PageSpeed-Insights-0f172a?style=flat-square&logo=pagespeedinsights&logoColor=4285F4" alt="PageSpeed Insights" />
</p>

<p align="center">
  <a href="#-neden">Neden?</a> •
  <a href="#-özellikler">Özellikler</a> •
  <a href="#-nasıl-çalışır">Nasıl Çalışır?</a> •
  <a href="#-puanlama">Puanlama</a> •
  <a href="#-kurulum">Kurulum</a>
</p>

---

## 💡 Neden?

Bir sitenin yalnızca arama sonuçlarında değil, **yapay zekâ cevaplarında da** anlaşılır olması gerekiyor. Metin, teknik altyapı ve yapay zekâya uygunluk ayrı ayrı incelendiğinde neyin önce düzeltileceği kaybolur. AG SEO Check Up bunları tek panelde toplar ve bulguları yapılacaklar listesine dönüştürür.

## ✨ Özellikler

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>✍️ Metin SEO</h3>
      Sayfa içeriğini çeker, okunabilirliği ölçer, anahtar kelime keşfeder ve meta title / description önerir.
    </td>
    <td width="50%" valign="top">
      <h3>🛠️ Teknik SEO</h3>
      Siteyi tarar; bağlantı, HTTPS, schema, mobil ve performans kontrollerinden ağırlıklı puan üretir.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🤖 AI SEO</h3>
      Site türünü tespit eder; <code>llms.txt</code>, yapılandırılmış veri, soru-cevap içeriği ve canonical gibi 8 başlıkta analiz sunar.
    </td>
    <td width="50%" valign="top">
      <h3>✅ Takip ve rapor</h3>
      Eksikleri yapılacaklar listesinde toplar, analiz geçmişini saklar ve PDF rapor sunar.
    </td>
  </tr>
</table>

## ⚙️ Nasıl Çalışır?

```mermaid
flowchart LR
    A([🔗 URL]) --> B[İçerik çekme<br/>ve tarama]
    B --> C[✍️ Metin analizi]
    B --> D[🛠️ Teknik denetim]
    B --> E[🤖 AI SEO analizi]
    C <--> G{{Gemini API}}
    E <--> G
    D <--> P{{PageSpeed API}}
    C & D & E --> F([✅ Yapılacaklar ve rapor])
```

## 📊 Puanlama

| Kategori | Ağırlık | |
|---|:---:|---|
| 🔍 Taranabilirlik ve indekslenebilirlik | **%30** | 🟨🟨🟨🟨🟨🟨 |
| ⚡ Performans | **%25** | 🟨🟨🟨🟨🟨 |
| 🔗 Site yapısı ve bağlantılar | **%15** | 🟨🟨🟨 |
| 🔒 Güvenlik ve HTTPS | **%10** | 🟨🟨 |
| 🧩 Yapılandırılmış veri | **%10** | 🟨🟨 |
| 📱 Mobil öncelik | **%10** | 🟨🟨 |

> Kritik sorunlar toplam puana üst sınır koyabilir; böylece iyi bir ortalama ciddi bir hatayı gizlemez.

## 🚀 Kurulum

**Gereksinimler:** PHP 8+ (`curl`, `dom`, `mbstring`, `pdo_mysql`), MySQL, Gemini ve PageSpeed API anahtarları.

```bash
git clone https://github.com/ozdizlekli/adresgezgini-aeo-tool.git
cd adresgezgini-aeo-tool

cp .env.example .env
cp src/textseo/.env.example src/textseo/.env   # anahtarlarınızı girin

php migrate.php
php -S localhost:8000                          # yalnızca geliştirme için
```

`http://localhost:8000/register.php` adresinden hesap oluşturup giriş yapın.

<details>
<summary><b>📁 Proje yapısı</b></summary>

```
adresgezgini-aeo-tool/
├── index.php            # Ana panel
├── api/                 # Müşteri, geçmiş, sitemap ve teknik denetim uçları
├── ai_seo/              # AI SEO arayüzü
├── src/TechnicalSeo/    # Tarayıcı, denetleyiciler, puanlama motoru
├── src/textseo/         # Metin SEO modülü
├── js/ · css/           # Arayüz
└── docs/                # README görselleri
```

</details>

<!--
## 🖼️ Ekranlar
Görselleri docs/screenshots/ içine ekleyip bu yorum işaretlerini kaldır.

| Metin SEO | Teknik SEO | AI SEO |
|:---:|:---:|:---:|
| ![Metin SEO](docs/screenshots/metin.png) | ![Teknik SEO](docs/screenshots/teknik.png) | ![AI SEO](docs/screenshots/ai.png) |

## 👩‍💻 Katkım
AdresGezgini yazılım mühendisliği stajı (Tem – Ağu 2026): [ne yaptığını yaz]
-->
