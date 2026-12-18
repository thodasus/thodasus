# Suryansh Gour

**OSINT · detection · security tooling**

> A lot of security lists are popularity contests. Mine tries not to be.

I build small tools for OSINT and detection work, and keep a curated index of security projects that are still worth running — 36 of them, each checked for licence, activity and whether it is actually maintained.

## Projects

### [cybersecurity-projects](https://github.com/thodasus/cybersecurity-projects)

A reviewed index of 36 security projects, grouped by OSINT, defence, forensics, research, privacy and datasets. Every row carries its licence, the date it was last checked, and the reason it earned a place.

### [repo-health](https://github.com/thodasus/repo-health)

A read-only CLI that audits a curated list for archived repositories, stale pushes, renames and missing licences. Zero dependencies, and it exits non-zero when something needs attention — so a scheduled run catches drift before a reader does.

### [ioc-kit](https://github.com/thodasus/ioc-kit)

Pulls indicators out of unstructured text — IPs, domains, URLs, emails, hashes and CVEs — for the first five minutes of incident triage. Refangs defanged input, deduplicates, and can defang the output so it is safe to paste into a ticket.

### [cti-feed-check](https://github.com/thodasus/cti-feed-check)

Audits threat-intelligence feed URLs for status, freshness and format, because a feed that is reachable but frozen looks healthy. Refuses loopback and private targets, so a borrowed feed list cannot be used to probe your own network.

### [eml-triage](https://github.com/thodasus/eml-triage)

Triages a saved `.eml` offline — SPF/DKIM/DMARC results, From/Reply-To mismatches, punycode and raw-IP links, dangerous attachments — so a suspicious email never has to be uploaded to a website to be understood.

### [domain-posture](https://github.com/thodasus/domain-posture)

Checks the DNS records that decide whether a domain can be spoofed — SPF, DMARC, MTA-STS, TLS-RPT — and grades the result, so "can someone send mail as us?" has a five-minute answer.

## How I pick

- **Maintained, not merely popular.** A brilliant tool last pushed three years ago is a museum piece.
- **Licensed.** Every entry declares its terms; if I can't tell you how it can be reused, it doesn't go on the list.
- **Runnable.** A tool you can actually run beats a list of links, which is why collections stay rare here.

## Focus

OSINT and investigations · detection and response · security research

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/suryansh-gour-913634433)

---

Working on OSINT tooling, detection content, or a small utility that deserves to exist? I'm glad to compare notes — open an issue on any project above.
