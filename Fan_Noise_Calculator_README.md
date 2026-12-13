# Fan Noise Calculator

A free, browser-based fan noise calculator. Single self-contained HTML file — no build step, no dependencies, no account required.

**Live version:** https://bergsgaard.github.io/HVLS_efficiency/fan_noise_calculator.html

Companion tool to the [HVLS Fan Efficiency calculator](https://bergsgaard.github.io/HVLS_efficiency/).

## What it does

Five tabs, all updating live as you type:

- **Speed → Noise** — the classic 50·log rule with an *adjustable* factor: ΔL = k · log₁₀(n₂/n₁). Enter the known level as sound power (Lw) or as sound pressure (Lp) at a given distance. Includes the reverse calculation: how far down must the speed go to reach a target noise reduction?
- **Find factor k** — enter Lw (or Lp + distance) at two or more speeds and a least-squares fit of Lw = a + k·log₁₀(v/100) finds the factor that matches *your* fan. Reports the fitted k, the intercept (Lw at 100 %) and R², and pushes the fitted k into the other tabs.
- **Lw ⇄ Lp(A)** — bidirectional conversion at an arbitrary distance (hemispherical radiation):
  Lp = Lw − 20·log₁₀(r) − 8, with distance defaulting to 2 m.
- **Lp(A) profile** — sound pressure at a list of distances (defaults: 1, 2, 3, 5, 10, 15, 20 m), plus an auto-scaling log-log decay chart with your distances marked. The x-axis follows your data — 200 m works as well as 2 m.
- **Multi-fan sum** — logarithmic addition of any number of levels, with a quick "N identical fans" shortcut.

## Formulas used

| Quantity | Formula |
|---|---|
| Speed change | ΔL = k · log₁₀(n₂/n₁), k adjustable (default 50) |
| Reverse | n₂ = n₁ · 10^(−ΔL/k) |
| Factor from data | Least-squares fit of Lw = a + k·log₁₀(v/100) |
| Distance attenuation (hemispherical) | Lp = Lw − 20·log₁₀(r) − 8 |
| Summing sources | L_total = 10·log₁₀(Σ 10^(Lᵢ/10)) |

All distances are in metres and levels in dB / dB(A).

## Using it

Just open `fan_noise_calculator.html` in any modern browser, or host it on GitHub Pages. Everything runs client-side; no data leaves the browser.

## Disclaimer

Engineering estimates for preliminary sizing and sanity checks only. Verify against fan curves, relevant standards (e.g. ISO 3744 / AMCA 300) and on-site measurements before making decisions.

## License

Free to use and share — attribution appreciated: "Fan Noise Calculator by bergsgaard".
