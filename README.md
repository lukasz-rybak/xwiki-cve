# XWiki PlantUML Macro

## CVE-2026-42140

The PlantUML macro accepts a caller-selected `server` URL and sends a rendering request to that address. Versions before 2.4.1 do not validate the destination against trusted domains, allowing server-side requests to internal services.

## References

- [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-42140)
- [Vendor advisory](https://github.com/xwiki-contrib/macro-plantuml/security/advisories/GHSA-42fc-7w97-8vrc)
