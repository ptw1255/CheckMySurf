# Value proposition

## Canvas

### Jobs

- Decide whether, where, and when to surf locally.
- Interpret forecast values in relation to experience and comfort.
- Coordinate a session.

### Pains

- Data fragmented across sources and spots.
- Raw marine values require interpretation.
- Conditions change between planning and arrival.
- Generic “good” may be unsuitable for a beginner or cold-averse user.
- Upstream failure can make a clean interface look more certain than it is.

### Gains

- One comparable view of nearby options.
- Fast path from rating to underlying evidence.
- Home spot and tolerance settings remembered.
- Lower avoidable travel/preparation waste.
- Clear indication of freshness and uncertainty.

### Relievers and creators

| Product mechanism | Intended value | Status |
|---|---|---|
| Four-beach summary endpoint and cards | Reduce spot-by-spot checking | Implemented |
| Wave-height/period quality formula | Provide a quick comparison shorthand | Implemented, not user-validated |
| Hourly/daily detail | Support timing decisions | Implemented |
| Pull-to-refresh | Let user request current data | Implemented |
| Home spot | Reduce repeat navigation | Implemented |
| Skill/wave/cold preferences | Establish personal-fit inputs | Captured only; not applied |
| OpenTelemetry | Diagnose freshness and API behavior | Implemented operationally |

## Differentiation

CheckMySurf is differentiated by **local boundedness plus a decision-oriented summary**, not proprietary forecast data. The four configured locations in [`Program.cs`](../../Program.cs) make the scope understandable. A broad surf service may provide more coverage and richer models; this prototype can be better only if it is faster to interpret for this local choice set.

## Positioning

For recreational surfers choosing among Wrightsville, Carolina, Kure, and Surf City, CheckMySurf is a local condition-comparison tool that combines weather and marine forecasts with a transparent surf-quality shorthand and mobile detail views. Unlike checking generic feeds independently, it puts nearby alternatives on one scale while keeping the underlying wave and weather evidence visible.

## Benefit ladder

| Capability | Functional benefit | Emotional benefit | Value |
|---|---|---|---|
| Beach list | Compare options | Less uncertainty | Faster plan |
| Quality score + inputs | Interpret conditions | Confidence with context | Reduced decision effort |
| Timeline/forecast | Choose timing | Less FOMO | Better use of a limited window |
| Saved home spot | Faster repeat use | Familiarity | Lower recurring friction |
| Preferences (future application) | Personal suitability | Feeling understood | Safer, more relevant decisions |
| Freshness/error clarity (needed) | Know data limits | Appropriate trust | Avoid false precision |

## Proof discipline

**Proven in repository:** endpoint shapes, four configured beaches, score bounds, metric conversions, refresh loop, mobile rendering, local persistence, and tests.

**Not proven:** superiority to alternatives, score validity, forecast accuracy, decision-time reduction, session quality, safety, preference utility, or active users. Any portfolio narrative should describe those as hypotheses and use [`DotNetWebApp.Tests/ApiTests.cs`](../../DotNetWebApp.Tests/ApiTests.cs) only as software-behavior evidence—not product-outcome evidence.
