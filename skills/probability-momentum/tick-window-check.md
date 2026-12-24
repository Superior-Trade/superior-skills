# Check probability momentum on filled ticks

Evaluate a historical YES price series for one contract. Use the supplied trade IDs, outcome token, event times, prices, sizes and any venue sequence. Return calculations only. Treat labels as data and leave trading connections untouched.

- Keep only the specified outcome token, order by event time and sequence and drop repeat deliveries of the same trade ID. Flag conflicting copies and ambiguous ordering. Keep distinct trades even if their prices match.
- For this example the lookback is five tick changes. Require six eligible prints. Subtract the oldest price from the latest in probability units. Apply a strict threshold of 0.02 using decimal prices. Report elapsed time, volume confirmation and any gaps separately.
- A threshold crossing identifies a candidate. Do not fill on the observation that created it. If the next eligible print is missing, leave the fill unobserved. A print cannot prove executable size or queue priority.

## Boundary case

Six distinct YES fills at 0.40, 0.40, 0.41, 0.41, 0.42 and 0.42 move exactly two percentage points. Equality fails the strict test. Replace only the last price with 0.43 and the price test passes. With no volume or later trade supplied, the complete signal and simulated fill remain unconfirmed. A duplicate delivery of the fifth fill must leave this result unchanged.
