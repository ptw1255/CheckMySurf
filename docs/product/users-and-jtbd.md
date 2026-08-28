# Users and jobs to be done

## Personas

### Primary: flexible local recreational surfer

Can choose among nearby beaches and has a limited time window. Understands basic wave terminology but wants a quick comparison before opening detail.

### Secondary: developing surfer

Needs more interpretation and conservative framing. Skill and preferred wave range exist as settings, but the current score does not adapt to them.

### Secondary: session coordinator

Shares a recommendation with a friend or household member. Needs a concise reason, freshness, and location—not just a numerical score.

### Negative personas

- Professional forecaster or competitive surfer requiring richer swell/tide models.
- Visitor expecting nationwide beach coverage.
- User treating the app as a hazard, rip-current, or emergency authority.
- Offline user needing cached historical data.

## Contexts

| Context | Constraint | Required decision support |
|---|---|---|
| Before work | Minutes to decide | Best candidate at a glance |
| Weekend planning | Multiple possible days | Daily trend and weather |
| Driving between spots | Mobile, one-handed glance | Large summary, minimal controls |
| Newer surfer | Conditions may exceed comfort | Explain personal fit and uncertainty |
| Changing weather | Forecast can age or fail | Visible refresh/freshness/error state |

## Jobs

### Functional

- Compare current conditions across reachable beaches.
- Identify a promising hour or day.
- Understand why a spot received its rating.
- Remember a default spot and tolerance profile.
- Refresh when conditions may have changed.

### Emotional

- Feel confident that a trip is worth the effort.
- Reduce FOMO from missing a viable window.
- Avoid regret from chasing the wrong beach.
- Avoid false confidence from a simple rating.

### Social

- Propose a session with a concise rationale.
- Demonstrate enough evidence to align friends with different skill levels.

## JTBD statements

1. **When** I have a narrow surf window, **I want** to compare nearby beaches in one view, **so I can** choose quickly rather than checking four forecasts.
2. **When** a quality label looks promising, **I want** to see wave height, period, direction, weather, and freshness, **so I can** judge whether the rating applies to me.
3. **When** today's conditions are marginal, **I want** to scan hourly and daily trends, **so I can** move the session instead of abandoning it.
4. **When** my comfort range differs from another surfer's, **I want** guidance tied to my saved preferences, **so I can** avoid mistaking generic quality for personal suitability.
5. **When** the upstream feed is unavailable, **I want** to know whether I am seeing stale or missing data, **so I can** consult another source.

## User stories and acceptance signals

| Story | Acceptance signal |
|---|---|
| Compare all supported spots | `/api/beaches` returns four summary objects; API test asserts the count |
| Open one spot's detail | Mobile beach card selects a slug and routes to detail in [`mobile/app/(tabs)/index.tsx`](../../mobile/app/(tabs)/index.tsx) |
| Refresh conditions | Detail and list expose pull-to-refresh |
| Save home spot | AsyncStorage persists `homeSpot` |
| Set personal tolerances | Skill, wave range, and cold tolerance are editable |
| Understand data failure | Mobile context surfaces an API error, but no stale-data fallback is implemented |

## Forces of progress

| Push | Pull | Anxiety | Habit |
|---|---|---|---|
| Rechecking multiple sources | One local comparison | “Can I trust this score?” | Favorite forecast app |
| Wasted drive/prep | Hourly and daily outlook | “What data is missing?” | Asking friends |
| Generic advice | Saved preferences | “Do settings actually change anything?” | Going to the home break |

The settings/value gap is important: preferences are visible and persisted, but no repository evidence shows that they influence `SurfQuality`.

## Journey and acceptance signals

1. **Trigger:** user sees a possible free window.
2. **Orient:** app loads beach summaries and freshness.
3. **Compare:** user scans rating, height, and spot.
4. **Investigate:** user opens detail and reviews weather/hourly trend.
5. **Fit:** user evaluates conditions against personal ability.
6. **Commit:** user chooses beach/time or consults another source.
7. **Outcome:** user later reports whether the trip matched expectations.

Measure: time to first candidate, detail-open rate, refresh success, decision confidence, external-source consultation, and post-session “conditions matched expectation.” None are currently observed.
