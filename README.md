# Fried Chiko Bakırköy — web sitesi

Tek sayfalık, derleme gerektirmeyen statik site. Cloudflare Pages üzerinden yayınlanır; `main` dalına gelen her değişiklik birkaç dakika içinde siteye yansır.

## Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Sitenin tamamı: tasarım, metinler, menü, çerez onayı, Meta Pixel |
| `favicon.svg` | Tarayıcı sekmesindeki horoz ikonu |
| `robots.txt` | Arama motorlarına siteyi taramalarına izin verir |
| `img/` | Fotoğraflar. `hero`, `smash` ve `g-*` dosyaları Instagram hesabından; `box`, `tenders`, `chicken` Trendyol Yemek menüsünden. `og.jpg` link paylaşılınca görünen önizleme |

## Sık yapılacak değişiklikler

Hepsi `index.html` dosyasının en altındaki `<script>` bölümünde:

- **Menü:** `MENU` listesi. Her satır `[ad, sağdaki etiket, açıklama, rozet]`. Fiyat bilerek yok; platformlar arasında farklılaştığı için güncel fiyat Trendyol Yemek'te.
- **Soslar:** `SAUCES` listesi.
- **Menüden seçmeler:** `PICKS` listesi — fotoğraflı dört kart. Her satır `[ad, açıklama, fotoğraf, alt metin]`.
- **Fotoğraflar:** fotoğrafı `img/` klasörüne koy, sonra `PHOTOS` içine yolunu yaz:
  ```js
  const PHOTOS = {
    hero: 'img/burger.jpg',
    gallery: [{ src: 'img/dukkan.jpg', alt: 'Fried Chiko Bakırköy dükkânı' }]
  };
  ```
  `hero` giriş bölümündeki kemerli vitrinin içine girer. `gallery` doluysa Instagram galerisi kendiliğinden açılır.
- **Meta Pixel:** reklam hesabı açılınca `PIXEL_ID` alanına pixel numarasını yaz. Pixel yalnızca ziyaretçi çerez onayı verirse yüklenir (KVKK). Sipariş butonlarına her tıklama Meta'ya `OrderClick` olayı olarak gider; `channel` değeri `trendyol`, `whatsapp`, `phone` veya `maps` olur.

## Yayın (Cloudflare Pages)

- Framework preset: **None**
- Build command: *(boş)*
- Build output directory: `/`
- Production branch: `main`

Alan adı alındığında Cloudflare → Custom domains bölümünden bağlanır; ardından `index.html` içindeki `og:image` adresi yeni alan adıyla güncellenir. Meta'da domain doğrulaması için kendi alan adı gerekir; `*.pages.dev` adresi doğrulanamaz.
