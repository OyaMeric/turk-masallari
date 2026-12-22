# Türk Masalları Derlemesi

On Türk halk masalını, kaynaklarıyla birlikte, okumak için tek sayfada toplayan bir web
sayfası. Programlamaya Giriş dersi vize ödevi olarak başladı, final projesinde metin analizi ve
TDK sözlüğü bağlantısıyla genişledi.

**Site:** https://oyameric.github.io/turk-masallari/

**Vize videosu:** https://www.youtube.com/watch?v=QUA7ZG3FlRw

---

## Nasıl açılır

`index.html` dosyasına **çift tıkla**. Tarayıcıda açılır.

Sunucu ya da kurulum gerekmez. Masallar internetsiz okunur: dışarıdan yüklenen font, kütüphane,
görsel ya da CDN yok. İnternet yalnızca sözlük kelimelerinin anlamını TDK'dan getirmek için
gerekir; bağlantı yoksa sitenin kendi kısa açıklaması görünür.

---

## Ne yapıyor

- **Masal seçme ve gezinme** — Listeden ya da kenar menüden masala tıklanır; önceki/sonraki
  masal düğmeleri vardır. Her masala en fazla iki tıkla ulaşılır.
- **Arama** — Masal başlığında ve metnin içinde anlık arama. Eşleşen kelimeler okuma
  alanında işaretlenir.
- **Etikete göre süzme** — "dev", "aşk", "keloğlan" gibi etiketlerle liste daraltılır.
  Etiketler masal dosyalarının künyesinden toplanır, elle liste tutulmaz; birden çok masalda
  geçenler başta gösterilir, kalanlar tek tıkla açılır.
- **Masal listesi** — Her satırda masalın etiketleri, yaklaşık okuma süresi ve okunup okunmadığını
  gösteren elma vardır.
- **Başa dönüş** — Aşağı inince sağ altta "Başa dön" bağlantısı belirir; üstteki site adı da aynı işi görür.
- **Okuma ayarları** — Yazı boyutu (A− / A+, 18–28px), satır aralığı (sıkı / normal / geniş),
  okuma modu (açık / sepya / koyu). Ayarlar `localStorage`'a kaydedilir, tarayıcı izin
  vermezse sayfa yine çalışır.
- **Okuma ilerlemesi** — Sayfanın üstünde üç elma. Okudukça sırayla dolar; masal bitince
  üçüncüsü dolar ve masal listede "okundu" olarak işaretlenir.
- **Masal Sözlüğü** — Eski ve yöresel kelimelerin altı noktalıdır. Tıklanınca kısa bir açıklama
  ve TDK Güncel Türkçe Sözlük'teki anlamı açılır.
- **Masal sonu** — Masalın kelime bulutu, onu ötekilerden ayıran kelimeler ve kelimeleri en çok
  benzeyen masal.
- **Masalların dokusu** — On masalda sekiz ortak motifin ne sıklıkla geçtiğini gösteren harita.
  Yanındaki bulgulara tıklanınca ilgili sütun ya da satır öne çıkar.
- **Açılış halısı** — On masalın motifi bir halıda durur, her motif kendi masalını açar.
- **Duyarlı tasarım** — Masaüstünde iki sütun (kenar menü + okuma alanı), telefonda tek
  sütun ve açılır menü. 360px genişlikte yatay kaydırma yok.
- **Erişilebilirlik** — `lang="tr"`, anlamlı HTML etiketleri, klavye ile tam gezinme,
  görünür odak halkası, `aria-*` etiketleri, `prefers-reduced-motion` desteği.

---

## Metin analizi (Google Colab)

Sözlük kelimeleri, kelime bulutları, anahtar kelimeler, benzer masallar ve motif haritası
[`analiz/masal_analizi.ipynb`](analiz/masal_analizi.ipynb) notebook'undan gelir. Notebook sonuçları
`analiz.js` dosyasına yazar, site bu dosyayı okur. Grafikler `analiz/ciktilar/` klasöründedir.

## API: TDK sözlüğü

Bir sözlük kelimesine tıklanınca site `https://sozluk.gov.tr/gts?ara=kelime` adresine istek atar.
Gelen JSON'dan masala uyan anlam seçilip karta yazılır, sonuç tarayıcıda saklanır. Bu adresin
herkese açık resmî bir belgesi yok ve bazen yavaş cevap veriyor; bu yüzden her kelimenin bir kısa
açıklaması da var.

---

## Masalların seçimi

Ödev 8–12 masal istiyor; bu derlemede **10 masal** var:

1. Keloğlan ve Altın Bülbül
2. Hüsnü Yusuf
3. İncili Çadır
4. Mitişik Kız
5. Keloğlan ile Yılan, Köpek, Kedi ve Balık
6. Öksüz Kız
7. Korkak Adam ve Devler
8. Kırkıncı Oda
9. Üç Turunçlar
10. Üç Oğlan

