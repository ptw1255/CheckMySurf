# Pain points and opportunity costs

Ratings are prioritization hypotheses. The repository contains no observed user-frequency or outcome data.

## Pain inventory

| Pain | Frequency hypothesis | Severity hypothesis | Consequence chain | Evidence/gap |
|---|---|---:|---|---|
| Comparing separate spot forecasts | Every planning session | Medium | source switching → slower choice → missed window | Comparison surface exists; baseline unmeasured |
| Interpreting raw wave data | Frequent for developing users | Medium | confusion → generic rating dependence → poor fit | Score exists; explanation and validation limited |
| Generic score ignores personal tolerance | Every use after preferences set | High | “good” rating → unsuitable conditions → trip regret/risk | Preferences are stored but not applied |
| Upstream fetch failure | Occasional | High | cache misses/stale data → incomplete display → misplaced trust | Exceptions log in [`Program.cs`](../../Program.cs); freshness not user-facing |
| Fixed four-beach coverage | Every out-of-area use | Low in target, high outside | no relevant spot → abandonment | Explicitly configured scope |
| No tide/current/hazard inputs | Context-dependent | High | incomplete picture → overconfident decision | These inputs are absent |
| Mobile server configuration friction | Development/personal deployment | Medium | cannot connect → no data → abandonment | API uses stored/default base URL; no UI control is evident |

## Opportunity-cost proxies

- **Planning time:**
  `decision timestamp − first forecast-check timestamp`
- **Source-switching burden:**
  `distinct forecast/report sources opened before decision`
- **Trip-regret cost:**
  `round-trip travel minutes + preparation minutes + session shortfall minutes`
- **Missed-window cost:**
  `viable window minutes lost while comparing or delaying`
- **Generic-fit error rate:**
  `sessions where generic score was attractive but outside saved range / sessions pursued`
- **Freshness risk exposure:**
  `decisions made with data older than threshold / decisions`
- **Net value:**
  `(baseline planning minutes − CheckMySurf planning minutes) − time spent validating elsewhere`

Thresholds and baselines must come from research; no actual numbers are asserted.

## Risks of inaction

- Persisted preferences may signal personalization that the decision logic does not deliver.
- A quality score can become false precision if inputs, freshness, and omissions are not prominent.
- The project may demonstrate technology without showing whether it improves a real decision.
- Silent partial cache failure may create inconsistent beach comparisons.
- Lack of hazard framing could invite use beyond the product's evidence.

## Prioritization

| Priority | Why | Evidence to collect |
|---|---|---|
| P0: expose freshness and partial failure | Trust prerequisite | Cache-age comprehension and upstream-failure tests |
| P0: label score inputs/omissions | Limits false precision | Can users explain why a score is high and what it excludes? |
| P1: apply or remove preferences | Close promise-delivery gap | Compare generic vs personal-fit decision confidence |
| P1: validate score locally | Core interpretation layer | Correlate formula with independent reports and user judgments |
| P1: instrument planning funnel | Establish product outcome | Time to candidate, detail views, refresh, reported decision |
| P2: add tide/hazard context | Potentially high value, higher complexity | Discovery on which missing signals change decisions |
| P2: sharing/session coordination | Secondary job | Frequency of coordinated sessions |

The order favors calibrated trust before broader coverage.
