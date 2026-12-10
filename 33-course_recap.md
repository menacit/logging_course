---
SPDX-FileCopyrightText: © 2026 Menacit AB <foss@menacit.se>
SPDX-License-Identifier: CC-BY-SA-4.0

title: "Logging course: Course recap"
author: "Joel Rangsmo <joel@menacit.se>"
footer: "© Course authors (CC BY-SA 4.0)"
description: "Recap of material covered in logging course"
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
<!-- _footer: "%ATTRIBUTION_PREFIX% Nicholas A. Tonelli (CC0 1.0)" -->
# Course recap
### Let's refresh our memory

![bg right:30%](images/33-fall_train_tracks.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Lars Juhl Jensen (CC BY 2.0)" -->
## Linux auditing
Applications on Linux commonly log
security related events to syslog.
  
FIM software can be combined with
"inotify" feature for efficiency
and ability to detect reads.  

The Linux audit framework enables
logging syscalls and other kernel
activity of interest.

Features like "eBPF" are beginning to
replace current audit functionality,
mainly due to its flexibility.
 
![bg right:30%](images/33-panda.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Sergei Gussev (CC BY 2.0)" -->
OpenSearch provides support for queries
using LQL, DQL, PPL and SQL.  

DQL, PPL and SQL gets translated to LQL,
with varying degrees of success and
quality of error messages.

Done with everything else?
Revisit the "Playing with PPL" exercise.
 
![bg right:30%](images/33-singapore_gardens.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Yellowcloud (CC BY 2.0)" -->
## AI/ML for log analysis
While a centralized log solution can
act as a data source for AI/ML, it
may also improve the search and
analysis experience.  
  
The RCF algorithm is commonly used
for anomaly detection.  

NLP and LLMs can be used to provide
semantic and conversational searching.

Wanna learn more? Check out the
documentation for "Agentic searches".
 
![bg right:30%](images/33-stones_moss.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% William Warby (CC BY 2.0)" -->
## Integrity monitoring
If we can't trust the integrity of a system,
we can't put much faith in its logs.
    
Using a FIM is a good start, but not enough.
  
Solutions like secure boot/measured boot tries
to prevent/detect manipulation of low-level
software, such as the UEFI implementation.
  
Features like Linux's IMA enables runtime
detection of untrusted/manipulated software.
  
Not bulletproof, but an improvement.
  
(Side-quest into disk snapshots/forensics)

![bg right:30%](images/33-monkey.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Rob Hurson (CC BY-SA 2.0)" -->
## Logging agents
Overview of high-level requirements
(encryption, authentication, filtering, etc!).

Main focus on "Elastic Beats".

Small data shippers with focus on
collection from one data source\*.

"libbeat" provides everything
that they have in common.

![bg right:30%](images/33-radio_outpost.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Marcin Wichary (CC BY 2.0)" -->
All caught up?  
Let's move on!
 
![bg right:30%](images/33-oops_key.jpg)
