# Sokak verisi

Derleme tarihi: 14 Aralık 2026. 30 ilçe, 26.253 sokak, cadde ve bulvar.

| Dosya | İçerik |
| --- | --- |
| `sokaklar.json` | Arama listesi: ilçeler, mahalleler, mahalle mahalle sokak adları. `~` ile başlayan adın konumu yaklaşıktır. |
| `yol/<ilçe>.json` | Sokakların konumu, arama listesiyle aynı sırada. Kodlama: Encoded Polyline, 5 basamak. `!` ile başlayan kayıt tek noktadır. |
| `sinir.json` | 30 ilçenin sınırı, `sokaklar.json` içindeki ilçe sırasıyla. 90 metreye kadar sadeleştirildi, harita gösterimi içindir. |

## Kaynaklar

- **OpenStreetMap** (13 Aralık 2026): 20 binden fazla sokağın adı ve çizgisi, sokakları ilçe ve mahalleye ayıran sınırlar. © OpenStreetMap katkıda bulunanlar, ODbL 1.0.
- **Overture Maps, Places** (2026-11-18): haritada adı olmayan sokakların yeri, açık adres kayıtlarından bulundu. CDLA Permissive 2.0.
- **İzmir Büyükşehir Belediyesi Açık Veri Portalı**: ilçe sınırları (İzmir Şehir Haritası), kurum adresleri, değişen yol adları, mahallelere göre yol sayıları. İzmir Büyükşehir Belediyesi Açık Veri Lisansı.

Bu klasördeki derlenmiş veri de ODbL 1.0 ile paylaşılır.

## Sınırlar

- Liste eksiktir. Belediyenin resmi sayımında mahalle mahalle 60.848 sokak, cadde ve bulvar var; bu liste aynı sayımla yaklaşık yarısını karşılar. Karşıyaka, Balçova ve Narlıdere'de oran %80'in üstünde, Ödemiş, Kınık ve Tire'de %20'nin altındadır.
- 6 bine yakın sokağın çizgisi yoktur, konumu yaklaşıktır. Bilinen sokaklarla yapılan sınamada bu yöntemin bulduğu konumların %93 ile %97'si gerçek sokağın 150 metre yakınındadır.
