# SQL Injection: UNION Attack ile Diğer Tablolardan Veri Çekme

**Platform:** PortSwigger Web Security Academy | **Zorluk:** Practitioner

## Özet

Ürün kategorisi filtresindeki `category` parametresi üzerinden UNION attack ile `users` tablosundan kullanıcı adı ve parola çekildi, elde edilen bilgiyle `administrator` olarak giriş yapıldı.

## Zafiyet ve Tespit

Kategori filtresi isteği Burp Suite ile yakalandı (`GET /filter?category=Lifestyle`). Arka plandaki sorgunun şuna benzediği varsayıldı:

```sql
SELECT * FROM products WHERE category = 'Lifestyle' AND released = 1
```

Önceki labda öğrenilen teknikle önce sorgunun döndürdüğü kolon sayısı ve bu kolonların veri tipi doğrulandı:

```
'+UNION+SELECT+NULL,NULL--
```

hatasız çalıştığı için 2 kolon olduğu belirlendi.

```
'+UNION+SELECT+'abc','def'--
```

da hatasız çalıştığı için her iki kolonun da text kabul ettiği doğrulandı. Lab açıklamasında veritabanında `username` ve `password` sütunlarına sahip ayrı bir `users` tablosu olduğu belirtildiği için bu tablo doğrudan sorgulandı.

## Payload

```
'+UNION+SELECT+username,password+FROM+users--
```

- `UNION SELECT` ile orijinal sorguya `users` tablosundan ikinci bir sorgu eklendi.
- Kolon sayısı (2) ve veri tipleri (ikisi de text) önceki adımda zaten doğrulandığı için doğrudan `username` ve `password` sütunları seçildi.
- `--` ile orijinal sorgunun geri kalanı (`AND released = 1`) yorum satırına alınarak devre dışı bırakıldı.

Response'ta `administrator` kullanıcısının parolası (`aondzh1o45ca84hn7wzg`) görüntülendi ve bu bilgiyle login sayfasından `administrator` olarak giriş yapılarak lab tamamlandı.

## Etki ve Önlem

**Etki:** UNION tabanlı bu saldırı, uygulamanın kendi tablolarının ötesine geçerek veritabanındaki herhangi bir tablodan (burada kullanıcı kimlik bilgileri) veri sızdırılmasına imkan tanır; bu da hesap ele geçirmeyle sonuçlanabilir.
**Önlem:** Parametreli sorgu kullanmak, ayrıca uygulama veritabanı kullanıcısına yalnızca gerekli tablolara erişim izni vererek (en az ayrıcalık ilkesi) olası sızıntının etkisini sınırlamak.
**Araçlar:** Burp Suite (Proxy, Repeater)
