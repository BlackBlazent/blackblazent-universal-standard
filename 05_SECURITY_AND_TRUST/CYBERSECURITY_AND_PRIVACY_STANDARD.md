# Cybersecurity and Privacy Standard

Security is mandatory and risk-based. Apply defense in depth, least privilege, secure defaults, and threat modeling proportionate to risk.

Controls include secure auth/session lifecycle, server-side authorization, input validation/output encoding, safe database access, CSRF/XSS/SQLi/SSRF/open-redirect/replay defenses as applicable, encryption, secure uploads, secrets management/rotation, rate limits/quotas/timeouts, dependency review, backups, privileged audit trails, production access restrictions, and privacy-safe logging.

Collect minimum necessary data for defined purposes. Document data flows, access, retention, deletion, sharing, processors, and cross-border transfers. Avoid unnecessary tracking and dark patterns.

Review security before production release. Critical unresolved findings block release. High-risk exceptions require lawful, explicit authorization, compensating controls, and a time limit. Prepare detection, containment, evidence preservation, notification assessment, recovery, and post-incident review.
