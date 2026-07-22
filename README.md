# Website Quality Auditor

A reusable Codex skill for auditing AI-built websites. It combines standardized Google Lighthouse measurement, SEO/HTML checks, local repository evidence, public-site inspection, and intent-aware copy review. Reports explain what is wrong, why it matters, what to change, and how to verify the repair.

## Supported modes

| Mode | Requires intent | Lighthouse | Main output |
|---|---:|---:|---|
| Technical | No | Yes | Performance, accessibility, SEO/best-practices, mobile/rendering, crawl/index, metadata, links, semantics, observable headers |
| Copy | Yes | No | Purpose, audience, value proposition, headings, offer, CTAs, trust, clarity, intent/keyword alignment, consistency |
| Combined | Yes | Yes | One synthesized priority plan joining technical and messaging effects |

Inputs are either an existing local repository path or a public website URL. Private remote repositories are not read or cloned. Outputs are Markdown or a self-contained local HTML file; PDF is intentionally unsupported.

## Installation

The skill requires Node.js 22.19 or newer (the minimum declared by Lighthouse 13.4.1). Technical and combined audits also require Chrome/Chromium and the pinned Lighthouse package.

From the skill directory:

```powershell
Set-Location .\website-quality-auditor
npm install
npm run check:tools -- --lighthouse
```

If Chrome is not discovered:

```powershell
$env:CHROME_PATH = 'C:\Program Files\Google\Chrome\Application\chrome.exe'
npm run check:tools -- --lighthouse
```

To install the skill for personal Codex discovery, copy `website-quality-auditor` into the configured Codex skills directory:

```powershell
$skillsRoot = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME 'skills' } else { Join-Path $env:USERPROFILE '.codex\skills' }
Copy-Item -Recurse -Force .\website-quality-auditor $skillsRoot\website-quality-auditor
```

Package installation, Chrome launch, a local preview server, and outbound target access can be blocked by a sandbox. Grant the narrowly required approval or run the documented command in an unrestricted terminal. The skill never substitutes estimated Lighthouse scores when a dependency is unavailable.

## Normal Codex usage

Invoke the skill in natural language:

```text
Use $website-quality-auditor to audit my local site at C:\work\acme-site.
```

```text
Use $website-quality-auditor to review the copy at https://www.example.com and compare it with my business intent.
```

```text
Use $website-quality-auditor to run a combined audit and produce a local HTML report.
```

Codex asks for mode, input type/location, and output format before analysis. Copy and combined modes then require:

- website purpose;
- primary audience;
- primary visitor problem;
- desired visitor action;
- primary product or service;
- key differentiator;
- geographic or industry focus;
- priority pages;
- target keywords, if known;
- preferred brand tone.

Codex discovers routes or sitemap URLs, proposes up to five representative pages, and asks for approval unless page selection was explicitly delegated.

## CLI usage

The scripts are useful for testing, reproduction, and advanced users. Intake and page approval still happen before running them.

Propose local pages:

```powershell
node scripts/audit.mjs --propose-pages --input-type local --input C:\work\acme-site
```

Run a local technical audit after the site is served:

```powershell
node scripts/audit.mjs `
  --mode technical `
  --input-type local `
  --input C:\work\acme-site `
  --pages /,/services,/contact `
  --base-url http://127.0.0.1:4173 `
  --format markdown `
  --output audit-results\acme-technical
```

Run a public copy audit:

```powershell
node scripts/audit.mjs `
  --mode copy `
  --input-type public-url `
  --input https://www.example.com `
  --pages https://www.example.com/ `
  --intent intent.json `
  --format html `
  --output audit-results\example-copy
```

Run a public combined audit with an approved default page sample:

```powershell
node scripts/audit.mjs `
  --mode combined `
  --input-type public-url `
  --input https://www.example.com `
  --approve-default-pages `
  --intent intent.json `
  --format html `
  --output audit-results\example-combined
```

`--allow-partial` is an explicit opt-in for a report that omits a failed required measurement. Every omission is recorded in limitations. Without it, technical/combined audits fail when Lighthouse cannot run.

### Intent JSON

```json
{
  "websitePurpose": "Help fictional neighbourhood shops create accessible online catalogues",
  "primaryAudience": "Independent shop owners",
  "primaryVisitorProblem": "They need a simple online catalogue without a complex ecommerce migration",
  "desiredVisitorAction": "Book an introductory call",
  "primaryProductOrService": "Catalogue website setup",
  "keyDifferentiator": "Plain-language setup and accessibility review included",
  "geographicOrIndustryFocus": "Independent retail businesses in fictional Northport",
  "priorityPages": ["/", "/services", "/contact"],
  "targetKeywords": ["catalogue website for independent shops"],
  "preferredBrandTone": "Clear, practical, and reassuring"
}
```

