# SQL Injection: Login Bypass
**Platform:** PortSwigger Web Security Academy | **Zorluk:** Apprentice

## Özet
Giriş formundaki `username` alanı SQL sorgusuna filtrelenmeden eklendiği için, parola bilinmeden `administrator` hesabına giriş yapılabildi.

## Zafiyet ve Tespit
Login isteğini Burp Suite ile yakaladım (`POST /login`, `username` ve `password` parametreleri). Arka plandaki sorgunun şuna benzediğini varsaydım:

```sql
SELECT * FROM users WHERE username = 'administrator' AND password = '[parola]'
```

Kullanıcı adı doğrudan birleştirildiği için, sorgunun parola kontrolünü içeren kısmı devre dışı bırakılabilir.

## Payload
```
administrator'--
```
- `'` kullanıcı adı metnini kapattı.
- `--` sorgunun kalanını (`AND password = ...`) yorum satırına çevirdi.
- Sorgu yalnızca `username = 'administrator'` koşuluna indi, parola alanındaki değerin önemi kalmadı.

## Etki ve Önlem
**Etki:** Parola bilmeden herhangi bir hesaba, yönetici dahil, yetkisiz giriş.
**Önlem:** Parametreli sorgu kullanmak, parolayı SQL içinde düz metin olarak karşılaştırmak yerine hash'ini uygulama katmanında doğrulamak.
**Araçlar:** Burp Suite
