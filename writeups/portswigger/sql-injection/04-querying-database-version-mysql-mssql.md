# SQL Injection: Database Type ve Version Çekme (MySQL/Microsoft)
**Platform:** PortSwigger Web Security Academy | **Zorluk:** Practitioner

## Özet
Ürün kategorisi filtresindeki `category` parametresi üzerinden UNION attack ile veritabanının MySQL olduğu ve version bilgisi (`@@version`) başarıyla çekildi.

## Zafiyet ve Tespit
Kategori filtresi isteğini Burp Suite ile yakaladım (`GET /filter?category=Accessories`). Arka plandaki sorgunun şuna benzediğini varsaydım:

```
SELECT * FROM products WHERE category = 'Accessories' AND released = 1
```

Önce dönen kolon sayısını ve text kolonları `UNION SELECT` ile test ettim:

```
'+UNION+SELECT+'abc','def'#
```

Bu payload hatasız döndü ve response'da "abc"/"def" değerleri göründü, sorgunun 2 kolon döndürdüğü ve her ikisinin de text kabul ettiği doğrulandı.

## Payload
```
'+UNION+SELECT+@@version,+NULL#
```

- `UNION SELECT` ile orijinal sorguya ikinci bir sorgu eklendi.
- `@@version` MySQL'in sistem değişkenlerinden biri olup, sunucunun version bilgisini döndürür.
- İkinci kolon için `NULL` kullanıldı çünkü tek bir kolonda anlamlı veri yeterliydi.
- `#` karakteri ile orijinal sorgunun geri kalanı (`AND released = 1`) yorum satırına alındı; bu, veritabanının MySQL olduğunun da bir göstergesiydi (MSSQL'de `--` kullanılır).

Sonuç olarak response'ta şu veri elde edildi:
```
8.0.42-0ubuntu0.20.04.1
```

Bu, veritabanının MySQL 8.0.42 (Ubuntu paketi) olduğunu gösterdi.

## Etki ve Önlem
**Etki:** Saldırgan, veritabanı türünü ve sürümünü öğrenerek o sürüme özgü bilinen zafiyetleri (CVE'ler) hedefleyebilir; bu bilgi daha ileri saldırılar için keşif (recon) aşamasını kolaylaştırır.
**Önlem:** Parametreli sorgu kullanmak, hata mesajlarının detaylarını kullanıcıya göstermemek, veritabanı sürüm bilgisine erişimi kısıtlamak.
**Araçlar:** Burp Suite (Proxy, Repeater)
