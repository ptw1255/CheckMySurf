# Roadmap and success metrics

## Product outcome

Help a local surfer make a faster, appropriately confident beach/time decision—not maximize screen time.

## Now: make the current decision trustworthy

- Surface data timestamp, cache age, upstream failure, and partial-coverage states.
- Explain the quality formula and its exclusions near the score.
- Verify web/mobile consistency for all three API endpoints.
- Audit accessibility of gauges, color status, tab navigation, and forecast rows.
- Baseline API availability and refresh duration using existing OpenTelemetry in [`Program.cs`](../../Program.cs).
- Decide whether inactive preference controls should be labeled experimental or removed until operational.

## Next: validate personal decision value

- Apply saved wave range and cold tolerance as a separate “fit for you” layer; do not silently mutate the general score.
- Add a planning-session identifier and privacy-preserving decision funnel.
- Ask optional post-session questions about destination, match to expectation, and alternate sources.
- Test score explanations and personal-fit recommendations with beginner/intermediate/advanced participants.
- Add resilient stale-data display and per-beach refresh status.

## Later: expand after local proof

- Tide, wind-direction, or hazard context only after identifying which signals materially alter decisions.
- Shareable session summary for coordination.
- Optional notifications for a user-defined fit threshold.
- Additional beaches through configuration after maintaining local interpretation quality.
- Offline last-known forecast with prominent age.

## Hypotheses

| Hypothesis | Leading signal | Falsifier |
|---|---|---|
| Four-spot comparison reduces decision time | Lower median time to select a candidate | Users still open the same number of external sources |
| Score transparency improves calibrated trust | Users can explain inputs and omissions | Confidence rises without comprehension |
| Personal-fit layer is more useful than generic score | Higher reported relevance and fewer out-of-range trips | Users ignore settings or find them misleading |
| Explicit stale states preserve trust | Users correctly identify data age | Warning causes confusion or is overlooked |

## Metrics

### Leading

- API refresh success and duration by upstream/source.
- Beach-summary load completeness.
- Time to first candidate beach.
- Detail-open and hourly-timeline interaction rates.
- Score-explanation comprehension.
- Preference setup and fit-layer usage.

### Lagging

- Planning time versus participant baseline.
- Decisions completed without opening another source.
- Reported match between forecast and experienced conditions.
- Avoided/changed trips attributed to evidence.
- Repeat planning sessions across distinct days.

### Guardrails

- Decisions made with data older than a defined threshold.
- Users who interpret the score as safety advice.
- Personal-fit recommendations outside saved bounds.
- Accessibility task failures.
- API error and partial-data rates.

No baseline or target values are currently available.

## Instrumentation plan

Client events: `planning_started`, `summary_loaded(spot_count, cache_age_bucket)`, `summary_partial`, `beach_opened(slug)`, `timeline_viewed`, `refresh_requested`, `refresh_result`, `preferences_saved`, `fit_explanation_viewed`, `decision_recorded(optional)`.

Service measures: upstream duration/error by endpoint, last successful fetch by beach, cache age when served, payload completeness, and API response status. Existing metrics (`weather.fetch.count`, `weather.fetch.errors`, `forecast.request.count`, `forecast.cache.age`) are a starting point in [`Program.cs`](../../Program.cs).

Avoid precise location history, account identity, or inferred skill telemetry. Slugs are fixed public locations; any session-outcome research should be opt-in.

## Experiment backlog

1. Quality label only vs label + formula explanation.
2. Generic score vs general score plus personal-fit checklist.
3. Default home-spot detail vs four-beach comparison first.
4. Freshness in header vs per-card freshness.
5. Optional “decision made” capture vs passive funnel only.

## Dependencies and risks

- Open-Meteo availability, schema stability, and forecast limitations.
- Formula validity across local breaks and seasonal conditions.
- Missing tide/current/crowd/pollution inputs.
- Deployment configuration between Expo client and ASP.NET server.
- Privacy and consent for outcome research.

## Definition of success

The product succeeds when target users choose a beach/time materially faster than their current process, understand why the app made the comparison, recognize missing/stale data, and report fewer avoidable mismatches—without interpreting the tool as authoritative safety guidance.
