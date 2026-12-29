# AGENTS.md

## Purpose

This repository contains the public website for **TackBar**.

TackBar is an open-source project for sailors, coaches, crews and racing teams focused on collaborative post-sailing debriefing. It began in dinghy sailing, but its purpose is not limited to one class.

Main TackBar repository:

https://github.com/maxsail-project/tackbar

This repository contains only the public website. It does not contain the TackBar application.

---

## Development model

Development is AI-assisted, but remains human-controlled.

Codex may:

* inspect the repository;
* analyze existing code and documentation;
* propose implementation approaches;
* implement explicitly requested changes;
* review code;
* identify defects, regressions, accessibility issues, security concerns, and maintainability problems;
* add focused tests or validation when appropriate.

Codex must not independently expand product scope or introduce architectural changes that were not requested.

Prefer:

* small focused increments;
* simple implementations;
* readable code;
* minimal dependencies;
* review-first changes;
* preservation of existing behavior;
* no unrelated refactors.

---

## Source of truth

Before implementing any change:

1. Read this `AGENTS.md`.
2. Read `README.md`.
3. Read any documentation directly relevant to the requested change.
4. Inspect the existing implementation before proposing modifications.
5. Reconcile the requested task with existing documented decisions.

If the requested change conflicts with repository documentation or an existing product decision, identify the conflict before implementing it.

Do not invent product behavior, supported formats, integrations, privacy claims, domains, or functionality.

---

## Website scope

The website is the public presentation layer for TackBar.

Its purpose is to communicate:

* what TackBar is;
* why it exists;
* the TackBar philosophy;
* the current pilot;
* how interested sailors can participate;
* links to the open-source project.

The actual TackBar application is separate.

Current domain model:

* `tackbar.eu` — primary public website;
* `tackbar.eu/es` — Spanish version;
* `tackbar.es` — redirects to the Spanish website;
* `app.tackbar.eu` — hosts the TackBar application, including the public demo session and the Demo Sailor links used by the website.

Do not change this domain model unless explicitly requested.

---

## Product messaging

Current primary brand messaging:

**TackBar**

**Sail. Debrief. Learn.**

*We sail. We debate it over beers. We learn.*

The beer reference expresses part of the cultural origin and personality of TackBar. It must not imply that alcohol consumption is required or central to participation.

The broader product idea is:

**Sail → Compare → Discuss → Learn**

TackBar should be presented primarily as a tool that helps sailors turn sailing sessions and post-sailing conversations into learning.

Avoid presenting TackBar merely as:

* a GPS tracker;
* a file viewer;
* a CSV uploader;
* a performance dashboard.

Do not exaggerate capabilities that are not currently implemented.

---

## Pilot

TackBar is currently in an experimental pilot phase.

The normal pilot entry point is sending a supported sailing activity to:

`share@tackbar.eu`

TackBar uses the sailor's own sending email address to identify them. If the
sailor is not yet an active participant, TackBar may receive and process the
activity while consent is pending. TackBar makes an automatic consent-request
attempt by email with the pilot and privacy information (per the TackBar
`docs/current/access-and-consent.md` specification), and the sailor decides on
a personal `/consent/<token>` page. The activity must not be exposed through
shared TackBar Sessions until the sailor explicitly confirms participation.

Sending a track does not constitute consent. Consent links are personal
credentials: never publish them. Do not promise that the email always arrives;
describe it as an attempt. The approved public demo links are the only
tokenised links the website may publish.

General help and contact address:

`hello@tackbar.eu`

Current supported pilot data formats are Vakaros CSV/VKX and standard GPX tracks:

* `.csv`
* `.csv.gz`
* `.vkx`
* `.vkx.gz`
* `.vkx.zip`
* plain `.gpx` (uncompressed)

`.vkx.zip` is a ZIP container for a VKX track, alongside the gzip variant.

Both are delivered in published TackBar releases. Available debrief evidence
depends on the data in each track; do not imply that telemetry is equivalent
across formats.

Do not hard-code TackBar version numbers, release status or deployment status
in website copy or in this repository's documents. Link to TackBar Releases and
the changelog instead:

* https://github.com/maxsail-project/tackbar/releases/latest
* https://github.com/maxsail-project/tackbar/blob/main/CHANGELOG.md

Supported-capability claims (for example, new Viewer features) require explicit
product-owner approval before they are published on the site.

Do not advertise additional formats, devices, integrations, or automatic ingestion mechanisms unless they have been explicitly confirmed for the pilot.

In particular, future integrations must not be presented as currently available.

Sending a track and giving participation consent are separate actions.

---

## Privacy

TackBar is open-source, but participant data is not open data.

Never imply that:

* personal information;
* GPS tracks;
* sailing-session data;
* participant information

will be published in the public repository.

For the pilot:

