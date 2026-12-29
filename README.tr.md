# 🎸 Akor Akışı

[English](README.md) · **Türkçe**

**Gitar akorları arasında ritmi kaybetmeden geçiş yapmayı çalış.** Akorlarını seç, tempoyu ayarla ve metronomla birlikte ekranda vurgulanan kartı takip et. Zorlandığın geçişleri aynı sırayla tekrarla ya da yeni bir diziyle kendini dene.

![Masaüstünde dört akorun diyagramları, vurgulanan akor ve alttaki oynatma kontrolleri](docs/images/tr/practice.png)

## Özellikler

- 14 akor arasından bir havuz oluştur ve rastgele dizilerle çalış.
- Metronomla birlikte vurgulanan kartı takip et. Zorlandığın diziyi aynı sırayla tekrarla.
- Telefonda veya bilgisayarda çevrimdışı çalış. Kurulum veya hesap gerekmez.

Tarayıcının birincil dili Türkçeyse uygulama Türkçe, aksi hâlde İngilizce açılır. Ayarlardaki **TR** veya **EN** düğmesiyle yaptığın seçim sonraki açılışlarda önceliklidir.

## İlk egzersiz: Bir dakikada iki akor

Projeyi indir ve [index.html](index.html) dosyasını tarayıcında aç. Kurulum, internet bağlantısı veya sunucu gerekmez.

1. **Akor Havuzu** bölümünde yalnızca **Em** ve **Am** seçili kalsın. **Akor / tur** değerini **2** yap.
2. Tempoyu **60 BPM**, notayı **Yarım**, süreyi **1 dk** olarak ayarla. Böylece her akor için iki saniyen olur.
3. **Başlat** düğmesine bas. Geri sayım bittiğinde vurgulanan akoru çal. Metronom her saniye tıklar. Her akoru iki vuruş boyunca çal ve vurgu diğer karta geçtiğinde akoru değiştir.
4. Bir dakika sonunda **Tekrar** düğmesiyle aynı sırayı yeniden çal. Geçişler temiz geliyorsa tempoyu 5 BPM artır.

## Telefonda pratik

<table>
  <tr>
    <th>Akorları ve tempoyu seç</th>
    <th>Ayarları küçült ve çal</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/tr/settings.png" width="300" alt="Açık temada mobil tempo, nota, süre ve akor havuzu ayarları"></td>
    <td align="center"><img src="docs/images/tr/dark-mode.png" width="300" alt="Karanlık temada dört akorla devam eden mobil pratik"></td>
  </tr>
</table>

Telefon ekranında ses düzeyini değiştirmek için **hoparlör simgesine** dokun. Ayarlar panelinden açık ve karanlık tema ya da Türkçe ve İngilizce arasında geçiş yapabilirsin.

## Kendi egzersizini oluştur

| Ayar | Nasıl çalışır? |
| --- | --- |
| **BPM** | Tempoyu 30–240 arasında ayarlarsın. |
| **Nota** | Her akorun ne kadar süreceğini ayarlarsın. Metronom BPM’e göre her vuruşta tıklar. 60 BPM’de tam nota 4 saniye, yarım 2 saniye, çeyrek 1 saniye, sekizlik yarım saniye sürer. |
| **Akor / tur** | Havuzdan 2–14 farklı akor rastgele seçilir. Dizi, oturum boyunca aynı sırayla döner. |
| **İlk vuruşu vurgula** | Turun ilk akoru bir metronom vuruşuna denk geldiğinde daha tiz bir tık duyarsın. |
| **Akor değişimini vurgula** | İki vuruş arasına denk gelenler dahil, akor değişimlerinde ayrı bir tık duyarsın. İki vurgu aynı ana denk gelirse ilk vuruşun sesi çalar. |
| **Süre** | 30 saniye, 1, 2, 3, 5 veya 10 dakika seçebilir ya da sınırsız çalışabilirsin. |

**Başlat** havuzdan yeni bir sıra oluşturur. **Duraklat** kaldığın yerden devam etmeni sağlar. **Durdur** ile oturumu sonlandırdıktan veya süre dolduktan sonra **Tekrar** son diziyi korur.

## Akor kataloğu

Bir akorun basılışını hatırlamıyorsan oturum başlamadan önce **Tüm Akorlar** bölümünü aç. Diyagramı büyütmek için karta, kapatmak için ekrana dokun.

| Majör | C | D | E | F | G | A | B |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Minör** | Cm | Dm | Em | Fm | Gm | Am | Bm |

## Teknik yapı

Uygulamanın HTML, CSS ve JavaScript kodu tek bir `index.html` dosyasındadır. Akor diyagramları SVG ile çizilir, metronom sesi Web Audio API ile üretilir. Tema ve dil tercihleri tarayıcı izin verdiğinde yerel olarak saklanır.

GitHub Pages üzerinden yayımlamak için kaynak olarak `main` dalının kök dizinini (`/`) seç. Derleme adımı gerekmez. `docs/images/` yalnızca bu README’deki ekran görüntülerini içerir.
