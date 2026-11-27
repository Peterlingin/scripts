# SIEM Log Calculator

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A single-file, vendor-neutral web page that estimates the **uncompressed daily log ingestion** of a SIEM from your devices, their event rates and their event sizes.

No installation, no dependencies, no server, and no network requests: open the HTML file in a browser and everything runs locally.

> **Note:** the default EPS and event-size values are indicative estimates, not measured data or vendor figures. Replace them with measurements from your own systems before relying on the results.

## Features

- **22 ready-made source types** across Servers, Network, Endpoints and Other: Windows servers (high/medium/low EPS), Linux, hypervisors, web, email, database and web application servers, DNS/DHCP, internal and external firewalls, IPS/IDS, proxies, VPN, load balancers, routers, switches, Windows 11 laptops, EDR, cloud/SaaS audit logs, and a free "Other" row
- **Add, rename, regroup and remove** your own sources
- **Daily, monthly and annual projections** in GB and TB, total and billable
- **Growth modelling**: one-off margin or compound yearly growth, with an optional **per-source** growth rate
- **Verbosity** multiplier, **peak EPS** and **peak day** factors
- **Free caps** per source for volume your platform does not meter
- **Licence check**: utilisation against your daily licence, with warnings for growth and peak days
- **Save and load scenarios** as JSON files
- **CSV export** of the full estimate

## Quick start

1. Download `siem-log-calculator.html`.
2. Open it in a modern browser (double-click the file).
3. Enter the number of devices for each source type, then adjust EPS and event size to your environment.
4. Set growth and, optionally, your licence in GB/day.
5. Use **Save scenario** to keep your work. The page does not remember anything when closed.

### Hosting it (optional)

It is a static file, so it can be served from any web server. For GitHub Pages, enable Pages for the repository (Settings, then Pages) and publish the branch. Rename `siem-log-calculator.html` to `index.html` if you want it to load at the site root.

## How the estimate works

For each source type:

```
GB/day = devices × EPS per device × verbosity × avg event bytes × 86,400 ÷ 10⁹
```

Growth is then applied (`× (1 + g)` one-off, or `× (1 + g)^years` compound), free caps are deducted to get the billable volume, and the result is compared with your licence. Units are decimal (1 GB = 10⁹ bytes, 1 TB = 1,000 GB).

## Documentation

The full manual covers every control, the exact formulas with a worked example, the reasoning behind every default value, the scenario and CSV formats, and how to measure real EPS and event sizes: [siem-log-calculator-manual.md](siem-log-calculator-manual.md).

## Limitations

- Estimates raw, uncompressed volume only. It does not model storage, retention, compression, bandwidth or cost.
- EPS is treated as a flat daily average, with peaks handled by simple multipliers.
- It does not know how a specific vendor meters ingestion. Confirm that with your platform before making licensing decisions.

## License

Released under the [MIT License](LICENSE).
