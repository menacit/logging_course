---
SPDX-FileCopyrightText: © 2026 Menacit AB <foss@menacit.se>
SPDX-License-Identifier: CC-BY-SA-4.0

title: "Logging course: Alternative query languages"
author: "Joel Rangsmo <joel@menacit.se>"
footer: "© Course authors (CC BY-SA 4.0)"
description: "Introduction to different query/filtering languages in logging course"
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
<!-- _footer: "%ATTRIBUTION_PREFIX% David Revoy (CC BY 3.0)" -->
# Query languages
### Alternatives for data exploration

![bg right:30%](images/28-airship.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% David Revoy (CC BY 3.0)" -->
Through plugins, OpenSearch provides
several different query languages
besides Lucene for querying and
aggregating documents.  

Let's have a look at these!

![bg right:30%](images/28-airship.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Thierry Ehrmann (CC BY 2.0)" -->
## DQL
**D**ashboard **Q**uery **L**anguage.  

Default option in OpenSearch Dashboards.  

Aims to simplify common use-cases
for data filtering.

No syntax to express aggregations
or "must \+ should" (scoring).

![bg right:30%](images/28-server_rack.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Thierry Ehrmann (CC BY 2.0)" -->
```
# Search for words in any field
"login failed"

# Search for documents containing
# specified string in username field
user:mallory

# Combine multiple search terms using
# conditional statments and make use
# of wildcards and nummeric filters
hostname:db-*.int.example.org \
and (log_level >= 5 or type:exception)

# Search for words "login" or "failed"
login failed

# Search for any field contain the
# string "crypt" ("decrypt"/"encrypt"/...)
*crypt*
```

![bg right:30%](images/28-server_rack.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Pelle Sten (CC BY 2.0)" -->
## PPL
**P**iped **P**rocessing **L**anguage.
  
Comfortable for UNIX power-users
and veterans of Splunk/Logpoint.  

Supports easy runtime field creation
and other advanced features.

Project seems to be heavily pushing
it to replace DQL long-term.

![bg right:30%](images/28-rusty_silos.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Pelle Sten (CC BY 2.0)" -->
```
# Query all documents in index
# pattern, filter results and
# choose specific output fields
search source=logs-auth-* 
| where status='failed'
| fields user, source_ip

# Perform search-time field
# parsing and filter results
search source=logs-auth-* 
| parse user '.+@(?<domain>.+)'
| where domain='example.com'
| fields user, source_ip
```

![bg right:30%](images/28-rusty_silos.jpg)

<!--
https://docs.opensearch.org/latest/search-plugins/sql/ppl/index/
-->

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Jennifer Morrow (CC BY 2.0)" -->
## SQL
**S**tructured **Q**uery **L**anguage.  

Many developers and sysadmins are
already proficient in SQL,
enabling easy onboarding.

Enables us to treat OpenSearch like
a traditional relational database.

![bg right:30%](images/28-mirror_spheres.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Jennifer Morrow (CC BY 2.0)" -->
```sql
-- Treat index pattern as
-- table name, document as
-- row and field as
-- column name
SELECT user, source_ip
FROM logs-auth-*
WHERE status = 'failed';

-- Basic aggregation for
-- failed logins per IP
SELECT COUNT(user), source_ip
FROM logs-auth-*
WHERE status = 'failed'
GROUP BY source_ip;
```

![bg right:30%](images/28-mirror_spheres.jpg)

<!--
https://docs.opensearch.org/latest/search-plugins/sql/sql/index/
-->

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Stig Nygaard (CC BY 2.0)" -->
## The downsides
When developing detection rules,
you'll quickly hit the limits of DQL.

Due to complexities of translating
PPL/SQL to LQL (very different), 
some errors may occur that are
quite tricky to debug.

SQL support is immature.

Some functionality in OpenSearch
components only support LQL or PPL.

![bg right:30%](images/28-little_gunver.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Halfrain (CC BY-SA 2.0)" -->
If you wanna learn more, checkout the
OpenSearch documentation for
[DQL](https://opensearch.org/docs/latest/dashboards/dql/) and [SQL/PPL](https://opensearch.org/docs/latest/search-plugins/sql/index/)

Feel like giving 'em a try?
Have a look at the [query workbench](https://docs.opensearch.org/latest/dashboards/query-workbench/)
and ["SQL and PPL"](https://docs.opensearch.org/latest/search-plugins/sql/cli/) CLI tool.

![bg right:30%](images/28-red_moon.jpg)
