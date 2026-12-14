# Recovery audit — V6.1
Status: archive integrity PASS; full import pending private repository and media transfer.

## Verified uploaded artifact
Filename: kizinka-v61-release(1).zip
Size: 98,423,560 bytes
SHA-256: 7dc69146e2388bc49be97eb32d48ca9cc94d77cc2f03d1cee07fc6191284a5e0
72 entries, 12 MP4 videos. ZIP CRC checks pass; no duplicate names, absolute/traversal paths or symlinks. All local HTML src/href/poster references resolved in archive (static check). This identifies the uploaded archive, not a comparison with an independently authenticated production checksum.

## Architecture
Static distribution: index.html (inline CSS and JS), house gallery CSS/JS, favicon, robots.txt, sitemap.xml, images and videos. No build manifest, backend, database or API code. Current source is editable HTML; original build sources, if any, are not present.

## Critical finding
Booking dialog generates a message based on cabin, adult/child count and opens Telegram with prefilled text; MAX flow copies text and contact number. Organizer manually confirms availability, booking and payment. No HTML form submission, fetch, server-side storage, automatic delivery or webhooks in index.html. Existing inquiry UX is sufficient for a minimal launch if organizer confirms contact channel. Do not claim automatic registration or notifications. No API credentials detected by initial keyword scan of index.html; not a comprehensive media/privacy review.

## Adaptation scope
Preserve visual theme, typography, author/program sections where applicable, accessible modal, copy fallback, responsive layout and reduced-motion behavior. Remove cabin selection, outdated Kizinka place descriptions, local venue images, outdated metadata and obsolete tariffs. Use three hikes plus optional arboretum. Keep inquiry-only model and update generated message; confirm current dates, adult tariff, treatment of children, contact destination and payment cutoff before publication. No automatic reservation or payment added. No automatic redirects or production changes.

## Import
Repository currently public. Do not upload existing media until reuse permission and intended visibility are confirmed. Connector supports text edits but no bulk transfer of this ZIP from the local inspection environment; no baseline commit has been made. Preserve original archive unchanged and import in a separate branch after safe transfer. No real messages sent. Browser/mobile runtime QA not yet performed.
