# CheckMySurf product portfolio

## Thesis

Surf forecasts expose plenty of data, but the decision a local surfer faces is smaller: **which nearby beach, at what time, is most worth the trip for me?** CheckMySurf consolidates weather and marine conditions for four North Carolina beaches, converts wave height and period into a simple quality score, and presents comparison, detail, forecast, and saved-preference surfaces. The code proves a working decision-support prototype; it does not prove forecast accuracy, personalization value, usage, or safer surf decisions.

## Artifact map

| Artifact | Focus |
|---|---|
| [Product brief](product-brief.md) | Why the decision problem matters and what the product does |
| [Users and JTBD](users-and-jtbd.md) | Local-surfer contexts, jobs, stories, forces, and journey |
| [Value proposition](value-proposition.md) | Pains, gains, alternatives, differentiation, and proof |
| [Pain points and opportunity costs](pain-points-and-opportunity-costs.md) | Decision friction, proxy formulas, and priorities |
| [Wireframes](wireframes.md) | Beach comparison and detail flows with system states |
| [Roadmap and success metrics](roadmap-and-success-metrics.md) | Hypotheses, metrics, experiments, instrumentation, and risks |

## Evidence/status legend

- **Evidence:** directly observable in repository code, configuration, or tests.
- **Inference:** plausible product interpretation grounded in evidence, not user research.
- **Assumption:** belief requiring discovery or measurement.
- **Hypothesis:** falsifiable proposed outcome or future capability.

## Repository evidence snapshot

- **Evidence:** the API defines Wrightsville, Carolina, Kure, and Surf City and refreshes Open-Meteo weather/marine data every five minutes in [`Program.cs`](../../Program.cs).
- **Evidence:** endpoints expose beach summaries, beach conditions, and weather by slug in [`Program.cs`](../../Program.cs).
- **Evidence:** API shape, unit conversion, score range, and four-beach summary behavior are covered in [`DotNetWebApp.Tests/ApiTests.cs`](../../DotNetWebApp.Tests/ApiTests.cs).
- **Evidence:** the Expo client offers beach comparison, detail, pull-to-refresh, home spot, and preference controls under [`mobile/app/(tabs)/`](../../mobile/app/(tabs)/).
- **Evidence:** preferences persist locally through AsyncStorage in [`mobile/context/AppContext.tsx`](../../mobile/context/AppContext.tsx).
- **Assumption:** the implemented quality formula is a useful proxy for an individual surfer's go/no-go decision.
