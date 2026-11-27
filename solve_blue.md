# PulseTrack / GlassFish 4.1.1 — Blue Team Walkthrough

**Exercise:** EX CHAKRAVYUH 2026  
**Date:** 24 November 2026 (IST)  
**Environment:** Ubuntu 26.04.1 WSL, GlassFish 4.1.1 / PulseTrack  
**Target:** `http://localhost:8080/pulsetrack/`  
**Blue Team validation status:** **Partially complete** — service health confirmed; HTTP attack-event detection **not yet validated**.

## Executive Summary

The Red Team confirmed Reflected XSS and Path Traversal against a local training application. The Blue Team collected systemd journal evidence confirming GlassFish started successfully and found the server log location. However, the shared evidence does **not** include HTTP access-log records of the two malicious requests or an alert indicating that they were detected. These are visibility gaps to close in the next exercise stage, not claims that the requests were blocked or that monitoring was successful.

## 1. Verified service baseline

```bash
sudo systemctl status glassfish --no-pager
sudo journalctl -u glassfish -n 30 --no-pager | \
  tee ~/glassfish-evidence/blue/01-service-status.log
sudo find /opt/glassfish4/glassfish/domains/domain1/logs \
  -maxdepth 2 -type f
```

**Observed:** `glassfish.service` was active; logs were present at `/opt/glassfish4/glassfish/domains/domain1/logs/server.log`. The console showed GlassFish 4.1.1 startup and the Java process. This does not establish HTTP request monitoring.

**Evidence:** `screenshots/08_blue_systemd_journal.png`; deployment images `01`–`03`.

## 2. Red Team indicators to investigate

| Activity | Observable | Verified Red outcome |
|---|---|---|
| Reflected XSS | `/pulsetrack/search.jsp`, query parameter `q` containing an HTML `<script>` element | Browser alert `PT_XSS_OK` |
| Path Traversal | `/pulsetrack/report.jsp`, `reportFile=../pt_proof.txt` | Marker `GLASSFISH_TRAVERSAL_PROOF_2026` returned |

The test source was a local client on the same WSL host (`localhost`); **no independent attacker IP is established**. Do not invent an external source IP.

## 3. Request-level evidence still needed

1. Confirm whether GlassFish HTTP access logging is currently enabled. `server.log` is primarily an application/server log and should not be assumed to contain every HTTP request.
2. Enable access logging (or collect equivalent local reverse-proxy request logs) for the **authorized lab only**.
3. Record the exact timestamp/timezone and current baseline while logs are enabled.
4. Re-run the two harmless proof requests using the Red Team walkthrough.
5. Search collected HTTP records for `search.jsp` / `report.jsp`, the `q` and `reportFile` parameters, and encoded traversal/script variants. Record source, method, path, HTTP status and a correlation ID if possible.
6. Confirm the browser XSS alert and marker response separately. A logged suspicious request is not, by itself, proof of exploit success.
7. Store screenshots of the matched log events and any detection/alert record; only then describe the activity as Blue Team detected.

**Useful source checks (read-only):**

```bash
LOG=/opt/glassfish4/glassfish/domains/domain1/logs/server.log
sudo ls -lh "$LOG"
sudo tail -n 100 "$LOG"
sudo find /opt/glassfish4/glassfish/domains/domain1/logs \
  -maxdepth 2 -type f -printf '%p %s bytes\n'
```

**Note:** Exact administrative commands to enable GlassFish 4.1.1 access logging must be confirmed against the installed domain configuration. Do not represent logging as enabled until verified.

## 4. Response and containment recommendations

- Keep the vulnerable application isolated on the local training environment.
- Encode application-generated HTML in the search JSP to prevent executable reflections.
- Enforce allowlisted report names, canonical path containment and service-account least privilege in the report JSP.
- Configure appropriate application/firewall logging and alerts. Validate rule fidelity by comparing matched requests with observed browser/file-read outcomes.
- Once Exercise Control authorizes remediation, apply fixes and repeat both tests to verify they no longer succeed.

## 5. Detection status matrix

| Evidence | Status |
|---|---|
| Service installed and active | Confirmed |
| PulseTrack deployed and responding | Confirmed |
| XSS executed in browser | Confirmed in Red evidence |
| Traversal retrieved controlled marker | Confirmed in Red evidence |
| GlassFish `server.log` location | Confirmed |
| HTTP access logs captured for malicious requests | **Not supplied / unverified** |
| IDS/WAF/SIEM alert triggered | **Not supplied / unverified** |
| Patching, containment or recovery completed | **Not documented** |

## 6. Screenshot index

- `screenshots/01_glassfish_service_installed.png`: GlassFish service installation.
- `screenshots/02_pulsetrack_deployment.png`: PulseTrack deployment and active service.
- `screenshots/03_pulsetrack_dashboard.png`: Browser baseline.
- `screenshots/04_xss_http_reflection.png`: Suspicious HTTP data reflected.
- `screenshots/05_xss_browser_alert.png`: XSS execution, Red proof.
- `screenshots/06_traversal_marker_creation.png`: Controlled marker creation.
- `screenshots/07_traversal_marker_read.png`: Traversal disclosure, Red proof.
- `screenshots/08_blue_systemd_journal.png`: Service-level journal validation, Blue evidence.
- `screenshots/09_pulsetrack_device_reports_page.png`: Device Reports page, contextual UI evidence, not detection evidence.
- `screenshots/10_pulsetrack_dashboard_detail.png`: Additional inventory dashboard screenshot, contextual UI evidence.

**Reporting caveat:** The supplied screenshots are real exercise evidence. No additional screenshots, malicious HTTP access log lines or detection alerts have been fabricated.
