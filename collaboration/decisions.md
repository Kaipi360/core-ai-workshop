# Decision Log

A record of key architectural and product decisions made jointly by Team Purple and Team Black.

---

## Template

```
### [YYYY-MM-DD] Title
**Status:** Proposed | Accepted | Rejected | Superseded
**Deciders:** Team Purple, Team Black
**Context:** Why did we need to make this decision?
**Decision:** What did we decide?
**Consequences:** What are the trade-offs?
```

---

### [2026-03-04] Kickoff — Establish collaboration framework
**Status:** Accepted
**Deciders:** Team Purple, Team Black
**Context:** Two teams with overlapping domains need clear boundaries and interfaces.
**Decision:** Team Purple owns the posting UX; Team Black owns classification models and the categorization API. Integration happens through versioned APIs and a shared event stream.
**Consequences:** Each team can ship independently. API contract changes require joint sign-off to avoid breaking consumers.
