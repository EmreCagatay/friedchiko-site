# Fried Chiko Bakırköy — web sitesi

Tek sayfalık, derleme gerektirmeyen statik site. Cloudflare Pages üzerinden yayınlanır; `main` dalına gelen her değişiklik birkaç dakika içinde siteye yansır.

## Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Sitenin tamamı: tasarım, metinler, menü, çerez onayı, Meta Pixel |
| `favicon.svg` | Tarayıcı sekmesindeki horoz ikonu |
| `robots.txt` | Arama motorlarına siteyi taramalarına izin verir |
| `img/` | Fotoğraflar. `smash` ve `g-*` dosyaları Instagram hesabından (`hero.jpg` yedekte, şu an kullanılmıyor); `box`, `tenders`, `chicken` Trendyol Yemek menüsünden. `og.jpg` link paylaşılınca görünen önizleme |

## Renkler

Yalnız marka renkleri. Zemin logo kırmızısının koyu tonları (bordo): sayfa `#5e0b11`, koyu bantlar `#4c080d`, alt bilgi `#3f070b`, kartlar `#7d1016`. Yazı krem (`#fbf2e2`, soluk yazı `#e3cfc3`); vurgular, çizgiler ve ana buton hardal (`#f2b72c`); logo kırmızısı (`#cf1f26`) kayan bantta, baskı gölgelerinde, etiketlerde ve mühürde. Fotoğraflar ve kemerdeki çizim krem kartta, karanlıkta ışığı yanan vitrin camı gibi. Lacivert ve kahverengi yok. Değişkenler `index.html` içinde `:root` bölümünde.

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
  `hero` boşken giriş bölümündeki kemerli vitrinde çizim görünür (şu an böyle); bir fotoğraf yolu yazılırsa çizimin yerine o girer. `gallery` doluysa Instagram galerisi kendiliğinden açılır.
- **Meta Pixel:** reklam hesabı açılınca `PIXEL_ID` alanına pixel numarasını yaz. Pixel yalnızca ziyaretçi çerez onayı verirse yüklenir (KVKK). Butonlar şu olayları gönderir:

  | Buton | Meta olayı | Not |
  |---|---|---|
  | Trendyol (açık saatte) | `InitiateCheckout` | Satış kampanyasının optimize ettiği olay |
  | Trendyol (kapalı saatte) | `ClosedClick` (özel) | Sipariş sayılmaz |
  | WhatsApp, telefon | `Contact` | |
  | Yol tarifi | `FindLocation` | |
  | Hepsi | `OrderClick` (özel, `channel` + `open`) | Raporlama için |
  | Menü bölümü ekrana gelince | `ViewContent` | Sayfa başına bir kez |

- **Çalışma saatleri:** `HOURS` (Trendyol saatleri, İstanbul saati). Kapanış değişirse yalnızca burası güncellenir; `00:00` da çalışır.
- **Cloudflare Web Analytics:** Cloudflare panelinde Web Analytics → site ekle → çıkan token'ı `CF_TOKEN` alanına yaz. Çerez kullanmaz, onay gerektirmez.

## Yayın (Cloudflare Pages)

- Framework preset: **None**
- Build command: *(boş)*
- Build output directory: `/`
- Production branch: `main`

Alan adı alındığında Cloudflare → Custom domains bölümünden bağlanır; ardından `index.html` içindeki `og:image` adresi yeni alan adıyla güncellenir. Meta'da domain doğrulaması için kendi alan adı gerekir; `*.pages.dev` adresi doğrulanamaz.
