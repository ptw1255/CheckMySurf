# Core experience wireframes

## 1. Beach comparison: “where?”

```text
┌──────────────────────────────────┐
│ CheckMySurf                      │
│ NC Beach Conditions   Updated 8m │
│                                  │
│ ★ Wrightsville         GOOD      │
│   3.2 ft @ 11s          72/100   │
│   [View hourly →]                │
│                                  │
│   Carolina             FAIR      │
│   2.1 ft @ 8s           51/100   │
│                                  │
│   Kure                 POOR      │
│   1.0 ft @ 6s           24/100   │
│                                  │
│   Surf City            —         │
│   Data unavailable    [Retry]    │
└──────────────────────────────────┘
```

Values are illustrative placeholders, not observed forecasts. Each row should pair score with inputs and freshness; color alone is insufficient.

## 2. Detail: “when and why?”

```text
┌──────────────────────────────────┐
│ ‹ Beaches       Wrightsville     │
│                                  │
│ WEATHER          SURF            │
│ 68°F / clear     3.2 ft @ 11s    │
│ Wind 8 mph       ESE · Sea 61°F  │
│                                  │
│ Quality: GOOD 72/100             │
│ Based on wave height + period.   │
│ Excludes tide, currents, crowds. │
│                                  │
│ HOURLY                          → │
│  7a  9a  11a  1p  3p             │
│  48  61   72  68  55             │
│                                  │
│ DAILY SURF / 5-DAY WEATHER       │
│ [cards and rows]                 │
│                                  │
│ [ Pull to refresh ]              │
└──────────────────────────────────┘
```

This follows the implemented information set in [`mobile/app/(tabs)/detail.tsx`](../../mobile/app/(tabs)/detail.tsx) while adding transparency copy as a proposed improvement.

## 3. Personal-fit layer (hypothesis)

```text
┌──────────────────────────────────┐
│ Fit for your settings            │
│ Intermediate · 1–6 ft · >55°F    │
│                                  │
│ ✓ Wave height in range           │
│ ✓ Water above cold threshold     │
│ ! Quality score is general, not  │
│   a safety recommendation.       │
│                                  │
│ [Edit settings] [View evidence]  │
└──────────────────────────────────┘
```

The settings exist in [`mobile/app/(tabs)/settings.tsx`](../../mobile/app/(tabs)/settings.tsx); this interpretation layer is not implemented.

## 4. Loading, empty, stale, and error

```text
LOADING                       STALE
┌──────────────────────┐      ┌──────────────────────────┐
│ Checking four spots… │      │ Last updated 2h ago      │
│ [skeleton cards]     │      │ Live refresh failed.     │
│                      │      │ Showing cached data.      │
└──────────────────────┘      │ [Retry] [Use other source]│
                              └──────────────────────────┘

EMPTY / NO CACHED DATA        PARTIAL FAILURE
┌──────────────────────┐      ┌──────────────────────────┐
│ Conditions unavailable│     │ 3 of 4 beaches updated   │
│ Check server/network. │     │ Surf City unavailable.   │
│ [Retry] [Settings]    │     │ Compare with caution.    │
└──────────────────────┘      └──────────────────────────┘
```

The current mobile detail shows an error string or loading text. These frames make freshness and partial success explicit.

## Flow

```mermaid
flowchart TD
  A[Open app] --> B[Load summaries]
  B --> C{Fresh complete data?}
  C -- Yes --> D[Compare four beaches]
  C -- Partial --> E[Show available spots + warning]
  C -- No --> F[Show stale cache or recovery]
  D --> G[Open beach detail]
  G --> H[Inspect hourly/daily evidence]
  H --> I[Compare with personal tolerance]
  I --> J[Choose beach/time or consult another source]
```

## Information hierarchy

1. Freshness and coverage state.
2. Comparable spot verdict plus wave evidence.
3. Detailed timing and weather.
4. Personal-fit interpretation.
5. Settings and operational controls.

## Accessibility and responsive notes

- Include text labels with red/yellow/green indicators and ensure contrast.
- Make score explanation available to screen readers; announce freshness before card content.
- Use 44×44 point targets for star, card, retry, and tabs.
- Preserve Dynamic Type by allowing rows to wrap rather than truncating critical values.
- On compact screens, stack weather and surf; on tablets/web, use a two-column evidence layout.
- Respect reduced motion for gauges and loading animations.
- Do not use surf emoji or icons as the sole semantic label.
