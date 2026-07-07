# Web Quality Audit

A Cursor Agent Skill that audits a site or codebase for **Performance**, **Accessibility**, **SEO**, and **Best Practices** — based on Google Lighthouse's categories (150+ checks).

## Structure

```
skills/web-quality-audit/
├── SKILL.md            # Skill definition Cursor reads (methodology, categories, output format)
├── .skill-meta.json     # Auto-managed metadata, do not edit
└── scripts/
    └── analyze.sh       # Static HTML checker (doctype, viewport, lang, alt text, title, HTTPS)
```

## How it works

1. Analyze the target (code or live site) across all four categories.
2. Categorize each finding by severity: **Critical** (fix now) → **High** (fix before launch) → **Medium** (fix this sprint) → **Low** (fix when convenient).
3. Give specific, actionable fixes with code examples.
4. Report using a consistent format: issues per severity, a summary by category, and a recommended priority order.

## Category weights

| Category | Share | Focus |
|---|---|---|
| Performance | 40% | Core Web Vitals (LCP < 2.5s, INP < 200ms, CLS < 0.1), image/JS/CSS optimization, caching |
| Accessibility | 30% | WCAG — alt text, contrast, keyboard nav, labels, ARIA |
| SEO | 15% | Crawlability, sitemap/robots.txt, titles/descriptions, structured data |
| Best Practices | 15% | HTTPS/CSP, no deprecated APIs, no intrusive UX patterns |

## `analyze.sh`

```bash
./scripts/analyze.sh <file_or_directory>
```

Scans HTML for missing doctype, viewport, `lang`, `alt` text, `<title>`, and non-HTTPS links; prints a JSON report (`issues`, `warnings`, counts). It's a fast first pass, not a replacement for the agent's own analysis.

## Usage

Reference the skill in Cursor chat (e.g. `@skills/web-quality-audit/SKILL.md`) or just ask for a full audit ("audit my site"). For a single-area review only (e.g. just SEO or just accessibility), use a focused sibling skill instead.


