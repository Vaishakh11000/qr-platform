# QR Platform — Development Progress Summary

## Work completed

- Built a full-stack product catalogue and QR platform with a FastAPI backend, React administrator console, Next.js customer site, PostgreSQL/PostGIS data layer, and Docker deployment definitions.
- Implemented the main product-to-scan workflow: publish product content, generate and allocate QR codes, apply location checks, serve the public product page, and record scans for analytics and audit.
- Added user and operations documentation, local and LAN setup guidance, database backup and restore scripts, and screenshots of the admin dashboard and scanned mobile website.

## Module-wise development

- **Backend:** Authenticated administration APIs for products, categories, product versions and media; QR batches, codes and allocations; regions and boundaries; location policies; forms and submissions; administration settings; search; analytics; audit logs; and dashboard/health status.
- **Admin frontend:** Screens for catalogue and categories, product content and media, QR batches/codes and exports, regions, location policies, forms, scan analytics, audit history, administration settings, global search, live platform alerts, and in-app documentation.
- **Public website:** QR lookup and `/q/[token]` scan experience, published product details and media, location permission flow, applicable forms, scan completion, and product enquiry link. Public pages require an active QR allocation and a published product version.
- **Database:** PostgreSQL/PostGIS schema, SQL bootstrap and Alembic migration history for products, identity and roles, QR lifecycle, geography, location, forms, scans, analytics, settings, and audit records. Test fixtures use a separate `qr_platform_test` database.
- **Infrastructure and operations:** Local database Compose, LAN preview Compose with local HTTPS certificate helper and Nginx, production Compose with reverse proxy and health checks, persistent database/media volumes, and backup/restore scripts.
- **Documentation and distribution:** Root setup guide, detailed in-app user guide covering category/product and region/policy/form hierarchies, operations and deployment instructions, GitHub publishing notes, and README screenshots.

## Recent development activities

- **2026-11-20:** Git history records publication/setup documentation and screenshots, merging the existing GitHub repository history, then replacing the public screenshot with the actual post-scan mobile website view and using an admin dashboard screenshot instead of sign-in.
- **2026-11-12:** Git history records the initial database and API foundation.
- Documentation describes the current product, QR allocation, hierarchical region and policy resolution, form assignment, scan analytics, audit, LAN testing, and deployment workflows.

## Testing and verification

- Backend suite: **328 passed** with 2 deprecation warnings (`DEBUG=false .venv/bin/pytest backend/tests -q`). The configured test database was `qr_platform_test`, distinct from the development database `qr_platform`; it connected successfully and had zero application tables before the suite ran.
- Admin frontend production build: **passed** (`npm run build`; TypeScript and Vite build completed).
- Public website production build: **passed** (`npm run build`; Next.js compilation, TypeScript, static generation, and standalone preparation completed).
- Automated coverage includes API, integration workflow and constraints, geography and scan services, forms, and QR services. This review did not run interactive browser end-to-end checks or a migration rehearsal against a disposable empty database.

## Pending work and deployment preparation

- Production deployment still needs real DNS and hostnames, externally provisioned and renewed HTTPS certificates, unique production secrets, firewall configuration, and an operational monitoring/alerting service.
- IP geolocation is not integrated. GPS requires HTTPS and user permission. The configured “GPS with IP fallback” and “IP only” modes cannot locate a customer when GPS is unavailable; a private Wi-Fi IP does not provide geographic location.
- Email and push delivery providers are not connected. The admin bell reports live platform alerts; it does not send external notifications.
- Before production, rehearse migrations and backup/restore on disposable data, define and test database plus product-media recovery and retention, and run end-to-end checks on the actual deployment host and phones.
- Review the VINSAK seed media licensing note before redistributing imported product images or documents. Seed catalogue records are drafts and require review and publication.
- The production Compose file is a deployment starting point; it does not apply migrations or issue certificates automatically. LAN HTTPS is a private preview and requires installing/trusting the generated local CA on phones.
