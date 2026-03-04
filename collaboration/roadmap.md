# Joint Roadmap

## Phase 1 — Foundation (Weeks 1–4)

Goal: get the basics in place so both teams can work independently but compatibly.

| Task | Owner | Status |
|------|-------|--------|
| Define category taxonomy (v1) | Team Black | [ ] |
| Design categorization API contract | Both | [ ] |
| Set up shared event bus / webhook infra | Both | [ ] |
| Build MVP text-based classifier | Team Black | [ ] |
| Integrate category suggestion into posting form (UI) | Team Purple | [ ] |
| Define shared metrics dashboard | Both | [ ] |

---

## Phase 2 — AI Features MVP (Weeks 5–10)

Goal: ship the first AI-powered features to a small % of users.

| Task | Owner | Status |
|------|-------|--------|
| Launch category suggestion in posting flow (10% rollout) | Team Purple | [ ] |
| Add attribute extraction to API response | Team Black | [ ] |
| Pre-fill form fields from extracted attributes | Team Purple | [ ] |
| Start ingesting user correction events | Team Black | [ ] |
| Title/description assistant (prototype) | Team Purple | [ ] |
| Multi-modal classifier (text + image) | Team Black | [ ] |

---

## Phase 3 — Quality & Scale (Weeks 11–16)

Goal: improve accuracy, reliability, and coverage.

| Task | Owner | Status |
|------|-------|--------|
| Retrain classifier with correction feedback | Team Black | [ ] |
| A/B test new model vs. baseline | Team Black | [ ] |
| Price recommendation feature | Team Purple | [ ] |
| Post-publish mis-categorization scan | Team Black | [ ] |
| Photo guidance feature | Team Purple | [ ] |
| Full production rollout of category suggestion | Both | [ ] |

---

## Recurring Ceremonies

| Event | Frequency | Participants |
|-------|-----------|--------------|
| Cross-team sync | Weekly | Both teams |
| API contract review | As needed | Tech leads |
| Metrics review | Bi-weekly | Both teams |
| Retrospective | End of each phase | Both teams |
