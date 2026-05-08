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
- **⚠️ 2026-05-08:** `Host not in allowlist` hatası alındı. Agent'ın çalıştığı sunucu IP'si WP güvenlik katmanı tarafından engelleniyor. WP tarafında IP whitelist gerekiyor.
- Auth yöntemi: Basic (base64 username:app_password)

## Gemini API Notes

- Model: `imagen-3.0-generate-002` veya `imagen-2.0-generate-001`
- Endpoint: `https://generativelanguage.googleapis.com/v1beta/models/{model}:predict`
- **⚠️ 2026-05-08:** Sağlanan API anahtarı `API_KEY_INVALID` hatası veriyor. Yeni anahtar gerekiyor.

## Audience Insights

<!-- Hangi segmentler için içerik daha iyi performans gösterdi? -->

_Henüz veri yok._
