# best-practices

Modern web development best practices skill, based on Lighthouse audits. Covers security, browser compatibility, and code quality patterns.

**Version:** 1.0 | **License:** MIT | **Author:** Angelica Farias

---

## When to use

Trigger this skill when asking for:

- "apply best practices"
- "security audit"
- "modernize code"
- "code quality review"
- "check for vulnerabilities"

> **Note:** this skill does **not** cover accessibility, SEO, performance (Core Web Vitals), or comprehensive multi-area audits — use the dedicated skills for those.

---

## Areas covered

| Area | What it checks |
|---|---|
| **Security** | HTTPS, CSP, security headers, vulnerable dependencies, input sanitization, secure cookies |
| **Compatibility** | Doctype, charset, viewport, feature detection, polyfills, deprecated APIs, passive listeners |
| **Errors & Console** | Log removal, error handling, Error Boundaries (React), global error handlers |
| **Source Maps** | Unintended source code exposure in production |
| **Performance** | Blocking scripts, event delegation, memory management |
| **HTML Quality** | Valid HTML, semantic markup, image aspect ratios |
| **Privacy** | In-context permission requests, Permissions-Policy |

---

## Recommended tools

| Tool | Purpose |
|---|---|
| `npm audit` | Dependency vulnerability scanning |
| [SecurityHeaders.com](https://securityheaders.com) | HTTP header analysis |
| [W3C Validator](https://validator.w3.org) | HTML validation |
| Lighthouse | General best practices audit |
| [Observatory (Mozilla)](https://observatory.mozilla.org) | Security scan |

---

## References

- [MDN Web Security](https://developer.mozilla.org/en-US/docs/Web/Security)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
