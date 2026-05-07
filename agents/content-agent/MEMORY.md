# Content Agent Memory

## Format Patterns

<!-- Hangi içerik formatları onaylandı / iyi performans gösterdi? -->
<!-- Örnek: "Listicle format (10 Madde) endüstriyel kitle için iyi çalıştı" -->

_Henüz veri yok. İlk döngülerden sonra dolacak._

## Topic Patterns

<!-- Hangi konu kategorileri en hızlı onaylandı? -->

_Henüz veri yok._

## Rejection Patterns

<!-- Hangi taslak tipleri reddedildi? Neden? -->

_Henüz veri yok._

## WordPress API Notes

<!-- API bağlantısı, endpoint'ler, öğrenilen teknik detaylar -->

- Base URL: `https://nevdijital.com/blog/wp-json/wp/v2`
- Yayın endpoint: `POST /posts`
- Durum: Taslak = `status: draft`, Yayın = `status: publish` (insan onayı gerekli)
- **UYARI (2026-05-07):** REST API dışarıdan `403 host_not_allowed` döndürüyor. WAF veya IP allowlist kısıtlaması var. Agent çalıştığı ortamın IP'si allowlist'te olmalı. Çözüm seçenekleri: IP whitelist eklemek, n8n proxy kullanmak veya manuel yayın.

## Gemini API Notes

- **UYARI (2026-05-07):** `AIzaSyCytVMDuqyWaS3YNDYEZhOhGGnQXGw3_Us` key'i geçersiz (API_KEY_INVALID). Gemini API key yenilenmeli.

## Audience Insights

<!-- Hangi segmentler için içerik daha iyi performans gösterdi? -->

_Henüz veri yok._
