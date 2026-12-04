# Trip page (public: rawkcy.github.io/roadtrip-live)

- Never show exact locations on the page (Rox 2026-12-03): no street addresses of Airbnbs, drop-offs or stops, no business names that pinpoint a spot, route-point coordinates rounded to 2 decimals. Use town plus highway ("South Holland drop-off (I-80/I-94)"). Addresses Rox gives in chat are for planning only. `.githooks/pre-commit` blocks commits that break this; enable it with `git config core.hooksPath .githooks`.
