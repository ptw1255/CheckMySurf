# Product brief

## WHY: a decision problem, not a data problem

A nearby surfer can inspect marine forecasts, weather forecasts, spot pages, and local knowledge separately. The costly part is synthesis: conditions vary by beach and hour, trip time is finite, and raw values do not automatically answer “is this worth going out for?” A wrong choice can spend travel and preparation time on unsuitable conditions; excessive checking can consume the window before a decision is made.

**Inference:** CheckMySurf's highest-value role is reducing comparison and interpretation effort, not competing on forecast generation. It uses Open-Meteo weather and marine feeds in [`Program.cs`](../../Program.cs), then adds local spot configuration and a derived surf-quality label.

## Target user and context

- **Primary:** recreational surfer within practical travel distance of the four configured beaches.
- **Secondary:** household member or friend coordinating a session.
- **Negative:** user seeking lifeguard-grade safety advice, global spot coverage, tide/current analysis, or authoritative forecast certainty.
- **Context:** short planning window, weather-sensitive outdoor activity, multiple acceptable destinations, and personal tolerance for wave size/cold.

These are product hypotheses; no interview or adoption evidence is in the repository.

## Current alternatives

| Alternative | Benefit | Opportunity left open |
|---|---|---|
| Open-Meteo or another forecast source | Detailed raw forecast | User still maps conditions to local spots and personal fit |
| Surf-specific forecast service | Familiar surf vocabulary and broader coverage | May require searching each spot separately |
| Webcam/social report | High-context visual or human signal | Availability, freshness, and comparability vary |
| Ask a local | Trusted interpretation | Not always timely; does not scale |
| Drive and inspect | Direct observation | Highest travel-time risk |
| Skip the session | Avoids a bad trip | Loses a potentially good window |

## Opportunity

Compress three decisions into one flow:

1. **Where:** compare nearby beaches on a common scale.
2. **When:** scan hourly and daily outlooks.
3. **For me:** relate conditions to skill, wave range, and cold tolerance.

The first two are represented in code. The third is only partially represented: settings persist preferences in [`mobile/app/(tabs)/settings.tsx`](../../mobile/app/(tabs)/settings.tsx), but those preferences do not currently alter scores or recommendations.

## Product thesis

If local surfers can compare fresh conditions across nearby spots and understand the score's inputs in under a minute, they can make a higher-confidence plan with less checking and lower trip regret. Personalization should not be claimed until preferences visibly change guidance and are validated.

## WHAT: current product

- ASP.NET Core service retrieves and caches five-day weather plus three-day marine forecasts.
- A deterministic formula weights wave height and period into a 0–100 score and label in [`Program.cs`](../../Program.cs).
- API routes expose summary and detail payloads.
- Static web UI renders forecast information from those endpoints.
- Expo app lists beaches, shows current/detail forecasts, supports pull-to-refresh, and saves home spot/preferences.
- OpenTelemetry traces, counters, histograms, and file exporters provide operational observability.

## Scope

- Four explicitly configured southeastern NC beaches.
- Weather, wave height, period, direction, sea temperature, and derived quality.
- Web and mobile read experiences.
- Local preference storage and home-spot selection.

## Non-goals

- Safety certification or emergency guidance.
- Claims that quality score represents rip currents, tides, crowds, pollution, or local hazards.
- Accounts, social community, alerts, offline forecasts, or global discovery.
- Proven personalization; settings currently capture rather than operationalize preference.

## Principles

1. **Show the inputs behind the verdict.** A score without wave/period context creates false precision.
2. **Freshness is part of the data.** Cached forecasts need age and failure visibility.
3. **Decision speed over chart volume.** Comparison should precede detail.
4. **Personal fit must be explicit.** Never imply preferences affect guidance until they do.
5. **Forecast is not safety advice.** Avoid language that substitutes for local hazard judgment.

## Evidence and gaps

Repository evidence supports data ingestion, scoring, API behavior, mobile state, and tests. It does not establish real-world forecast accuracy, traffic, retention, surfer skill segments, decision time, trip outcomes, accessibility, or whether the quality thresholds correspond to local spot behavior.
