# SIEM Log Calculator: User Manual

A single-file, vendor-neutral web page that estimates the **uncompressed daily log ingestion** of a SIEM from the devices you have, how chatty they are, and how big their events are.

- **File:** `siem-log-calculator.html` (self-contained, no installation, no dependencies)
- **Manual version:** 1.5 (5 December 2026)
- **License:** MIT (see [License](#18-license))

> **Read this first.** The calculator is only as good as the numbers you give it. All the default values (EPS, event sizes) are **indicative estimates written from general knowledge**. They are not measured data and they are not taken from any vendor document or published benchmark. Use them to get a first rough figure, then replace them with values measured on your own systems (see [Calibrating with real data](#14-calibrating-with-real-data)).

---

## Table of contents

1. [What it is for](#1-what-it-is-for)
2. [Quick start](#2-quick-start)
3. [Concepts and terminology](#3-concepts-and-terminology)
4. [The interface, section by section](#4-the-interface-section-by-section)
5. [Controls reference](#5-controls-reference)
6. [The sources table](#6-the-sources-table)
7. [Default source assumptions](#7-default-source-assumptions)
8. [Calculation reference](#8-calculation-reference)
9. [Licence check](#9-licence-check)
10. [Projections](#10-projections)
11. [Growth modelling](#11-growth-modelling)
12. [Scenario files (save and load)](#12-scenario-files-save-and-load)
13. [CSV export](#13-csv-export)
14. [Calibrating with real data](#14-calibrating-with-real-data)
15. [Assumptions and limitations](#15-assumptions-and-limitations)
16. [Troubleshooting and FAQ](#16-troubleshooting-and-faq)
17. [Privacy and technical notes](#17-privacy-and-technical-notes)
18. [License](#18-license)

---

## 1. What it is for

Most SIEM platforms are sized, licensed or priced on the volume of data you send them per day. Before you have a running system, that number is unknown. The calculator gives you a defensible estimate by multiplying three things for every type of log source:

```
number of devices  ×  events per second per device  ×  average event size
```

and then adding up the result across all source types, with optional allowances for growth, peaks, verbosity and sources that are not metered.

It estimates **uncompressed, raw event volume**. It deliberately does not model compression, parsing, enrichment, storage, retention, network bandwidth or cost (see [Limitations](#15-assumptions-and-limitations)).

It is generic. It is not tied to any vendor, and nothing in it assumes a particular SIEM, forwarder or log format.

## 2. Quick start

1. Open `siem-log-calculator.html` in a modern browser (double-click the file).
2. In the **Sources** table, type the number of **Devices** for each source type you have. Every row starts at 0, so all totals start at 0.
3. Review the **EPS / device** and **Avg event (B)** values. Replace the defaults with measured values wherever you can.
4. Set your **Growth %** (and the mode and years if you want compound growth), and optionally your **Licence GB/day**.
5. Read the result at the top: the headline GB/day, the billable GB/day, the EPS figures, the licence utilisation, and the **Projection** table (daily, monthly, annual, in GB and TB).
6. Use **Save scenario** to keep your work (the page does not remember anything when you close it), and **Export CSV** for a report.

## 3. Concepts and terminology

| Term | Meaning in this tool |
|---|---|
| **EPS** | Events per second. Here it always means the **daily average** per device, including quiet hours and nights, not a peak. |
| **Event** | One log record as it would be sent to the SIEM (one syslog line, one Windows event, one JSON record). |
| **Avg event (B)** | The average size of one raw event in bytes, **before** compression, parsing or enrichment. |
| **GB / TB** | Decimal units: 1 GB = 10⁹ bytes and 1 TB = 1,000 GB. (Not GiB/TiB.) Some platforms meter in binary units, so check yours. |
| **Base volume** | Volume from your current inputs, before growth. |
| **Planned volume** | Base volume with growth applied. This is the figure in the big headline number. |
| **Free cap** | A per-source amount of GB/day treated as **not billable** (for example, a source your platform does not meter). |
| **Billable volume** | Planned volume minus the free volume. This is the figure compared with your licence. |
| **Verbosity** | A global multiplier on EPS (0.5×, 1×, 2×) to model quieter or noisier logging policies. |
| **Peak EPS factor** | A multiplier applied to planned average EPS to estimate burst rate. |
| **Peak day factor** | A multiplier applied to billable volume to estimate a busy day against the licence. |
| **Licence** | Your licensed or budgeted ingestion, entered in GB/day. |
| **Scenario** | The complete set of rows and settings, which you can save to and load from a JSON file. |

## 4. The interface, section by section

The page is laid out top to bottom as follows.

**Header.** The tool name, an "all values editable" chip, and a chip showing the current verbosity multiplier.

**Headline number and group bars.** The large number is the **planned GB/day** (total, including growth, before free caps). To its right, four bars show the planned GB/day by group: **Servers**, **Network**, **Endpoints** and **Other**. Each bar's length is that group's share of the planned total.

**Stats row.** Four figures:

- **Billable GB / day**: planned volume minus the free caps.
- **Avg EPS**: total planned average events per second (devices × EPS × verbosity × growth, summed over all sources).
- **Peak EPS**: Avg EPS × the Peak EPS factor.
- **Licence utilisation**: billable GB/day as a percentage of your licence, with a status line (see [Licence check](#9-licence-check)). It shows "-" until you enter a licence.

**Yearly strip (compound mode only).** When the growth mode is "Compound / year", a strip appears showing the **billable GB/day for years 0 to 5**. A year turns red if it exceeds your licence.

**Projection table.** Daily, monthly (30 days) and annual (365 days) volume, each as total and billable, in both GB and TB.

**Sources band and controls.** The band shows how many sources are in the table. Below it are two control rows (verbosity, peak factors, growth, mode, years, licence, and the scenario/CSV/reset buttons).

**Sources table.** One row per log source type (see [section 6](#6-the-sources-table)), with a totals row and a **+ Add source** button underneath.

**Notes.** A short summary of the formulas at the bottom of the page.

## 5. Controls reference

| Control | Default | Allowed values | What it does |
|---|---|---|---|
| **Verbosity** (Low / Medium / High) | Medium (1×) | 0.5×, 1×, 2× | Multiplies the EPS of **every** row. It does not change event size. Use it to model a quieter or more verbose audit policy across the board. |
| **Peak EPS ×** | 2 | 1 or more | Peak EPS = planned Avg EPS × this factor. |
| **Peak day ×** | 1.3 | 1 or more | Used only in the licence check: billable GB/day × this factor is compared with the licence to detect busy days. |
| **Growth % (default)** | 20 | -90 or more | The growth rate applied to every source that has no growth rate of its own. |
| **Mode** | One-off margin | One-off margin / Compound / year | How the growth percentage is applied (see [Growth modelling](#11-growth-modelling)). |
| **Years** | 3 | 0 or more | Visible only in compound mode: the number of years of compounding applied to the headline numbers. |
| **Licence GB/day** | empty | 0 or more | Your licensed or budgeted daily ingestion. Leave empty to skip the licence check. |
| **Load scenario** | | a `.json` file | Replaces all rows and settings from a saved scenario. |
| **Save scenario** | | | Downloads `siem-scenario.json`. |
| **Export CSV** | | | Downloads `siem-ingestion-estimate.csv`. |
| **Reset** | | | Restores the 22 default rows (all devices at 0) and all default settings. |
| **+ Add source** | | | Adds a custom row at the bottom. |

## 6. The sources table

Each row describes one **type** of log source (for example "Firewalls - external / perimeter"). The row's numbers apply to **each device of that type**, and the **Devices** field is how many you have.

| Column | Editable | Meaning |
|---|---|---|
| **#** | no | Row number. |
| **Source** | yes | The row name (up to 80 characters). |
| **Group** | yes | Servers, Network, Endpoints or Other. This only affects the colour and the group bars, not the maths. |
| **Devices** | yes | How many devices of this type you have. Starts at 0. |
| **EPS / device** | yes | Average events per second for **one** device (see [Concepts](#3-concepts-and-terminology)). Fractions are fine (for example 0.5). |
| **Avg event (B)** | yes | Average raw event size in bytes. |
| **Free cap (GB/d)** | yes | The GB/day of this source's **planned** volume that is **not billable**. Default 0 (everything is billable). |
| **Growth %** | yes | Optional growth rate for this source only. Empty means "use the default growth". The default value is shown as a grey placeholder. |
| **GB / day** | no | This row's **base** volume (before growth). |
| **Share** | no | This row's share of the **base** total. |
| **×** | button | Removes the row. |

The **totals row** at the bottom shows the base totals: total devices, total EPS (including the verbosity multiplier) and total base GB/day.

You can have up to 200 rows. Renaming, regrouping, adding and removing rows are all supported, and all of it is saved in a scenario file.

## 7. Default source assumptions

The table below lists every default row. **None of these values has been validated.** They are rough, typical-order-of-magnitude figures that I chose so the page shows plausible numbers out of the box. The "GB/day per device" column is simply EPS × bytes × 86,400 ÷ 10⁹.

"Confidence" is a **subjective** rating of how likely the default is to be within a factor of two of reality for a typical mid-sized environment. "Low" means it could easily be off by 5 to 10 times or more.

| Source | EPS | Avg event (B) | ≈ GB/day per device | What the default assumes, and what moves it | Confidence |
|---|---:|---:|---:|---|---|
| Windows servers - high EPS | 120 | 800 | 8.29 | Domain controllers and servers with detailed security auditing (logons, Kerberos, object access). Driven by audit policy, number of users and authentication load. Can be far higher on busy domain controllers. | Low |
| Windows servers - medium EPS | 25 | 700 | 1.51 | Member/application servers with moderate auditing. | Low |
| Windows servers - low EPS | 5 | 600 | 0.26 | Lightly used servers with default or minimal auditing. | Medium |
| Linux servers | 10 | 300 | 0.26 | Syslog, authentication and system messages. Enabling `auditd` or command auditing can multiply this by 10 or more. | Low |
| Hypervisors | 5 | 250 | 0.11 | Host-level events and task logs (not guest OS logs, which belong to their own rows). | Medium |
| Web servers | 50 | 400 | 1.73 | Access and error logs. Proportional to request rate: a busy public site can be orders of magnitude higher. | Low |
| Email servers | 30 | 450 | 1.17 | Message tracking and authentication logs. Driven by mailbox count and mail flow. | Low |
| Database servers | 15 | 600 | 0.78 | Connection, error and basic audit events. Statement-level auditing can be 10 times higher or more. | Low |
| Web application servers | 40 | 500 | 1.73 | Application and access logs combined. Debug logging or request tracing raises it a lot. | Low |
| DNS / DHCP servers | 50 | 200 | 0.86 | Combined DNS and DHCP activity. Full DNS query logging is much higher; DHCP alone is much lower. | Low |
| Firewalls - internal | 100 | 450 | 3.89 | East-west/segmentation firewalls logging some allowed traffic. | Low |
| Firewalls - external / perimeter | 300 | 450 | 11.66 | Perimeter firewalls logging traffic sessions. Logging only denied traffic would be far lower; logging every session far higher. | Low |
| Network IPS / IDS | 40 | 900 | 3.11 | Alerts and metadata, in larger structured records. Driven by signature set and traffic. | Low |
| Proxies / web gateways | 150 | 500 | 6.48 | One access-log line per web request per gateway. Scales with the number of users. | Low |
| VPN gateways | 10 | 300 | 0.26 | Session and authentication events. Scales with remote user count. | Low |
| Load balancers | 80 | 400 | 2.76 | Request logs. Scales with traffic. | Low |
| Routers | 2 | 200 | 0.035 | Link state, configuration and authentication messages. | Medium |
| Switches | 0.5 | 180 | 0.008 | Port and authentication messages. | Medium |
| Enterprise laptops (Windows 11) | 1 | 650 | 0.056 | A managed Windows 11 workstation with a standard audit policy and no extra forwarding. About 56 MB/day per laptop. Adding Sysmon or verbose PowerShell logging raises it a lot. | Low |
| EDR (forwarded telemetry) | 0.3 | 1000 | 0.026 | Per endpoint. Depends entirely on whether you forward only detections or the full telemetry stream. | Low |
| Cloud / SaaS audit logs (per tenant) | 5 | 700 | 0.30 | "Devices" means tenants or accounts. Structured JSON audit records. Driven by user activity. | Low |
| Other (free EPS) | 0 | 500 | 0 | A catch-all. Set **Devices to 1**, then enter the total EPS of whatever it represents. | n/a |

**General guidance on event size.** As a rough sense of scale: syslog-style lines are often a few hundred bytes. Windows events are typically larger and depend heavily on the format (XML, JSON, key-value) and on whether the human-readable message text is included. Structured JSON from cloud services and EDR tools is often larger still. These are generalisations; the real value for your environment is what you should use.

**Why EPS is the least reliable number.** The same device type can produce vastly different volumes depending on audit policy, logging level, what is logged (for example denied versus all traffic), and how busy the system is. A figure that is right for one organisation can be 10 times wrong for another. This is why measuring is better than any default.

## 8. Calculation reference

All calculations are done live in the browser. Notation: *d* devices, *e* EPS per device, *s* average event bytes, *v* verbosity multiplier, *g* the source's growth rate (its own, or the default) as a decimal.

**Per-row base volume**

```
events/sec      = d × e × v
bytes/day       = events/sec × s × 86,400
GB/day (base)   = bytes/day ÷ 10⁹
```

**Growth factor for a row** (depends on the mode, see [section 11](#11-growth-modelling))

```
one-off:   factor = 1 + g
compound:  factor = (1 + g)^years
```

**Planned and billable**

```
planned GB/day (row)   = base GB/day × factor
free GB/day (row)      = min(planned GB/day, free cap)
billable GB/day (row)  = planned − free

Planned total   = sum of planned over all rows        (headline number)
Billable total  = sum of billable over all rows       ("Billable GB / day")
```

**EPS figures**

```
Avg EPS  = sum over rows of (d × e × v × factor)
Peak EPS = Avg EPS × Peak EPS factor
```

Free caps do not reduce the EPS figures.

**Group bars.** The planned GB/day of each group, with bar length relative to the planned total.

**Share column.** Row base GB/day ÷ total base GB/day.

### Worked example

Take two rows only: 10 "Windows servers - high EPS" (120 EPS, 800 B) and 2 "Firewalls - external / perimeter" (300 EPS, 450 B). Default growth 20%, verbosity 1×.

| Step | Calculation | Result |
|---|---|---|
| Windows base | 10 × 120 × 800 × 86,400 ÷ 10⁹ | 82.94 GB/day |
| Firewall base | 2 × 300 × 450 × 86,400 ÷ 10⁹ | 23.33 GB/day |
| Base total | | 106.27 GB/day |
| One-off growth 20% | 106.27 × 1.2 | 127.53 GB/day planned |
| Compound growth, 3 years | 106.27 × 1.2³ (= 1.728) | 183.64 GB/day planned |
| Avg EPS (one-off) | (10 × 120 + 2 × 300) × 1.2 = 1,800 × 1.2 | 2,160 EPS |
| Peak EPS (factor 2) | 2,160 × 2 | 4,320 EPS |

Now add a **free cap of 20 GB/day** on the firewall row (one-off growth). The firewall's planned volume is 23.33 × 1.2 = 27.99 GB/day, so 20 GB/day is free and the billable total is 127.53 − 20 = **107.53 GB/day**.

With a licence of 150 GB/day, utilisation is 107.53 ÷ 150 = 72%, and a peak day (107.53 × 1.3 = 139.8) is still below the licence, so the status reads "within licence". With a licence of 120 GB/day, utilisation is 90%, but the peak day (139.8) exceeds the licence, so the status reads "peak days may exceed".

## 9. Licence check

Enter your licensed or budgeted daily ingestion in **Licence GB/day**. The tool computes:

```
utilisation = billable GB/day ÷ licence × 100
```

The status line below the percentage is chosen in this order:

| Condition | Status (colour) |
|---|---|
| Utilisation above 100% and today's volume (growth off, free caps still applied) fits within the licence | **growth exceeds licence** (red) |
| Utilisation above 100% and today's volume does not fit either | **over licence** (red) |
| Billable GB/day × Peak day factor is above the licence | **peak days may exceed** (amber) |
| Otherwise | **within licence (N GB/day)** (normal) |

If the licence field is empty, the check is skipped and the figure shows "-". The check uses **billable** volume at the growth level you selected, so it responds to the mode, years, per-source growth and free caps.

The licence is entered in GB/day only. If your licence is stated per year, divide by 365 yourself (for example, 100 TB/year ≈ 274 GB/day).

## 10. Projections

The **Projection** table converts the selected-growth daily volume into longer periods:

| Row | Multiplier | Columns |
|---|---|---|
| Daily | × 1 | Total GB, Total TB, Billable GB, Billable TB |
| Monthly (30 d) | × 30 | same |
| Annual (365 d) | × 365 | same |

- **Total** is the planned volume (growth applied, before free caps). **Billable** is after the free caps.
- The month is a fixed 30 days and the year a fixed 365 days. There is no leap-year or calendar-month adjustment.
- These are **run-rate** projections: the growth-adjusted daily volume held constant for the whole period. In compound mode, the daily volume is the one for the **selected year** (the Years field). The projection does not add up several years of growth, and the volume does not grow within the period.

The **yearly strip** (compound mode only) is a separate view: it shows the billable GB/day at year 0, 1, 2, 3, 4 and 5, using each source's own growth rate compounded. It always shows years 0 to 5, regardless of the Years field.

## 11. Growth modelling

There are two modes, selected with **Mode**:

**One-off margin.** A single uplift: `volume × (1 + g)`. Use it as a safety margin or for a one-time expected increase. The Years field is hidden and ignored.

**Compound / year.** The rate is **per year** and compounds: `volume × (1 + g)^years`. For example, 20% over 3 years gives a factor of 1.728, not 1.6. Use it for multi-year planning.

**Per-source growth.** Each row has its own **Growth %** field. When it is empty the row uses the default growth. When it has a value, that value replaces the default for that row, in both modes. This lets you model, for example, a fast-growing cloud source alongside a flat network estate, or a legacy system being retired (negative values down to -90% are accepted).

Other notes:

- Growth is applied to **volume**, equally to the event count and the size (the tool does not separate the two).
- Devices are assumed constant. If your device count will grow, either use growth as a proxy or edit the device numbers.
- Growth is applied **before** free caps. A free cap is a fixed amount and does not grow, so billable volume can grow faster than total volume once a capped source exceeds its cap.
- The headline label says "incl. growth". In compound mode it reflects the volume at the selected year, not today.

## 12. Scenario files (save and load)

The page keeps nothing between sessions: closing or refreshing it clears all values. **Save scenario** downloads `siem-scenario.json` containing every row and setting. **Load scenario** reads such a file back and replaces everything on the page.

Use scenario files to keep estimates, compare variants (for example "current" versus "after migration"), or hand an estimate to a colleague.

### File format

```json
{
  "app": "siem-log-calculator",
  "version": 1,
  "settings": {
    "verbosity": 1,
    "peakEps": 2,
    "peakDay": 1.3,
    "growthPct": 20,
    "growthMode": "compound",
    "years": 3,
    "licenceGBday": 150
  },
  "rows": [
    {
      "name": "Windows servers - high EPS",
      "group": "Servers",
      "devices": 10,
      "epsPerDevice": 120,
      "avgEventBytes": 800,
      "freeCapGBday": 0,
      "growthPct": null
    }
  ]
}
```

`growthPct: null` means "use the default growth". `licenceGBday: null` means no licence set. `growthMode` is `"compound"` or `"one-off"`.

### Validation on load

The loader treats the file as untrusted and sanitises it:

- The file must contain a `rows` array with at most 200 entries, and must be under 1 MB. Otherwise the message "Invalid scenario file" (or "File too large") appears and nothing changes.
- Names are cut to 80 characters and are always displayed as plain text.
- `group` must be Servers, Network, Endpoints or Other; anything else becomes Other.
- Numbers are limited to sane ranges: devices, EPS and event size 0 to 10,000,000; free cap 0 to 1,000,000,000; growth -90 to 1,000; years 0 to 50; peak factors 1 to 1,000. Missing or invalid numbers fall back to 0 (rows) or to the default (settings).
- `verbosity` must be 0.5, 1 or 2, otherwise it becomes 1.
- Unknown keys are ignored. The `app` and `version` fields are written when saving but are not checked when loading.

You can edit a scenario file by hand in any text editor, which is a convenient way to prepare a large estate.

## 13. CSV export

**Export CSV** downloads `siem-ingestion-estimate.csv`, which contains what is on screen at that moment. The file is plain text with comma separators and dot decimals, numbers unformatted (no thousands separators).

**Block 1: one line per source**

```
Source, Group, Devices, EPS per device, Avg event bytes, Free cap GB/day,
Growth % (blank = default), Verbosity, GB per day (base), GB per day (planned)
```

Followed by a **Total** line with the base and planned GB/day sums.

**Block 2: summary lines**

- `Default growth`: for example `20% one-off` or `20% compound over 3 years`.
- `Planned GB/day incl. growth`
- `Billable GB/day`

**Block 3: projection**

```
Projection (at selected growth), Total GB, Total TB, Billable GB, Billable TB
Daily / Monthly (30 d) / Annual (365 d)
```

**Block 4: licence**

- `Licence GB/day` (0.00 if none entered)
- `Licence utilisation` (a percentage, or "-")

Notes:

- Source names that begin with `=`, `+`, `-` or `@` are written with a leading apostrophe so spreadsheet programs do not interpret them as formulas.
- The average and peak EPS figures and the peak factors are **not** in the CSV. They are on screen only, and the peak factors are stored in the scenario file.
- **Excel in European locales** (for example Italian) often expects a semicolon as the separator and a comma as the decimal mark, so a double-click may put everything in one column. Use **Data → From Text/CSV** and set the delimiter to comma and the decimal separator to dot.

## 14. Calibrating with real data

The best way to improve accuracy is to replace the defaults with measurements from your own systems.

**What to measure, per source type.** Choose one or a few representative devices and record, over at least 24 hours:

1. The **number of events**. Divide by 86,400 to get the daily average EPS.
2. The **total size in bytes** of those events. Divide by the number of events to get the average event size.

Measure in the **same form the events will be sent to the SIEM** if possible, for example at the collector or forwarder output. Adding JSON wrapping, metadata or syslog headers changes the size.

**Sampling advice.**

- Use a full 24 hours so quiet and busy hours are both included, and ideally include a weekday and a weekend day.
- Pick devices that are typical for their type, and measure a few to see the spread.
- To estimate the **Peak EPS factor**, count the events in the busiest hour, divide by 3,600, and divide that by the daily average EPS.
- To estimate the **Peak day factor**, compare the busiest day in your sample to the average day.

**Example: a Windows event log** (PowerShell, run as administrator for the Security log; this can be slow on busy servers):

```powershell
$since  = (Get-Date).AddHours(-24)
$events = Get-WinEvent -FilterHashtable @{ LogName = 'Security'; StartTime = $since }
$count  = $events.Count
$avgB   = ($events | Select-Object -First 5000 |
           ForEach-Object { [Text.Encoding]::UTF8.GetByteCount($_.ToXml()) } |
           Measure-Object -Average).Average
"{0} events, {1:N2} EPS, {2:N0} bytes average" -f $count, ($count / 86400), $avgB
```

The size here is that of the event's XML representation. If your forwarder sends a different format, measure at its output instead.

**Example: a text log of one full day** (for example, a day of syslog from your collector):

```bash
awk '{ b += length($0) + 1 } END { printf "events=%d  EPS=%.2f  avg_bytes=%.0f\n", NR, NR/86400, b/NR }' day.log
```

**Another good source:** if you already run a log platform, its own ingestion reports per log type usually give daily volume and event counts directly. Divide by the number of contributing devices to get per-device values.

## 15. Assumptions and limitations

**Assumptions built into the tool**

- EPS is a **flat daily average**. Daily and weekly patterns are not modelled, only a single peak factor.
- Every device of a type behaves identically. Mixed populations should be split into several rows (for example high, medium and low).
- Growth is applied uniformly in time and equally to event count and size.
- Device counts are constant over the projection.
- A month is 30 days and a year is 365 days.
- Volume is **raw and uncompressed**, in decimal units (1 GB = 10⁹ bytes).
- Peak EPS and peak-day checks use simple multipliers that you set. The defaults (2 and 1.3) are rules of thumb, not measured values.

**What the tool does not do**

- It does not estimate storage, retention, compression ratios, network bandwidth, cost or hardware sizing.
- It does not model parsing, normalisation or enrichment, which can make the stored or metered size differ from the raw size.
- It does not know how any particular vendor measures or bills ingestion (raw size, parsed size, per event, and so on). **Confirm how your platform meters data** before relying on the output for a licensing decision.
- It does not include vendor-specific allowances or free tiers beyond the generic free cap you enter yourself.
- It does not persist anything between sessions, other than files you save.

**Status of testing.** The calculation logic and the file features (scenario save/load, CSV, add/remove, reset) were checked in an automated, simulated-browser test. The page was not exhaustively tested across real browsers and devices, so check the results in your own browser and sanity-check the numbers against a known case.

## 16. Troubleshooting and FAQ

**Everything shows 0 when I open the page.** By design: all device counts start at 0. Enter your device counts.

**The "Other" row shows no volume.** Its default is 0 EPS and 0 devices. Set **Devices** to 1 and enter the total EPS of whatever you want to represent.

**Licence utilisation shows "-".** No licence is set. Enter a value in **Licence GB/day**.

**My licence is stated in TB per year.** Convert it to GB/day: multiply by 1,000 and divide by 365 (100 TB/year ≈ 274 GB/day).

**The per-source Growth % field looks empty but contains a grey number.** The grey number is only a placeholder showing the default growth. The field is empty, which means that row uses the default.

**Billable is lower than the headline number.** You set one or more free caps. Billable = planned − free.

**The yearly strip is missing.** It only appears in compound mode.

**The monthly figure is not the same as the calendar month I need.** The tool uses exactly 30 days. Multiply the daily figure yourself for a different length.

**Load scenario says "Invalid scenario file".** The file is not valid JSON, has no `rows` array, or has more than 200 rows. Compare it with the example in [section 12](#12-scenario-files-save-and-load), or save a fresh scenario and edit that.

**Reset removed my custom rows.** Reset restores the default 22 rows and default settings. Save a scenario first if you want to keep your work.

**The CSV opens as a single column in Excel.** See the note on European locales in [section 13](#13-csv-export).

**The numbers look too high or too low.** Check, in order: the devices count, the EPS of the largest rows (firewalls, proxies, domain controllers usually dominate), the verbosity setting, and the growth settings. Then measure the largest contributors on real systems.

## 17. Privacy and technical notes

- The page is a **single self-contained HTML file** with its own styles and script. It loads no external libraries, fonts or images and makes **no network requests**.
- Everything you enter stays in the page. Nothing is uploaded, and the page does not use cookies or browser storage.
- Files are read and written locally: scenario and CSV files are generated in the browser and saved by the browser's download mechanism.
- It works offline and can be hosted as a static file (for example on an internal web server or a static hosting service).
- It targets modern desktop and mobile browsers. Wide tables scroll horizontally on narrow screens.

## 18. License

This software and this manual are released under the **MIT License**.

```
MIT License

Copyright (c) 2026 Peter

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**Additional disclaimer.** The calculator produces estimates, not guarantees. It is not a quote, a licensing statement or a substitute for vendor sizing guidance. Always validate the figures against measurements from your own environment and against your platform's actual metering rules before making purchasing or licensing decisions.
