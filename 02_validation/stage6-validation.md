# Stage 6 validation

## Automated calculation checks

- Marker categories: 74%, 75%, 125%, and 126% produce well below, normal, normal, and well above, respectively.
- A zero median produces normal for zero flow and well above for positive flow. Fewer than five historical values is unavailable.
- Leap year 2024 has 366 days; 2025 has 365 days. Zero is a numeric reading and null is not.
- The inline application script parses successfully. Eleven calculation checks passed.

## Checks still needed with live USGS data

- Compare current flow and drainage area for sites 10011500, 10092700, and 10102250 against their USGS pages at approximately the same time.
- Confirm site 10011500's 2025 annual mean displays 141 CFS with 365 valid days. This was verified during Stage 4 and should be rechecked after later changes.
- Test runoff replay and paired-gage comparison using live data, including gaps and an unavailable or rate-limited request.
- Check keyboard chart inspection, map controls, and the layout at desktop and phone widths.

## Interpretation limits

- Upstream/downstream ordering is estimated from drainage area and matching site names; it is not a verified river-network trace.
- The comparison uses each gage's highest daily mean in the chosen range. Those maxima may represent different events and have whole-day timing only.
