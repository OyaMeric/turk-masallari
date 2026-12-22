# Açılış — halı ve çini yıldızı

**Sayfadaki yeri:** Açılış sahnesinin sağ yarısı. Telefonda yıldız görünmez, on motif sayfanın
üstünde iki sıralık bir şerit olur.
**SVG kimlikleri:** `m-cini` (yıldız, viewBox `0 0 240 240`), `m-kose` (köşe baklavası)
**Üretim:** SVG kodu olarak yazıldı, görsel üreticisi kullanılmadı. Vizedeki tek çizgili yıldız,
finalde yapay zekâ yardımıyla bu halıya dönüştürüldü.

## Tasarım prompt'u

> Açılışın sağ yarısını bir halı gibi kur: 4 sütun, 5 sıra. Köşelere iç içe baklava, kenardaki
> on göze on masalın motifi, ortaya sekiz köşeli Selçuklu yıldızı gelsin. Yıldız iki katmanlı
> olsun, içinde üç elma dursun. Göz zeminleri bordo, çini mavisi ve hardal sırayla dönsün,
> çizgiler parşömen rengi kalsın.

## Geometri

- Yıldız: merkez (120,120), 16 köşe; dış yarıçaplar 112 ve 88, iç köşeler bunların 0,765 katı.
  Bu oran, 45 derece döndürülmüş iki karenin üst üste gelmesiyle oluşan yıldızı verir.
- Elmalar: üst çubuktaki `elma-yol` çiziminin 1,8 katı
- Halı düzeni CSS ızgarasıdır; motif düğmelerini `haliyiCiz()` ekler

## Neden bu motif

Sekiz köşeli yıldız, Selçuklu çini ve ahşap işçiliğinde sık görülen bir motif. Ortadaki üç elma
"gökten üç elma düştü" kalıbından geliyor. Çevredeki her göz bir masala açıldığı için halı süs
değil, sitenin resimli içindekiler sayfası.
