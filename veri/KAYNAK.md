# Sokak verisi

Derleme tarihi: 17 Aralık 2026. 30 ilçe, 26.253 sokak, cadde ve bulvar.

| Dosya | İçerik |
| --- | --- |
| `sokaklar.json` | Arama listesi: ilçeler, mahalleler, mahalle mahalle sokak adları. `~` ile başlayan adın konumu yaklaşıktır. |
| `yol/<ilçe>.json` | Sokakların konumu, arama listesiyle aynı sırada. Kodlama: Encoded Polyline, 5 basamak. `!` ile başlayan kayıt tek noktadır. Dizinin son öğesi uzun sokakların nerede bölündüğünü tutar: `ad` kavşak adları, `p` sokak sırasına göre her parça için çizgi sayısı, uzunluk (metre), baş ve son. |
| `sinir.json` | 30 ilçenin sınırı, `sokaklar.json` içindeki ilçe sırasıyla. Her ilçe `halka halka…;aralık aralık…` biçimindedir: halkalar sıkıştırılmış çizgi (5 basamak), aralıklar her halkanın kıyı kenarlarıdır (`baş-son`, k. kenar k. noktadan sonrakine). Kara sınırı İzmir Büyükşehir Belediyesi'nden, kıyı ve adalar OpenStreetMap'ten; kıyı, OpenStreetMap kıyı çizgisine (`natural=coastline`) göre ayrılır. Kaynak çizgiden en çok 2 metre ayrılır. Atlas kıyıda çizgi çizmez. Harita gösterimi içindir, resmî sınır belgesi değildir. |

## Kaynaklar

- **OpenStreetMap** (13 Aralık 2026): 20 binden fazla sokağın adı ve çizgisi, sokakları ilçe ve mahalleye ayıran sınırlar, ilçe sınırlarının kıyı çizgisi ve adaları. © OpenStreetMap katkıda bulunanlar, ODbL 1.0.
- **Overture Maps, Places** (2026-11-18): haritada adı olmayan sokakların yeri, açık adres kayıtlarından bulundu. CDLA Permissive 2.0.
- **İzmir Büyükşehir Belediyesi Kent Rehberi** (17 Aralık 2026, kentrehberi.izmir.bel.tr): OpenStreetMap'te adı olmayan 5.412 sokağın yol orta hattı. Sokak adı, ilçe ve mahalleyle eşleştirildi. © İzmir Büyükşehir Belediyesi.
- **İzmir Büyükşehir Belediyesi Açık Veri Portalı**: ilçelerin kara sınırları (İzmir Şehir Haritası), kurum adresleri, değişen yol adları, mahallelere göre yol sayıları. İzmir Büyükşehir Belediyesi Açık Veri Lisansı.

Bu klasördeki derlenmiş veri de ODbL 1.0 ile paylaşılır.

## Uzun sokakların parçaları

300 metreden uzun 6.353 sokak, kavşaktan kavşağa 27.844 parçaya bölündü. Kesim yeri, adı bilinen başka bir sokakla kesiştiği noktadır; parçalar 100 metreden kısa tutulmamaya çalışılır, en kısası 60 metredir (ortanca uzunluk 192 metre). İki kavşağın arası 400 metreden uzunsa arası eşit bölünür. Karşılıklı iki şerit tek parça sayılır. Çizgisi bilinmeyen sokaklar bölünmez.

## Sınırlar

- Liste eksiktir. Belediyenin resmi sayımında mahalle mahalle 60.848 sokak, cadde ve bulvar var; bu liste aynı sayımla yaklaşık yarısını karşılar. Karşıyaka, Balçova ve Narlıdere'de oran %80'in üstünde, Ödemiş, Kınık ve Tire'de %20'nin altındadır.
- 540 sokağın çizgisi ne OpenStreetMap'te ne Kent Rehberi'nde bulunabildi, konumu yaklaşıktır. Bilinen sokaklarla yapılan sınamada bu yöntemin bulduğu konumların %93 ile %97'si gerçek sokağın 150 metre yakınındadır.
- Kent Rehberi çizgileri OpenStreetMap çizgileriyle her zaman aynı noktada kesişmez; bu sokaklarda kavşak adı yerine eşit bölme ya da "uç" görünebilir.