Liste olduğu gibi korundu; hiçbiri çıkarılmadı, başka masal eklenmedi.

**Çeşitlilik:** Seçim tek bir masal tipine yığılmıyor. Keloğlan'ın yoksul-zeki kahramanlığı
(1, 5), aşk ve kavuşma (2, 9), üvey/öksüz evlat (6), hayvan dostluğu (5), dev masalları
(4, 7), cesaret ve mizah (7), yasak oda ve merak (8), üç kardeş motifi (9, 10) — hepsi ayrı
bir damardan geliyor. Etiketler bu temalara göre verildi.

---

## Masal metinleri nereden geliyor

**Metinler bu projede yazılmadı, yeniden anlatılmadı, özetlenmedi.** Her masal, kaynağından
alındığı gibi duruyor.

Metinler `masallar/` klasöründeki dosyalarda tutulur. Her dosyanın başında künye vardır:

```
---
baslik: Mitişik Kız
kaynak: (derleyen, kitap/site, yıl, bağlantı)
etiketler: dev, kızlar, akıl
---
Masal metni burada...
```

`derle.py` betiği (yerelde çalışır, repoda yer almaz) bu dosyaları okur ve `script.js` başındaki `MASALLAR` dizisini üretir.
Metin JSON olarak kaçışlanır; hiçbir kelimesi değişmez. Paragraflar boş satırla ayrılır,
paragraf içindeki satır sonları da korunur (masallardaki karşılıklı konuşmalar alt alta
yazılmış). Her masalın altında sayfada kaynak künyesi görünür.

```bash
python derle.py --iskelet   # eksik masal dosyalarını boş şablon olarak oluşturur
python derle.py             # dosyaları okur, script.js'i günceller, rapor yazdırır
```

Betik Python 3.8+ ile çalışır, hiçbir paket kurulumu gerektirmez. Bir dosya boşsa ya da
yoksa, o masalın metni sayfada `[METİN EKLENECEK]` olarak görünür ve betik bunu sonda
listeler.

**Şu anki durum:** On masalın metni de tam, toplam **13.849 kelime**. Eksik metin yok.

Kaynakların tam listesi ve lisans bilgileri: [`kaynaklar.md`](kaynaklar.md)

---

## Proje klasörü

```
/
├── index.html              # HTML sayfa yapısı
├── style.css               # Harici CSS dosyası
├── script.js               # Harici JavaScript dosyası
├── analiz.js               # Colab analizinin sonuçları (notebook üretir)
├── analiz/                 # Colab notebook'u ve grafikler
├── masallar/               # masal metinleri (10 dosya, künyeli)
├── gorsel-promptlari/      # sayfadaki her görselin tasarım yönergesi
├── README.md               # bu dosya
├── kaynaklar.md            # masal kaynakları
├── tasarim-notlari.md      # renk, yazı tipi, yerleşim kararlarının gerekçesi
├── kod-haritasi.md         # hangi CSS/JS bölümü ne işe yarar
├── yz-kullanimi.md         # kullanılan yapay zekâ araçları
└── rapor/                  # LaTeX şablonu ve PDF (ayrıca doldurulacak)
```

---

## Yapay zekâ kullanımı

Sayfanın kodu ve tasarımı yapay zekâ yardımıyla yazıldı; masal metinleri yazılmadı.
Ayrıntılı döküm: [`yz-kullanimi.md`](yz-kullanimi.md)

Sayfadaki bütün görseller (kilim şeridi, açılış halısı, on masal motifi, üç elma) yapay
zekâ yardımıyla, kod olarak yazılmış satır içi SVG'dir. Görsel üreten bir yapay zekâ aracı kullanılmadı. Her görselin
tasarım yönergesi `gorsel-promptlari/` klasöründe.

---

**Derleyen:** Oya Meriç Alpay


## External CSS ve JavaScript Yapılandırması

Vize projesindeki tek HTML dosyasında yer alan CSS ve JavaScript kodları, harici dosyalara ayrılarak proje yeniden yapılandırılmıştır.

### Dosya Yapısı

- `index.html`: Sayfanın HTML yapısı ve içerik alanları.
- `style.css`: Görsel tasarım, renkler, tipografi ve responsive düzenlemeler.
- `script.js`: Masal verileri, arama, filtreleme, okuma ayarları, üç elmalı okuma ilerlemesi ve yer imi özellikleri.

### Çalıştırma

`index.html`, `style.css`, `analiz.js` ve `script.js` aynı klasörde tutulmalıdır. Projeyi çalıştırmak için `index.html` dosyasını tarayıcıda açmak yeterlidir. Ek kurulum gerektirmez.

### Yapılan Değişiklik

CSS ve JavaScript kodları harici dosyalara taşınmış; mevcut tasarım, masal metinleri ve kullanıcı etkileşimleri korunmuştur.
