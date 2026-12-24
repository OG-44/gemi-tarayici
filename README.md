# Gemi Tarayıcım

Telefonda açılan kişisel bir günlük sayfa. Adresi: https://og-44.github.io/gemi-tarayici/

## Neler var

- **Haberler:** Türkiye, Dünya, Ekonomi, Denizcilik ve Sismik bölümleri var. Enerji, Bilim ve Malatya bölümleri hazır ama kapalı. Her habere 1–5 arası bir önem puanı verilir ve en önemli haber en üstte durur. "En önemliler" sekmesi bütün bölümlerin haberlerini tek listede gösterir.
- **Gündem:** Twitter (X) ve Google'da Türkiye'de en çok konuşulan konular. Her konu için neden gündemde olduğu, ilgili haberlerden yazılır. Ekşi Sözlük robotları engellediği için kullanılmaz.
- **Sismik Nav:** Sismik navigasyon ve sismik gemi üzerine günlük bir çalışma sayfası. İçinde bir "How to" (nasıl yapılır), "What if" (ya şöyle olursa) durumları, terimler ve kısa bir test bulunur.
- **Söz:** Günün özlü sözü ve dört az bilinen bilgi.
- **İlanlar, İngilizce ve Kişisel:** İlk uygulamadakilerle aynı. Veteriner ve Arsa bölümleri hazır ama kapalı.

## Ne zaman yenilenir

Haberler, gündem ve ilanlar günde dört kez yenilenir: yaklaşık 09:00, 13:00, 17:00 ve 21:00'de (TR saati). Dersler, söz ve çalışma sayfası her sabah bir kez gelir. İstediğin an yenilemek için ana sayfadaki **Şimdi tara** düğmesine bas.

## Tarayıcı açma, kapama ve ekleme

Alttaki **Tarayıcılar** sekmesine git.

- Bir bölümü açmak ya da kapatmak için yanındaki **Aç** / **Kapat** düğmesine tek dokun.
- Hazır öneriyi eklemek için öneriye dokun (Hava ve deniz, Futbol, COLREG ve diğerleri).
- Kendi tarayıcını eklemek için ad ve açıklama yaz. "Haber" seçersen günde dört kez taranır ve Haberler sekmesinde görünür. "Ders" seçersen her sabah gelir ve kendi sekmesinde görünür.
- Eklediğin bir tarayıcıyı silmek için **Sil**'e iki kez dokun.

Bunlar için telefonda bir kez GitHub anahtarı girmen gerekir. Ana sayfada **Eşitleme** bölümünü aç, **Anahtar oluştur**'a bas, sonra çıkan anahtarı uygulamaya yapıştır. Aynı anahtar iki uygulamada da çalışabilir: anahtarı oluştururken iki depoyu birden seçmen yeterli (tarayicim ve gemi-tarayici).

## Bildirim

ntfy uygulamasında `gemi-tarayici-lvn9s3k75t` konusuna abone ol. Yeni bir şey çıktığında bildirim gelir.

## Teknik

- `tara.js`: GitHub Actions üzerinde çalışır (`.github/workflows/gunluk.yml`), Google Gemini ücretsiz katmanını kullanır. Depoya `GEMINI_API_KEY` adlı bir gizli anahtar eklenmiş olmalı.
- `data/ayarlar.json`: kapalı tarayıcıların listesi (`{"kapali": [...]}`).
- `data/moduller.json`: senin eklediğin tarayıcılar.
- `build.js` → `_site`: GitHub Pages'e yayınlanan site.
- Uygulama dosyalarını değiştirdiğinde `site/index.html` içindeki `?v=` numarasını ve `site/sw.js` içindeki önbellek adını (`gemi-vN`) bir artır.
