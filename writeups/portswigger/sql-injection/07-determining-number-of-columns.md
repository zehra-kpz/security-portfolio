# SQL Injection: UNION Attack ile Kolon Sayısını Belirleme
**Platform:** PortSwigger Web Security Academy | **Zorluk:** Practitioner

## Özet
Ürün kategorisi filtresindeki `category` parametresi üzerinden, artan sayıda `NULL` değeri içeren UNION attack'lar denenerek orijinal sorgunun döndürdüğü kolon sayısı belirlendi.

## Zafiyet ve Tespit
Kategori filtresi isteği Burp Suite ile yakalandı (`GET /filter?category=Gifts`). Arka plandaki sorgunun şuna benzediği varsayıldı:

```sql
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```

Kolon sayısını bulmak için `category` parametresine artan sayıda `NULL` eklenerek test edildi:

```sql
'+UNION+SELECT+NULL--
'+UNION+SELECT+NULL,NULL--
'+UNION+SELECT+NULL,NULL,NULL--
```

İlk iki payload hata döndürdü (kolon sayısı uyuşmazlığı), üçüncü payload'da (3 `NULL`) response `200 OK` döndü ve ek olarak null değerler içeren bir satır sayfaya eklendi. Bu, orijinal sorgunun 3 kolon döndürdüğünü doğruladı.

## Payload
```sql
'+UNION+SELECT+NULL,NULL,NULL--
```
- `UNION SELECT` ile orijinal sorguya, hepsi `NULL` olan 3 kolonluk ikinci bir sorgu eklendi.
- `NULL` kullanılmasının sebebi, kolonların veri tipini bilmeden (henüz text mi sayı mı olduğu belirlenmeden) hatasız bir UNION denemesi yapılabilmesidir; `NULL` her veri tipiyle uyumludur.
- `--` ile orijinal sorgunun geri kalanı (`AND released = 1`) yorum satırına alındı.
- Kolon sayısı doğru tahmin edilene kadar hata alınması, deneme-yanılma yoluyla doğru sayıya ulaşmayı sağladı.

## Etki ve Önlem
**Etki:** Kolon sayısının belirlenmesi tek başına veri sızdırmaz, ancak daha ileri UNION tabanlı saldırıların (veritabanı içeriğini, kullanıcı adı/parola gibi hassas verileri çekme) ilk ve gerekli adımıdır.
**Önlem:** Parametreli sorgu kullanmak, böylece kullanıcı girdisinin sorgu yapısını (kolon sayısı dahil) etkilemesi tamamen engellenir.
**Araçlar:** Burp Suite (Proxy, Repeater)
