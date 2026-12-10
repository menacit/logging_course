---
SPDX-FileCopyrightText: © 2026 Menacit AB <foss@menacit.se>
SPDX-License-Identifier: CC-BY-SA-4.0

title: "Logging course: Life of a SOC analyst"
author: "Joel Rangsmo <joel@menacit.se>"
footer: "© Course authors (CC BY-SA 4.0)"
description: "Presentation about working in a SOC and the work as security analyst"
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
<!-- _footer: "%ATTRIBUTION_PREFIX% Jan Helebrant (CC0 1.0)" -->
# Life as a SOC analyst

![bg right:30%](images/41-bear_sculpture.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Jan Helebrant (CC0 1.0)" -->
During the course, we've talked briefly about
analysts working with reactive security
in **S**ecurity **O**perations **C**enters.

What does a day in their life look like?

How do they approach investigations?

Who else works in the SOC?

![bg right:30%](images/41-bear_sculpture.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Jan Helebrant (CC0 1.0)" -->
Beware of generalizations!

For this presentation,
we'll focus on a SOC at a
**M**anaged **S**ecurity **S**ervices **P**rovider.

...much will however apply to
an in-house analyst as well.

![bg right:30%](images/41-bear_sculpture.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Joel Rangsmo (CC BY-SA 4.0)" -->
With that out of the way,
let us begin!

![bg right:30%](images/41-face_statue_on_stone_with_moss.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Joel Rangsmo (CC BY-SA 4.0)" -->
## The ideal analyst\*
- Broad knowledge
- Curious
- Patient
- "Evil mindset"
- Open to shift work

![bg right:30%](images/41-face_statue_on_stone_with_moss.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Joel Rangsmo (CC BY-SA 4.0)" -->
During their shift,
work is typically driven
by a SIEM alert queue.

Investigate and determine
if it's a true-positive.

...often with limited knowledge
of the customer IT environments!

Escalate and possibly remediate.

...typically under time pressure due
to **S**ervice-**L**evel **A**greements.

![bg right:30%](images/41-face_statue_on_stone_with_moss.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Joel Rangsmo (CC BY-SA 4.0)" -->
Works in a team with other analysts.

Commonly split into different "tiers"
with varying degrees of responsibility
and task complexity.

T1 deals with basic alert triage,
T2 helps with investigation/customer contact,
T3 acts as support, performs threat hunting...

![bg right:30%](images/41-face_statue_on_stone_with_moss.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Joel Rangsmo (CC BY-SA 4.0)" -->
Besides analysts, you'll typically find:

Detection engineers who develop and tune
alert rules based on threat intelligence,
feedback from analysts and results of
"purple team" exercises.

Platform operators who setup and manage
the systems their analysts rely on.

**T**echnical **A**ccount **M**anagers
who helps customers stay happy/paying,
onboard appropriate detection sources,
provide useful documentation/enrichment...

![bg right:30%](images/41-face_statue_on_stone_with_moss.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Joel Rangsmo (CC BY-SA 4.0)" -->
...and in many cases, you'll also
find an **I**ncident **R**esponse team who
help customers deal with \~confirmed incidents.

(More about that in an upcoming course!)

![bg right:30%](images/41-face_statue_on_stone_with_moss.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Joel Rangsmo (CC BY-SA 4.0)" -->
Enough world building,
let's look at a mock incident!

![bg right:30%](images/41-face_statue_on_stone_with_moss.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
> 2026-12-09 03:22:12+01:00 -
>
> SSH: 6 failed attempts followed by
> successful login for user "ada"
> on host "db-2.int.example.com".

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
**What now?**

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
Why could this be an issue?

What kind of attack could this be?

Can you imagine a scenario where
this would be a false-positive?

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
Take a look at the alert description
and the log events it is based on.

Try to identify the **five W:s**.

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
## Source address ("Where")
- Where are the attempts coming from?
- The same or different IP addresses?
- An external or internal IP address?
- Reputation, "type", known bad actor?
- Internal documentation available?

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
## Username ("Who")
- Human or service account?
- Standard or customer-specific?
- Internal documentation available?

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
Is this a normal occurrence?

Have we something similar for the
username, source address/network
and target system?

Look at historic log events
and triggered alerts, if available.

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
What happened on the target system
after the successful login?

Any indicators of post-exploitation
activities such as enumeration,
privilege escalation and/or
lateral movement?

Benign or potentially suspicious?

Keep limited visibility in mind
and try to corroborate with
your other data sources,
such as flow logs.

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
Have your identified source addresses,
usernames or target systems been up
to anything else suspicious/benign?

Query available data sources for a
time span before and after.

The triggered alert is typically
just the beginning of your work.

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
The investigation process tends
to be quite iterative.

Found new source/destination address
or a potentially related alert?
Repeat previous steps.

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
Throughout your investigation,
make sure to keep notes -
it will be required for hand-over.

Document your queries and their results.

Build a timeline of activity.

Make it clear what is known and
what is speculation.

Describe "known unknowns" and
potential reasons that it
could be a false-positive.

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
How long do you keep investigating
before disregarding, escalating
or remediating the alert?

That highly depends on your
certainty, potential severity
and the backlog un-triaged alerts.

Can be a quite scary decision.

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
Is there anything you can do
right now to remediate or
limit the potential damage?

Wake up a customer contact,
block user accounts/source addresses,
isolate compromised systems from the
network, force MFA prompt...

Depends on your customer agreement,
SOAR/EDR tooling and confidence.

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Darkday (CC BY 2.0)" -->
Peewh - the investigation is done,
the threat has been remediated and
the customer has been notified.

Time to grab the next alert in the queue.

![bg right:30%](images/41-burnt_and_abandoned_computer.jpg)

---
<!-- _footer: "%ATTRIBUTION_PREFIX% Jan Helebrant (CC0 1.0)" -->
## Wrapping up

![bg right:30%](images/41-bear_sculpture.jpg)
