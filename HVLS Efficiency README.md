# HVLS Fan Efficiency — Wire-to-Air Check

A free, browser-based tool for a quick plausibility check of **HVLS (High-Volume Low-Speed) fan** performance claims.

Enter the fan diameter, electrical input power and stated airflow from a manufacturer's datasheet — the calculator estimates the **wire-to-air efficiency** and shows whether the figures are physically plausible.

**Live tool:** https://bergsgaard.github.io/HVLS_efficiency/

No account, no installation, no network calls — everything runs locally in your browser.

---

## Why this exists

While working as a test technician verifying HVLS air-circulation fans, I found that manufacturer-stated airflow figures were frequently exaggerated — in many cases by a wide margin. Some datasheets implied an air power output larger than the electrical input, which is physically impossible; independent findings suggest realistic wire-to-air efficiency for HVLS fans is well below 40–50 %.

A spreadsheet was the first solution, but it is awkward to share and hard for a layperson to use. This app reduces the check to **three numbers** that are normally published on a manufacturer's website, and gives a clear answer on whether the claim can be trusted.

## How it works

The calculator estimates the air power leaving the fan from the swept area and the average air velocity:

```
A = π · (d / 2)²          swept area (m²)
v = Q / A                 average velocity (m/s)
Pt = ½ · ρ · v²           dynamic pressure (Pa), ρ = 1.2 kg/m³ (standard air)

Efficiency = (Q · Pt) / Electrical Input Power × 100 %
```

### Inputs

| Input | Description | Typical unit |
|---|---|---|
| Fan diameter | Swept diameter of the fan | m / mm / ft / inch |
| Electrical input power | Power drawn from the supply | W / kW |
| Airflow | Manufacturer-stated airflow | m³/h / m³/s / cfm |

### Output

- **Air power** (W) — the useful power delivered to the air
- **Wire-to-air efficiency** (%) — air power divided by electrical input
- **Plausibility indication** — whether the stated figures are realistically achievable

## Using the tool

1. Open https://bergsgaard.github.io/HVLS_efficiency/
2. Enter the three values from the datasheet
3. Read the estimated efficiency and the plausibility assessment

A **PWA version** is also available in this repository, which can be installed on a phone or desktop and runs offline once loaded.

## Assumptions and limitations

- The calculation uses a **uniform-velocity assumption**: total pressure is estimated from the average velocity over the swept area. Real HVLS fans have a non-uniform velocity profile, so the result is an order-of-magnitude check, not a laboratory measurement.
- Air density is fixed at **ρ = 1.2 kg/m³** (standard air).
- The result is an **initial plausibility check only**. For consequential decisions, verify against a recognised test standard (e.g. AMCA 230 / ISO 5801), a wind-tunnel or velocity-traverse measurement, and actual input power measurements.
- Efficiency comparisons between fans should use identical test conditions and include all electrical input power, not just motor nameplate rating.

## Repository contents

| File | Purpose |
|---|---|
| `index.html` | Landing page / entry point |
| `Fan Wire-to-Air Efficiency.html` | Main HVLS calculator |
| `Fan Wire-to-Air Efficiency PWA.html` | Installable / offline PWA build |
| `manifest.webmanifest`, `sw.js` | PWA manifest and service worker |
| `start.html` | Alternative start page |
| `fan_noise_calculator.html` | Fan Noise Calculator (companion tool) |
| `Fan_Noise_Calculator_README.md` | Documentation for the noise calculator |

## Related tools

- **Fan Noise Calculator** — https://bergsgaard.github.io/fan_noise_calculator/
- **Fan Laws Calculator** — https://bergsgaard.github.io/Fan-Laws-Calculator/

## Running locally

The tool is a single standalone HTML file. Download `Fan Wire-to-Air Efficiency.html` and open it directly in any modern browser — no build step or server required. For the PWA version, serve the repository over HTTPS (e.g. GitHub Pages) so the service worker can register.

## Disclaimer

This software is provided for **educational and preliminary assessment purposes only**. All results are estimates based on simplified engineering assumptions and must not be treated as verified performance data. Always confirm manufacturer claims with independent measurements and applicable standards.

## License

See the [LICENSE](LICENSE) file in this repository.
