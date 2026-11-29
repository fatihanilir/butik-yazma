# Butik Yazma — devam notu

Bu dosya, bilgisayar değişince aynı işe kaldığı yerden devam etmek için yazıldı.
Son güncelleme: 29 Kasım 2026. Son commit: `321dd5b`.

Repo: https://github.com/fatihanilir/butik-yazma.git
Canlı site: https://www.butikyazmakatalog.com/
Admin: https://admin.butikyazmakatalog.com/

## Proje yapısı

Monorepo. Üç parça ayrı Railway servisi olarak deploy edilir.

| Klasör | Ne | Lokal |
|--------|----|-------|
| `frontend` | Müşteri katalog (Vite + React) | http://localhost:3000 |
| `admin` | Admin paneli (Vite + React) | http://localhost:3001 |
| `backend` | Express + PostgreSQL API | port 4000 |

Lokal çalıştırma (proje kökünden):

```powershell
cd C:\Users\Fatih-ANILIR\Desktop\ButikYazma
npm install
npm run dev
```

Migration:

```powershell
npm run migrate
```

## Railway servisleri

Ekranda dört kart var. Hangisinin ne olduğu:

| Kart | Rol |
|------|-----|
| **butik-yazma** | Backend API. Migration ve `npm run migrate` burada, Console sekmesinde. |
| **Postgres** | Veritabanı. Migration bu karta yazılmaz. |
| **Butik Yazma** | Müşteri sitesi (`www.butikyazmakatalog.com`). Start Command: `npm start` |
| **admin** | Admin paneli (`admin.butikyazmakatalog.com`). Start Command: `npm start` |

`sort_order` migration'ı (`005_product_sort_order.sql`) production'da **butik-yazma → Console** içinde `npm run migrate` ile çalıştırıldı. Çıktı: `completed 5 file(s)`. Tekrar çalıştırmaya gerek yok; migration dosyaları `if not exists` ile güvenli.

Lokal `.env` eski bir veritabanı adresine bakıyorsa `ENOTFOUND` verir. Canlı site Railway env kullanır; lokal hata canlıyı bozmaz.

## Müşteri sitesinde şu an geçerli davranış

- Fiyat kartlarda yok. Detayda fiyat varsa tutar, yoksa **Toptan alım için fiyat sorunuz.**
- Fiyatı olmayan üründe **WhatsApp'tan Sor** pasif. Instagram butonu her zaman açık. WhatsApp linki hâlâ `https://wa.me/` (numara eklenmedi).
- Arama ürün kodu ile, **Ara** butonu var.
- Bedenler: Standart ya da M/L. İkisi birden stokta olamaz. Ekranda adet yok, sadece Stokta / Tükendi.
- **Tümü** seçiliyken tüm görseller gelir, beden/stok listesi gelmez. Yazı: *Beden bilgisi icin renk seciniz*. Belirli renk seçilince sadece o rengin bedenleri.
- Ürün detayına girince varsayılan seçim **Tümü**. Ana sayfadaki slider'da hangi renk görünüyorsa ona gitmez.
- Ana sayfada tüm bedenler bitmişse görsel üstünde **Tükendi**. Detayda rozet renk bazlı: o rengin tüm bedenleri bittiyse görünür. Örnek: mavi M stokta, L yoksa rozet yok.
- Yapay zekâ ibaresi:
  - Anasayfa, grid'den hemen önce ve en altta: *Görsellerde yapay zekâ ile oluşturulmuş dijital model kullanılmıştır.*
  - Ürün detayı, galerinin altında: *Bu görselde yapay zekâ ile oluşturulmuş dijital model kullanılmıştır.*
- Hero metni (CSS `uppercase` Türkçe İ/I bozduğu için metin doğrudan büyük harfle yazılı):
  - YAZIN ENERJİSİNİ TAŞIYAN OTANTİK TASARIMLAR
  - Rahat, renkli ve özgür...
- Renkler: arka plan ve hero `#E8DFD1`, butonlar `#7A8764`. Yazılar koyu zeytin-kahve, okunaklı. Tükendi rozeti `#8B5A4A`.
- `index.html` dili `lang="tr"`.

## Admin panelinde şu an geçerli davranış

- Ürün sırası manuel. Oklar (↑ ↓) ve sürükle-bırak. Üstteki ürün müşteri anasayfasında önce görünür. Stok veya renk değişince sıra kendiliğinden değişmez.
- Yeni eklenen ürün **en üste** gelir (`min(sort_order) - 1`). Sonra istenirse elle kaydırılır.
- Ürün düzenlerken renk bloklarının (`colorBlock`) sırası ok / sürükle ile değişir. Kayıt `sort_order` olarak gider; müşteri renk butonları ve Tümü galerisi bu sırayı kullanır.
- Görsel sırası: yeni yüklenen görsel listenin **başına** gelir. Ok ve sürükle ile değiştirilir. **Ana** seçimi kayıtta korunur.
- Renk adı input'u telefonda her harfte klavyeyi kapatıyordu. Sebep: React `key` renk adına bağlıydı. Düzeltme: sabit `clientKey`. Commit `ff5ac4a`.
- Standart stok girilince M/L kapanır; M veya L stok girilince Standart kapanır. Kayıt sadece aktif beden grubunu yollar.

## Önbellek

Normal tarayıcı eski `index.html` tuttuğu için gizli pencerede güncel, normal pencerede eski site görünüyordu. Çerez değil.

`frontend/server.mjs` ve `admin/server.mjs`:

- `index.html` → `Cache-Control: no-cache, must-revalidate`
- `/assets/*` → uzun cache (dosya adı her build'de değişir)

Railway Start Command her iki frontend servisinde **`npm start`** olmalı. Eski komut `npx serve ...` ise bu düzeltme çalışmaz. Bu değişiklikten sonra bir kez Ctrl+F5; sonraki deploy'larda normal yenileme yeterli olmalı.

## Veritabanı

Migration dosyaları `backend/migrations/`:

1. `001_init.sql`
2. `002_product_colors.sql`
3. `003_product_code_nullable_price.sql`
4. `004_uploaded_files.sql` — görseller PostgreSQL'de, redeploy'da kaybolmasın diye
5. `005_product_sort_order.sql` — katalog sırası. Production'da çalıştırıldı.

Görseller `/uploads/...` üzerinden servis edilir.

## Bilinçli olarak yapılmayanlar

- Tümü butonu kaldırılmadı; stok göstermiyor, sadece görselleri gösteriyor.
- Stok veya yeni renk eklenince ürün otomatik üste çıkmıyor. Sıra admin'den elle.
- WhatsApp numarası bağlanmadı (`https://wa.me/`).
- Admin paneli renk paleti müşteri sitesindeki bej/zeytin paletine çekilmedi; admin eski gül kurusu temada.

## Yeni bilgisayarda devam

```powershell
git clone https://github.com/fatihanilir/butik-yazma.git
cd butik-yazma
npm install
```

Ortam dosyaları git'te yok. `backend/.env.example`, `frontend/.env.example`, `admin/.env.example` kopyalanıp doldurulur. Canlı veritabanı için Railway → Postgres veya **butik-yazma → Variables** içindeki `DATABASE_URL` gerekir. Onu repoya yazmayın.

Push akışı (PowerShell, proje kökü):

```powershell
git status
git add .
git commit -m "kisa aciklama"
git push origin main
```

Branch: `main`. Remote: `origin` → `https://github.com/fatihanilir/butik-yazma.git`.
