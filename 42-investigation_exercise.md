---
SPDX-FileCopyrightText: © 2026 Menacit AB <foss@menacit.se>
SPDX-License-Identifier: CC-BY-SA-4.0

title: "Logging course: Incident investigation exercise"
author: "Joel Rangsmo <joel@menacit.se>"
footer: "© Course authors (CC BY-SA 4.0)"
description: "Presentation about incident investigation exercise"
keywords:
  - "logging"
  - "siem"
  - "course"
color: "#ffffff"
class:
  - "invert"
style: |
  section.center {
    text-align: center;
  }
  table strong {
    color: #d63030;
  }
  table em {
    color: #2ce172;
  }

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Marcin Wichary (CC BY 2.0)" -->
# Group exercise

![bg right:30%](images/42-abandoned_house_1.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Marcin Wichary (CC BY 2.0)" -->
## Exercise: Incident investigation
Participants will be split into groups.

Each group will be tasked with investigating
a mock incident in OpenSearch based on
a single alert description with
limited knowledge of the target
organization's IT environment.

After presentation, send your notes
and incident timeline to
**[courses+log_014201@%EMAIL_DOMAIN%](mailto:courses+log_014201@%EMAIL_DOMAIN%)**.

![bg right:30%](images/42-abandoned_house_1.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Marcin Wichary (CC BY 2.0)" -->
## The alert
> **Time:** 2026-12-09T19:16:34Z
> **Host:** qa-01
> **Description:**
> Reconnaissance tool executed: nmap

![bg right:30%](images/42-abandoned_house_1.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Marcin Wichary (CC BY 2.0)" -->
## Source data
Available in the index "examplify-logs"
of every participant's lab environment.

Events between 2026-12-09T18:47:14Z
and 2026-12-09T19:58:03Z.

![bg right:30%](images/42-abandoned_house_1.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Marcin Wichary (CC BY 2.0)" -->
## Data enrichment
Many of the events have been enriched
with useful information at index-time.

- `cmdb.*`
- `hr.*`
- `source.geo.*`
- `destination.geo.*`
- `threat.*`
- `gtfobins.*`

![bg right:30%](images/42-abandoned_house_1.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Marcin Wichary (CC BY 2.0)" -->
## General guidance
Try to determine which data sources are available.

Google is your _friend_, but remember that
the events contain mock data.

Discuss how to split the work.

Remember to document continuously
and try backing up speculation
with multiple data sources.

Try to keep the presentation professional.

![bg right:30%](images/42-abandoned_house_1.jpg)