## Lighthouse baseline

Comparable runs use the versioned settings in `config/lighthouse-baseline.json` and `config/lighthouse.config.cjs`:

| Setting | Baseline |
|---|---|
| Lighthouse | 13.4.1 |
| Chrome | 150.0.7871.129 comparison baseline; exact runtime is recorded |
| Profile | Mobile, 412 × 823 CSS px, DPR 1.75 |
| CPU | 4× slowdown |
| Network | Simulated; 150 ms RTT/request latency, 1638.4 Kbps down, 750 Kbps up |
| Cache | Cold; storage reset before each run |
| Runs | Three per page |
| Categories | Performance, accessibility, best practices, SEO |
| Aggregation | Median category score, audit score, and numeric metric |

The standard improves comparability; performance remains variable. Lighthouse lab data does not replace CrUX/RUM field data. TBT is not reported as field INP.

## Output layout

```text
audit-results/
  raw/
    audit-config.json
    audit-data.json
    example-homepage-run-01.json
    example-homepage-run-02.json
    example-homepage-run-03.json
    example-homepage-median.json
  reports/
    audit.md or audit.html
```

The audit records date, target, local Git commit when available, build mode, runtime versions, throttling, selected pages, run count, raw paths, report version, SEO knowledge date, limitations, and tool availability. A later report can be compared without discarding raw evidence.

## SEO knowledge updates

The current knowledge version is `2026.07.22`, verified `2026-07-22` against 23 authoritative sources. The default stale warning is 90 days; the critical threshold is 180 days.

Ask Codex:

```text
Use $website-quality-auditor to refresh SEO knowledge.
```

Codex reads the current knowledge, reviews official sources, creates a review manifest, dry-runs the updater, inspects the diff, and then applies verified changes. The updater:

- refuses a timestamp-only manifest;
- requires sources actually reviewed;
- updates only named sections;
- preserves previous files and a diff under `knowledge/seo/history/`;
- records reviewed sources and unverifiable advice;
- appends a changelog entry.

A verified no-change review may advance `lastVerified`, but only after sources were actually opened and compared.

## Architecture

```text
SKILL.md                    mode router and safety contract
workflows/                  intake, discovery, mode-specific execution, reporting, SEO refresh
knowledge/seo/              versioned source-backed practices, metadata, sources, changelog
knowledge/technical/        technical-only references
knowledge/copy/             copy-only references
config/                     audit defaults, Lighthouse baseline, severity, staleness, tools
schemas/                    audit, intent, finding, Lighthouse, report, SEO metadata contracts
scripts/lib/                deterministic inspectors, analyzers, synthesis, reports, orchestration
scripts/*.mjs               command-line entry points
templates/                  Markdown/HTML report conventions
tests/                      unit/integration tests and fictional fixtures
examples/                   local-repository and public-URL demonstrations
```

The mode router prevents copy-only audits from loading Lighthouse/technical knowledge and prevents technical-only audits from collecting intent or loading copy guidance.

## Validation and tests

```powershell
npm test
npm run validate
```

Validate one generated audit:

```powershell
node scripts/validate-findings.mjs --input audit-results\raw\audit-data.json --output-root audit-results
```

Tests cover the intake rules, mode isolation, both input types, route/sitemap discovery, Lighthouse command/config/medians and measurement classes, HTML/metadata/headings/CTA/copy comparison, priority and combined synthesis, both report formats, SEO staleness/update records, prompt-injection resistance, and sensitive-data redaction.

## Known limitations

- Public HTML cannot prove the source file, framework component, CMS plugin, or code-level root cause.
- Automated accessibility tools cannot establish WCAG conformance.
- Lighthouse is lab data and varies by machine, server, network, third parties, and page state.
- Indexing, query performance, and conversion impact need Search Console, analytics, server logs, or field data.
- Regex-based source/HTML discovery is deliberately dependency-light and can miss highly dynamic or custom framework patterns.
- Authentication, consent flows, personalization, locale adaptation, and interaction-only content need a configured browser session, often Playwright/Playwright MCP.
- The skill audits and recommends; it changes website files only after a separate explicit implementation request.

## Extension points

- framework-specific route/metadata adapters;
- Playwright MCP flows for authenticated and interactive states;
- richer Axe/manual accessibility worksheets;
- Search Console, CrUX, analytics, and server-log importers;
- schema feature validators;
- configurable page-role sampling for ecommerce, editorial, SaaS, and local-business sites;
- before/after trend dashboards using retained raw results.
