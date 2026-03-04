# API Contracts — Team Purple × Team Black

This document defines the shared interfaces between the two teams. Changes require sign-off from both teams before merging.

---

## 1. Category Suggestion API (Black → Purple)

**Endpoint:** `POST /v1/categorize`

### Request

```json
{
  "title": "iPhone 14 Pro 256GB Space Black",
  "description": "Barely used, bought 6 months ago. No scratches.",
  "image_urls": ["https://cdn.example.com/img/abc123.jpg"],
  "locale": "de_DE"
}
```

### Response

```json
{
  "suggestions": [
    {
      "category_id": "electronics.phones.smartphones",
      "category_path": ["Electronics", "Phones", "Smartphones"],
      "confidence": 0.97
    },
    {
      "category_id": "electronics.phones",
      "category_path": ["Electronics", "Phones"],
      "confidence": 0.02
    }
  ],
  "attributes": {
    "brand": "Apple",
    "model": "iPhone 14 Pro",
    "storage": "256GB",
    "color": "Space Black",
    "condition": "used"
  },
  "request_id": "req_abc123",
  "latency_ms": 87
}
```

### SLA
- P95 latency: < 200ms
- Availability: 99.9%
- Max payload size: 5MB (images)

---

## 2. User Correction Webhook (Purple → Black)

Fired when a user overrides an AI-suggested category.

**Event:** `ad.category.corrected`

```json
{
  "event": "ad.category.corrected",
  "ad_id": "ad_xyz789",
  "request_id": "req_abc123",
  "suggested_category_id": "electronics.tablets",
  "selected_category_id": "electronics.phones.smartphones",
  "title": "iPhone 14 Pro 256GB Space Black",
  "timestamp": "2025-06-01T10:23:00Z"
}
```

---

## 3. Mis-categorization Report (Purple → Black)

Fired when a user or moderator reports a published ad as wrongly categorized.

**Event:** `ad.category.reported`

```json
{
  "event": "ad.category.reported",
  "ad_id": "ad_xyz789",
  "current_category_id": "electronics.tablets",
  "reporter": "user",
  "timestamp": "2025-06-02T08:00:00Z"
}
```

---

## Versioning Policy

- Breaking changes require a new major version (`/v2/...`)
- Non-breaking additions are allowed without version bump
- Deprecation notice: minimum 4 weeks before removal
