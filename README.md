# GlassFish / PulseTrack — Exercise Evidence Package

**Date:** 24 November 2026 (IST). **Host:** YASH (Ubuntu WSL). **Target:** `http://localhost:8080/pulsetrack/`.

Contains `solve_red.md`, `solve_blue.md`, and three branded Word reports in `reports/` using the supplied INREP, SITREP and RED-REP reporting structures. The header artwork is `branding/header_three_logos.png`; the footer is `branding/footer_chakravyuh_2026.png`. Ten unchanged participant screenshots are in `screenshots/`; verify them with `sha256sum -c manifest.sha256` inside that folder.

## Verified

- GlassFish 4.1.1 running and PulseTrack deployed.
- XSS: browser alert `PT_XSS_OK`.
- Traversal: controlled marker `GLASSFISH_TRAVERSAL_PROOF_2026` recovered.
- Systemd service journal and GlassFish server.log path verified.

## Unverified / pending

- HTTP access-log entries corresponding to the attacks.
- Blue Team detection or alerting of these specific requests.
- Remediation/retest of either vulnerability.
- Exact per-request event timestamps and any remote source IP.

The reports intentionally distinguish the demonstrated proofs from proposed Blue Team actions and do not claim unobserved defensive successes.
