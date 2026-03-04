# Team Black — Ad Categorization

## Mission

Ensure every ad on Kleinanzeigen is accurately categorized to maximize discoverability and relevance for buyers.

## Responsibilities

- Category taxonomy maintenance and evolution
- AI/ML models for automatic ad classification
- Categorization API (consumed by Team Purple and other internal consumers)
- Quality monitoring and mis-categorization detection

## Current Challenges

- Taxonomy has grown organically — some categories overlap or are ambiguous
- Multi-modal classification (text + images) is complex
- User corrections are a goldmine but underutilized as training data

## AI Opportunities

### 1. Multi-Modal Classifier
- Classify ads using both **text** (title + description) and **images**
- Higher accuracy than text-only approaches, especially for visual items (furniture, cars, fashion)

### 2. Hierarchical Category Prediction
- Predict full category path (e.g., `Electronics > Phones > Smartphones`)
- Return top-3 candidates with confidence scores

### 3. Attribute Extraction
- After categorization, extract structured attributes (brand, condition, size, color, etc.)
- Feed attributes back to Team Purple to pre-fill form fields

### 4. Continuous Learning Pipeline
- Ingest user corrections from Team Purple as labeled training data
- Retrain and evaluate models on a regular cadence
- A/B test new model versions in production

### 5. Mis-categorization Detection (Post-Publish)
- Scan live ads periodically to detect category drift
- Flag ads for review or auto-recategorize with user notification

## Integration Points with Team Purple

| What | Direction | Notes |
|------|-----------|-------|
| Categorization API | Black → Purple | REST/gRPC, <200ms P95 latency target |
| Attribute extraction results | Black → Purple | Pre-fill posting form fields |
| User correction events | Purple → Black | Webhook or event stream |
| Mis-categorization reports | Purple → Black | Feeds retraining pipeline |

## API Contract (Draft)

See [api-contracts.md](../../collaboration/api-contracts.md) for the full interface specification.

## Key Metrics

- Categorization accuracy (top-1, top-3)
- API P95 latency
- User correction rate (proxy for accuracy perceived by users)
- Model freshness (days since last retrain)
