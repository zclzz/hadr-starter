# HADR Monitor

A monitoring agent for humanitarian assistance and disaster response (HADR).

This repository is a **starter, not a solution**. It hands you the feeds, the
scaffolding and the conventions; the agent that ties them together is what you
build over three days. How the agent works is deliberately left unspecified —
that gap is the course.

## The end state

By Wednesday afternoon this repository contains an agent that:

- watches live disaster feeds — GDACS, USGS and ReliefWeb (see `feeds/`)
- filters out the noise and assesses what remains: what happened, where, how
  bad, who is affected
- publishes a morning situation report to `dashboard.html` at 08:30 Singapore
  time
- runs on a schedule, unattended, and stays quiet when nothing has changed

How it does any of that is not specified anywhere in this repository. That is
the course.

## The three days

1. **Plan** — interrogate the feeds, write the PRD, cut it into vertical slices
2. **Autonomy** — build the first slice, write a skill, wire up the 08:30
   routine, launch the overnight loop
3. **Trust** — review code you didn't write, harden the pipeline, demo

## Repository map

```
.
├── CLAUDE.md                     # Project conventions the agent must follow — fill this in first
├── README.md                     # This file
├── implementation-notes.md       # Running log: decisions, open questions, deviations
├── dashboard.html                # The product — committed (created during the course)
│
├── feeds/                        # Documented disaster data sources
│   ├── gdacs.md                  #   GDACS multi-hazard alerts (EU/UN)
│   ├── usgs.md                   #   USGS real-time earthquakes
│   └── reliefweb.md              #   ReliefWeb curated humanitarian disasters (UN OCHA)
│
├── skills/                       # Reusable Claude skills you author on Day 2 (one folder each)
├── scripts/                      # Deterministic checks — anything that must be repeatable
│
├── docs/
│   └── solutions/                # One learning per file; grepped before debugging
│       ├── README.md
│       └── 2026-07-06-example-follow-redirects.md
│
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── slice.md              # Template for a vertical slice
    │   └── skill.md              # Template for filing against a neighbour's skill
    └── workflows/
        ├── claude.yml            # @claude responds to issues / PR comments
        ├── claude-code-review.yml# Automated /code-review on every PR
        └── sitrep.yml.disabled   # Morning routine — enable once its two steps exist
```

## The feeds

Three sources, three different shapes and update rhythms. Each file in `feeds/`
carries a verified endpoint, a truncated example response, and a set of **open
questions** you are expected to answer before you rely on the feed.

| Feed          | Source            | Content                                              | Primary endpoint |
|---------------|-------------------|------------------------------------------------------|------------------|
| **GDACS**     | EU / UN           | Multi-hazard alerts (EQ, cyclone, flood, volcano, …) with colour-coded levels | `https://www.gdacs.org/gdacsapi/api/events/geteventlist/EVENTS4APP` |
| **USGS**      | US Geological Survey | Real-time earthquakes, GeoJSON, regenerated each minute | `https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson` |
| **ReliefWeb** | UN OCHA           | Curated humanitarian disasters — slower, human-filtered | `https://api.reliefweb.int/v2/disasters?appname=<approved>&preset=latest` |

Watch for the traps the feed docs call out:

- **De-duplication** — the same physical earthquake can arrive from GDACS, USGS
  *and* ReliefWeb under different identifiers. Deciding what makes two records
  "the same event" is your problem to solve.
- **Revisions** — USGS events start `automatic` and get revised (magnitude,
  location, occasionally deleted). What happens to a report already published?
- **ReliefWeb access** — since 1 Nov 2025 the API needs a **pre-approved**
  `appname` (requested by form, confirmed by email). The RSS feed
  (`https://reliefweb.int/disasters/rss.xml`) needs no approval — build against
  it while you wait.

## Artefacts expected by the end

| Artefact                   | What it is |
|----------------------------|------------|
| `prd.html`                 | Product requirements — what the agent must do |
| `system-view.html`         | How the pieces fit together |
| `implementation-notes.md`  | Decisions, open questions and deviations, kept as you go |
| `dashboard.html`           | The product: the published situation report |
| `goal.md`                  | The north star for the agent |
| at least one skill         | A reusable capability under `skills/` |

## The morning routine

`.github/workflows/sitrep.yml.disabled` is the skeleton for the 08:30 report.
The shape is the lesson, and it is intentionally two-step:

1. a **deterministic script** (`scripts/`) decides whether anything changed —
   and it never calls a model;
2. a **headless model call** (`claude -p`) runs *only if* something did, and
   republishes `dashboard.html`.

The model never decides whether to wake up. Rename the file to `sitrep.yml`
only once both steps exist — a scheduled workflow that does nothing still costs
minutes and trust.

## Conventions

These live in the repo so both you and the agent follow them:

- **`CLAUDE.md`** — fill in at least three conventions (language & tooling, test
  command, coding conventions, deviations policy) *before your first prompt*. An
  empty conventions file is also a decision, just not one you made.
- **`implementation-notes.md`** — one entry per working block. Anything that
  departs from the PRD or `CLAUDE.md` is recorded here with its reason. An
  undocumented deviation is a bug.
- **`docs/solutions/`** — when something costs you more than ten minutes, the
  fix goes here (`YYYY-MM-DD-short-slug.md`, YAML frontmatter, terse
  symptom / cause / fix) so no future session pays for it twice.
- **`scripts/`** — anything that must give the same answer twice does not belong
  in a prompt.
- **`skills/`** — one folder per skill: a `SKILL.md`, its assets, and a note on
  which model each step should use.

## GitHub automation

Two workflows are live once you install the GitHub app:

- **`claude.yml`** — mention `@claude` in an issue or PR comment and it responds.
- **`claude-code-review.yml`** — runs `/code-review` automatically on every pull
  request (opened, updated, reopened, or marked ready).

Both authenticate with the `CLAUDE_CODE_OAUTH_TOKEN` repository secret, set up
by `/install-github-app`.

## Day 1 setup

1. Sign in to Claude Code with your Team seat
2. Create your own repository from this template, then clone it
3. Run `/install-github-app` so @claude reviews your pull requests from Day 2
4. Install OpenCode and sign in with your Go key

Then fill in `CLAUDE.md` before your first prompt.