* participation is voluntary;
* infrastructure and data processing are intended to remain within the EU/EEA;
* pilot data retention is currently defined as a maximum of six months after the pilot ends;
* formal participation/privacy conditions are provided separately.

Do not introduce analytics, advertising trackers, cookies requiring consent, third-party tracking scripts, contact forms, or new personal-data collection mechanisms without an explicit decision.

---

## Technical principles

Keep the public website deliberately simple.

Default implementation:

* static HTML;
* CSS;
* minimal or no JavaScript;
* no application framework;
* no backend;
* no database;
* no CMS.

Do not introduce React, Next.js, Astro, Vue, Tailwind, Bootstrap, npm dependencies, build systems, or other frameworks/libraries unless explicitly requested.

Prefer web platform capabilities over dependencies.

The site must work when served as static files.

### Stylesheet cache version

The version token in every `assets/styles.css?v=<token>` reference is the first
12 hexadecimal characters of the stylesheet's Git blob hash. Calculate it
before committing with `git hash-object --path=assets/styles.css assets/styles.css`.
The token is independent of TackBar application versions.

Every change to `assets/styles.css` must update the token in all four referencing
HTML pages within the same commit. Validation must check that every stylesheet
reference uses the same token and that it matches the current stylesheet blob.

---

## Structure

Prefer a simple structure similar to:

```text
/
├── index.html
├── es/
│   └── index.html
├── assets/
│   ├── images/
│   └── styles.css
├── README.md
├── AGENTS.md
└── LICENSE
```

Modify this structure only when there is a clear reason.

---

## Language

English is the primary language of the website.

Spanish content lives under `/es`.

English and Spanish pages should remain semantically equivalent, although wording may be adapted naturally rather than translated literally.

Do not silently update only one language when the change materially affects both versions.

---

## Visual design

The site should feel:

* nautical;
* modern;
* clean;
* simple;
* human;
* slightly informal;
* rooted in dinghy sailing and welcoming to sailors across classes rather than generic SaaS.

Prefer:

* strong sailing imagery;
* real TackBar product screenshots;
* generous whitespace;
* strong typography;
* a small number of clear messages.

Avoid generic startup clichés, excessive cards, gradients, visual noise, fake testimonials, fake statistics, pricing sections, or unsubstantiated marketing claims.

Use only images or assets that are provided, owned, licensed, generated for the project, or otherwise explicitly approved.

---

## UX and quality

Changes must preserve or improve:

* mobile usability;
* tablet usability;
* desktop usability;
* semantic HTML;
* keyboard navigation;
* accessible contrast;
* useful alternative text;
* performance;
* clear navigation between English and Spanish.

Avoid unnecessary JavaScript.

Avoid layout shifts and unnecessarily large assets.

---

## Links and external services

External links should be explicit and trustworthy.

The main TackBar project should link to:

https://github.com/maxsail-project/tackbar

Do not invent URLs for services that do not yet exist.

`app.tackbar.eu` is publicly available. The website may link to the public demo session and the Demo Sailor links. Do not link to other application URLs, and never link to or publish capability links (tokens) other than the approved demo links.

---

## Git autonomy for low-risk changes

Git remains human-controlled by default, but Codex may stage, commit and push
low-risk changes when the task explicitly authorizes autonomous publication.

Low-risk changes may include:

* copy and wording corrections;
* small CSS/layout refinements;
* accessibility fixes with no product-behavior change;
* broken or corrected links;
* equivalent English/Spanish editorial updates;
* other narrowly scoped presentation fixes.

For these changes Codex may:

1. inspect and implement the requested change;
2. validate it;
3. review the diff;
4. stage only the exact files changed for the task;
5. create one focused commit;
6. push to the explicitly authorized branch.

Codex must never use:

git add .
git add -A
git add --all

Autonomous commit/push is NOT allowed for changes involving:

* product behavior or scope;
* architecture;
* dependencies or build systems;
* security or authentication;
* privacy, consent or personal-data handling;
* deployment infrastructure;
* DNS, Caddy or server configuration;
* application/backend behavior;
* integrations or ingestion;
* supported capability claims;
* changes whose risk classification is unclear.

When uncertain, default to human review and do not commit or push.

---

## Change discipline

For every implementation task:

1. Inspect the current state.
2. State the intended focused change.
3. Implement only that scope.
4. Validate the result.
5. Review the diff for unrelated modifications.
6. Report exactly what changed.

Do not perform opportunistic refactors.

Do not alter marketing copy, product terminology, privacy wording, or supported capability claims merely for stylistic preference.

When unsure whether a change affects product meaning, preserve the existing wording and report the concern instead.

---

## Current status

TackBar Web is in its initial public-site / pilot phase.

The priority is not feature richness.

The priority is a small, credible, fast and maintainable public presence for TackBar.
