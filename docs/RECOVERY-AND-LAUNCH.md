# Recovery and launch — v0.1
Status: source recovery blocked; planning complete.

## Recovery evidence
Earlier deployment report identifies V6.1 (2026-12-06), a static release archive named kizinka-v61-release.zip (reported 72 files, 12 videos). Neither archive nor its checksum is currently available for verification. A V3 HTML preview exists in the conversation library; it is a design reference, not the current release and not a verified working booking implementation.
Recover the original archive from the previous chat/downloads, or have an authorized server operator export a read-only copy of the deployed dist. Prefer the original editable sources if available; distinguish distribution files from source code. Do not modify the existing deployment, proxy, database, containers or other sites. Store server paths/credentials in private operational records only.

## P0 / release gates
1. REC-01: obtain original archive, record SHA-256, inspect safe extraction, file inventory, licenses, dependencies and secrets. Verify whether registration/notification code is present. If not, recover its separate implementation; do not label a reconstructed version as V6.1.
2. REC-02: before import, verify repository visibility and strip sensitive files, real customer data and credentials. Import clean baseline in a dedicated branch and document provenance.
3. SOCHI-01: replace Kizinka-specific content with approved Sochi brief, including three separate hikes and optional arboretum. Remove cabins and stale SEO metadata. Use rights-cleared images only.
4. SOCHI-02: simplify registration to one tariff; define price boundary explicitly in Moscow time; enforce accepted price server-side if existing system supports it. If acceptance cannot be verified, use inquiry-only flow with truthful status and organizer confirmation. Preserve notifications only after verified end-to-end.
5. QA-01: mobile and desktop regression; no obsolete Kizinka text; link/media integrity; pricing boundary tests; input validation, double-submit protection, consent and verified test notification using synthetic data. No real contact records in repository.
6. REL-01: confirm commercial conditions and route availability, approve preview, verify backup and rollback, publish to an explicitly approved domain only. Smoke test HTTPS and inquiry flow; verify neighboring sites unaffected.

## Out of scope
New CRM, payment automation, new framework, general tour management dashboard, automated campaigns. No production changes during recovery or draft stage.
