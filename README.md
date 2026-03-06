# Vitrin

**Küçük işletmeler için modern e-ticaret platformu.**

Vitrin, online satışa geçmek isteyen küçük dükkanlar ve yerel üreticiler için hazırlanmış, kurulumu kolay, hızlı ve tam donanımlı bir e-ticaret çözümüdür. Kendi sunucunuzda çalışır — aylık platform komisyonu veya işlem ücreti yoktur.

> Tek bir VPS, tek bir komut, kendi online mağazanız.

---

## Ekran Görüntüleri

<table>
  <tr>
    <td><img src="screenshots/homepage.png" alt="Ana Sayfa" /></td>
    <td><img src="screenshots/products.png" alt="Ürünler" /></td>
  </tr>
  <tr>
    <td align="center"><b>Ana Sayfa</b></td>
    <td align="center"><b>Ürünler</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/product-detail.png" alt="Ürün Detay" /></td>
    <td><img src="screenshots/checkout.png" alt="Sipariş" /></td>
  </tr>
  <tr>
    <td align="center"><b>Ürün Detay</b></td>
    <td align="center"><b>Sipariş</b></td>
  </tr>
  <tr>
    <td><img src="screenshots/admin-dashboard.png" alt="Admin Panel" /></td>
    <td><img src="screenshots/admin-orders.png" alt="Sipariş Yönetimi" /></td>
  </tr>
  <tr>
    <td align="center"><b>Admin Panel</b></td>
    <td align="center"><b>Sipariş Yönetimi</b></td>
  </tr>
</table>

---

## Özellikler

### Mağaza

- Ürün kataloğu — kategoriler, galeri, varyantlar, fiyat, stok
- Gelişmiş filtreleme — kategori, fiyat aralığı, arama, sıralama
- Hızlı önizleme (Quick View) ve favori listesi
- Yorum ve puanlama sistemi (moderasyonlu)
- Responsive tasarım — mobil, tablet, masaüstü
- SEO optimizasyonu — sitemap, robots.txt, meta etiketleri

### Sipariş

- Sepet ve sipariş formu (ad, telefon, adres, not)
- WhatsApp üzerinden sipariş iletimi
- Sipariş takip sayfası (numara + telefon ile)
- İndirim kodu desteği (yüzde/sabit, minimum tutar, kullanım limiti, son kullanma)
- Stok kontrolü — sipariş anında otomatik düşüş

### Admin Paneli

- Ürün yönetimi — tekli ekleme, CSV toplu içe aktarma, stok takibi
- Sipariş yönetimi — durum güncelleme, sipariş geçmişi
- Müşteri yönetimi — sipariş geçmişi, notlar
- İndirim kodu yönetimi ve analitik
- Blog yönetimi — yazı, kategori, etiket
- Sayfa yönetimi (Hakkımızda, İletişim, SSS)
- Landing page editörü — hero, banner, öne çıkan ürünler
- Tema editörü — renkler, logo, font
- Görsel optimizasyonu — otomatik WebP, thumbnail, sıkıştırma
- Aktivite logu — tüm admin işlemleri kayıt altında
- Veritabanı yedekleme (tek tık JSON export)
- Stok geçmişi ve analitik dashboard

### Teknik

- **Next.js 16** (App Router, Turbopack)
- **SQLite** (better-sqlite3) — harici veritabanı gerekmez
- **Tailwind CSS** — modern, responsive UI
- **TypeScript** — tip güvenli, bakımı kolay
- **Sharp** — sunucu taraflı görsel işleme
- Tek VPS'te çalışır, Docker opsiyonel

---

## Güvenlik

Vitrin, production-ready güvenlik önlemleriyle birlikte gelir:

- Güvenlik başlıkları (CSP, HSTS, X-Frame-Options, nosniff)
- Rate limiting — rota bazlı istek sınırlaması
- Girdi sanitizasyonu — HTML/XSS temizleme
- Dosya yükleme doğrulama — magic byte kontrolü
- Zamanlama güvenli şifre karşılaştırma
- Path traversal koruması
- Atomik veritabanı işlemleri (sipariş + stok + indirim)
- Başarısız giriş loglaması (IP ile)
- Ortam değişkeni doğrulama

---

## Mimari

```
Kullanıcı (Tarayıcı)
    │
    ▼
┌──────────────┐
│   Next.js    │  ← App Router + Middleware (rate limit)
│   Server     │
├──────────────┤
│   API Routes │  ← REST endpoints
├──────────────┤
│   SQLite DB  │  ← better-sqlite3 (WAL mode)
├──────────────┤
│   /uploads   │  ← Görseller (WebP + thumbnail)
└──────────────┘
    │
    ▼
  Tek VPS (DigitalOcean, Hetzner, vb.)
```

Harici servislere bağımlılık yoktur — veritabanı, dosya depolama ve uygulama aynı sunucuda çalışır.

---

## Hızlı Kurulum

```bash
# 1. Klonla
git clone https://github.com/KULLANICI/vitrin.git
cd vitrin

# 2. Bağımlılıkları kur
npm install

# 3. Ortam değişkenlerini ayarla
cp .env.example .env.local
# ADMIN_PASSWORD ve SESSION_SECRET değerlerini düzenle

# 4. Çalıştır
npm run dev        # Geliştirme
npm run build      # Production build
npm start          # Production sunucu
```

Varsayılan admin paneli: `siteadiniz.com/admin`

---

## Kimler İçin?

| İşletme Türü | Örnek |
|---|---|
| Yerel gıda üreticileri | Pekmez, bal, reçel, kuruyemiş |
| El yapımı ürün satıcıları | Sabun, takı, seramik |
| Küçük marketler | Mahalle bakkalı, organik market |
| Çiftlik satış noktaları | Doğrudan üreticiden tüketiciye |
| Butik mağazalar | Özel koleksiyon, niş ürünler |

---

## Neden Vitrin?

| | Vitrin | Shopify / Trendyol / Etsy |
|---|---|---|
| Aylık ücret | Yok (sadece sunucu) | Aylık abonelik |
| Komisyon | %0 | %3–15 per işlem |
| Veri sahipliği | Tamamen sizde | Platform kontrolünde |
| Özelleştirme | Sınırsız | Sınırlı |
| Bağımlılık | Kendi sunucunuz | Platform kapanırsa? |

---

## Teknoloji

| Katman | Teknoloji |
|---|---|
| Frontend | Next.js 16, React, Tailwind CSS |
| Backend | Next.js API Routes, TypeScript |
| Veritabanı | SQLite (better-sqlite3) |
| Görsel İşleme | Sharp |
| Deployment | Tek VPS (Node.js) |

---

## Demo

Canlı demo ve kurulum desteği için iletişime geçin:

**E-posta:** ugur@uguryuce.dev

---

## Lisans

Bu proje özel lisanslıdır. Kaynak kodu izinsiz dağıtılamaz.
Demo ve satın alma için iletişime geçin.
