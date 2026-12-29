# TackBar Web

Public website for **TackBar**.

TackBar is an open-source project for sailors, coaches, crews and racing teams focused on collaborative post-sailing debriefing: bringing sailing sessions together to compare what happened on the water, discuss it, and learn from it. It began in dinghy sailing, but its purpose is not limited to one class.

**TackBar**

*Sail. Debrief. Learn.*

*We sail. We debate it over beers. We learn.*

---

## Main project

The TackBar application and product development live in the main repository:

**TackBar:**  
https://github.com/maxsail-project/tackbar

## Website

This repository contains the public marketing website for TackBar.

Domains:

- https://tackbar.eu — primary website (English), with the Spanish version at https://tackbar.eu/es/
- https://tackbar.es — redirects to the Spanish website

The application itself is served separately at:

- https://app.tackbar.eu

## What this repository contains

- public landing page
- English and Spanish content
- pilot participation information
- links to the main TackBar project
- basic privacy and contact information

This repository does **not** contain the TackBar application itself.

## Pilot

TackBar is currently in an experimental pilot phase.

The normal way to enter the pilot is to send a supported sailing activity from
your own email address to:

**share@tackbar.eu**

TackBar uses the sending email address to identify the sailor. If you are not
yet an active participant, TackBar may receive and process the activity while
your consent is pending and makes an automatic attempt to email you the pilot
and privacy information, with a personal link to confirm your decision. Sending
a track does not constitute consent, and the activity is not exposed through
shared TackBar Sessions until you explicitly confirm your participation.

For general help or questions, contact:

**maxsail.project@gmail.com**

Current pilot support covers Vakaros CSV/VKX and standard GPX tracks:

- `.csv`
- `.csv.gz`
- `.vkx`
- `.vkx.gz`
- `.vkx.zip`
- plain `.gpx` (uncompressed)

`.vkx.zip` is a ZIP container for a VKX track, alongside the gzip variant.

Available debrief evidence depends on the data in each track. No additional
formats or integrations are advertised.

For current TackBar capabilities and release status, see the
[latest release](https://github.com/maxsail-project/tackbar/releases/latest) and
the [changelog](https://github.com/maxsail-project/tackbar/blob/main/CHANGELOG.md).
Version numbers are intentionally not kept in this repository's documents or in
the site copy.

## Open source

TackBar is an open-source project.

The website code in this repository is released under the Mozilla Public License 2.0 (MPL-2.0).

Open-source refers to the project code. Personal sailing data, GPS tracks and participant information are not published as open data.

## Status

Early pilot / experimental.

---
