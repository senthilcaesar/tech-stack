# Adoption score research: tech-stack directory

You are researching how widely each technology below is used across the software industry today,
and computing an adoption score from 0 to 100 for each one. Research only: do not edit any files.
Today's date is {{DATE}}.

The score measures breadth of real-world use. It does not measure quality, momentum on social
media or how promising a tool is.

## Entries

{{ENTRIES}}
<!-- one per line: id | name | link | current score | category -->

## Step 1: Classify each entry

Give each entry one type. The type decides which metrics count.

- **package**: an open-source library or CLI distributed through npm, PyPI, NuGet, Homebrew or crates.io
- **platform**: a language runtime, database or framework covered by developer surveys
- **service**: a commercial SaaS product or API (for example ngrok, Snyk, SerpApi)
- **product**: a vendor product or feature with no package of its own (for example Microsoft Foundry IQ)
- **technique**: a generic practice with no single package (for example REST APIs, Base64 encoding)

## Step 2: Gather the metrics

Collect every metric that applies. Give each figure its date and its source URL. Prefer primary
sources, such as the registry's own API, the survey's own results page or the vendor's own
announcement. Mark anything from a secondary write-up as SECONDARY.

| Metric | Source | Applies to |
|---|---|---|
| Survey share: % of all respondents using it | Stack Overflow Developer Survey (latest year); State of JS, CSS or React | platform, package |
| npm downloads per week | https://api.npmjs.org/downloads/point/last-week/{pkg} | package |
| PyPI downloads per month | https://pypistats.org/api/packages/{pkg}/recent (last_month) | package |
| NuGet total downloads | nuget.org package page | package |
| Homebrew installs, last 365 days | https://formulae.brew.sh/api/formula/{name}.json or /cask/{name}.json | package (CLI and apps) |
| Database rank and score | DB-Engines | platform (databases) |
| GitHub stars, repo creation date | https://api.github.com/repos/{owner}/{repo} | package, platform |
| Release status and dates | Vendor announcements: preview, GA, 1.0 | product, service, package |
| Customer or account counts | Vendor or analyst figures, marked VENDOR | service, product |
| Analyst position | Gartner Magic Quadrant, Forrester Wave | service |

Also record:
- **Age**: months since the first public release.
- **Trend**: compare the figure a year ago with today. Mark it rising faster than its ecosystem,
  flat, or losing share.
- **Transitive share**: whether most downloads come from another package depending on it (for
  example xlrd through pandas). Estimate high, medium or low.
- **Category rank**: its position in its category by the same metric (#1, top 3, or other), and
  name the competitors you compared it against.

## Step 3: Compute the reach score

Convert each available metric into a sub-score with the anchor tables below. Interpolate on a
log scale between anchors. Below the lowest anchor, subtract 4 points per tenfold drop. Above
the highest, use the top value.

**Survey share** (% of all respondents):
2% → 80 · 5% → 84 · 10% → 88 · 20% → 92 · 35% → 95 · 50% → 98

**npm downloads per week:**
10k → 62 · 100k → 70 · 1M → 78 · 10M → 85 · 100M → 91 · 300M → 95

**PyPI downloads per month:**
10k → 58 · 100k → 66 · 1M → 74 · 10M → 82 · 100M → 89 · 300M → 93

**Homebrew installs per year:**
10k → 62 · 100k → 72 · 400k → 80

Combine the sub-scores into the reach score:
- Survey and downloads both available: reach = 0.6 × survey + 0.4 × best download sub-score.
- Only downloads available: reach = the best download sub-score. If one tool ships on both npm
  and PyPI, use the higher of the two.
- No survey or download data (service, product): use the status table instead, and choose a
  value within the range from the evidence.

| Status | Range |
|---|---|
| GA for 3+ years, analyst leader or large published customer base | 85–92 |
| GA for 1–3 years, published customers or accounts | 76–84 |
| GA for under 1 year | 64–74 |
| Preview, early access or beta | 52–62 |

- **technique**: estimate the reach directly from how many stacks use it, and explain in one
  sentence. Do not exceed 97.

## Step 4: Apply adjustments

Add these to the reach score. Clamp the total adjustment to ±8.

| Condition | Adjustment |
|---|---|
| #1 in its category by usage | +3 |
| Top 3 in its category | +1 |
| Rising clearly faster than its ecosystem | +2 |
| Losing share: survey share down, or growth well behind peers | −3 |
| Transitive share is high | −4 |
| Transitive share is medium | −2 |
| Serves only one host product (for example a plugin for one tool) | −4 |
| GitHub stars | Tie-break only: ±1 at most, never more |

## Step 5: Apply caps

After the adjustments, apply the lowest cap that fits:

| Condition | Maximum score |
|---|---|
| Under 12 months since the first public release | 64 |
| 12–24 months since release | 74 |
| Still in preview, beta or early access | 64 |
| GA less than 6 months ago | 70 |
| Legacy or in maintenance mode, still in use but replaced | 77 |

Round to a whole number and clamp to the range 40–99.

## Step 6: Sanity-check the whole list

Sort every entry by its final score and check:
1. Within each category, is the order the one a practitioner would expect? If not, find the
   metric that causes it and recheck that figure.
2. Does any tool score higher than the mainstream tools it depends on or competes with?
3. Did stars, launch buzz or vendor claims lift any score? Remove that effect.
Change a number only by fixing the evidence or the step that was misapplied. Never adjust a
score to make it feel right.

## Output

1. A table:
   `id | type | current | proposed | change | reach | adjustments | cap | key evidence (figures with dates) | sources`
2. A list of entries where the evidence was thin, conflicting, VENDOR-only or SECONDARY,
   saying which way the score would move if that evidence is wrong.
3. Ecosystem-wide caveats. For example, if npm or PyPI downloads have jumped across every
   package (AI agents and build systems re-installing them), say so and say how you handled it.
