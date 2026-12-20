# SQL Injection: Text Kabul Eden Kolonu Bulma
**Platform:** PortSwigger Web Security Academy | **Zorluk:** Practitioner

## Özet
Ürün kategorisi filtresindeki `category` parametresi üzerinden, lab'ın verdiği rastgele bir string değeri sırayla her kolona yerleştirilerek hangi kolonun text (string) verisi kabul ettiği belirlendi.

## Zafiyet ve Tespit
Kategori filtresi isteği Burp Suite ile yakalandı (`GET /filter?category=Pets`). Arka plandaki sorgunun şuna benzediği varsayıldı:

```sql
SELECT * FROM products WHERE category = 'Pets' AND released = 1
```

Önceki lab'da öğrenilen teknikle sorgunun 3 kolon döndürdüğü doğrulandı:

```sql
'+UNION+SELECT+NULL,NULL,NULL--
```

Lab'ın hedef olarak verdiği rastgele değer `8x0WzV` idi. Bu değer sırayla her kolona yerleştirilerek test edildi:

```sql
'+UNION+SELECT+'8x0WzV',NULL,NULL--
'+UNION+SELECT+NULL,'8x0WzV',NULL--
```

İlk payload hata döndürdü, ikinci payload'da (`8x0WzV` değeri 2. kolonda) response hatasız döndü ve `8x0WzV` değeri sayfada göründü. Bu, 2. kolonun text verisi kabul ettiğini doğruladı.

## Payload
```sql
'+UNION+SELECT+NULL,'8x0WzV',NULL--
```
- `UNION SELECT` ile orijinal sorguya 3 kolonluk ikinci bir sorgu eklendi.
- 1. ve 3. kolonlar `NULL` bırakıldı, 2. kolona ise test edilen string değer yerleştirildi.
- Hatasız dönüş ve değerin response'ta görünmesi, o kolonun veri tipinin string ile uyumlu olduğunu gösterdi.
- `--` ile orijinal sorgunun geri kalanı (`AND released = 1`) yorum satırına alındı.

## Etki ve Önlem
**Etki:** Hangi kolonun text verisi kabul ettiğinin belirlenmesi tek başına veri sızdırmaz, ancak sonraki UNION tabanlı saldırılarda (veritabanı içeriğini, kullanıcı adı/parola gibi hassas verileri çekme) hangi kolona ne tür veri yerleştirileceğini belirlemek için gerekli bir adımdır.
**Önlem:** Parametreli sorgu kullanmak, böylece kullanıcı girdisinin sorgu yapısını (kolon sayısı ve veri tipleri dahil) etkilemesi tamamen engellenir.
**Araçlar:** Burp Suite (Proxy, Repeater)
