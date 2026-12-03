# XWiki PlantUML Macro

## CVE-2026-42140

The PlantUML macro accepts a caller-selected `server` URL and sends a rendering request to that address. Versions before 2.4.1 do not validate the destination against trusted domains, allowing server-side requests to internal services.

## PoC

Run [poc.py](poc.py) on the host of an authorized local XWiki lab:

```sh
python3 poc.py --callback-host 172.19.0.1
```

Use the Docker bridge address that the XWiki container can reach as `--callback-host`. The script prints a `{{plantuml}}` block. Save that block in a page as an EDIT-only user, then view the page. A `GET` request logged by the script confirms the server-side fetch. The path should start with `/svg/` and contain the encoded diagram. PlantUML Macro 2.4.1 should reject an untrusted callback host.

The local XWiki research tree contains a separate file-read PoC for version 2.4.1. It is a different issue and is not included here. This SSRF PoC was built from the published advisory and source path; a vulnerable 2.4.0 lab was not available for a positive retest during publication.

## References

- [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-42140)
- [Vendor advisory](https://github.com/xwiki-contrib/macro-plantuml/security/advisories/GHSA-42fc-7w97-8vrc)
