# Patched PHP

`ghcr.io/effectivesloth/patched-php` — `linux/amd64` and `linux/arm64`.

| PHP | Debian tags | Alpine tags |
| --- | --- | --- |
| 7.4.33 | `7.4-cli-debian`, `7.4-fpm-debian` | `7.4-cli-alpine`, `7.4-fpm-alpine` |
| 8.0.30 | `8.0-cli-debian`, `8.0-fpm-debian` | `8.0-cli-alpine`, `8.0-fpm-alpine` |
| 8.1.34 | `8.1-cli-debian`, `8.1-fpm-debian` | `8.1-cli-alpine`, `8.1-fpm-alpine` |

Each tag also has a `<tag>-<git-commit>` tag.

Official [Dockerfiles](https://github.com/docker-library/php) with security
backports from [Remi's PHP source fork](https://github.com/remicollet/php-src-security)
applied before compilation, including the 17 December 2026 fixes from PHP 8.2.37.
Pinned sources:
[PHP 7.4](https://github.com/remicollet/php-src-security/tree/cdb9eda202b5acb44e811c13f10802b29395e3b1),
[PHP 8.0](https://github.com/remicollet/php-src-security/tree/69b2bd4c6ce5f7844830919e32efc21a64e45a3f),
[PHP 8.1](https://github.com/remicollet/php-src-security/tree/5b619c2412b32895b7c96345181627235c63e5e5).

## Security summary

For nginx/PHP-FPM deployments, check FastCGI connection reuse, native file-based
sessions, and PHP startup warnings first. Applicability depends on the PHP
branch, enabled extensions, application behavior and effective server settings.
RCE means remote code execution.

### 17 December 2026 — PHP 8.2.37 backports

| Issue | Exposure and impact |
| --- | --- |
| [CVE-2026-151113](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q), [CVE-2026-150630](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r) — Apache module | Internal redirects or aborted included scripts can cause memory corruption. These images build CLI/FPM, not Apache mod_php. |
| [CVE-2024-8928 — Temporary files](https://github.com/php/php-src/security/advisories/GHSA-626f-5vcj-8h2p) | Aborted requests can leave temporary files behind and fill the disk. |
| [CVE-2026-150739 — Timezone transitions](https://github.com/php/php-src/security/advisories/GHSA-2cjx-4p9f-p5vq) | `DateTimeZone::getTransitions()` can loop without a bound and deny service. Included in the PHP 8.1 backport. |
| [CVE-2026-150387 — FPM sample status page](https://github.com/php/php-src/security/advisories/GHSA-q8fm-p8fx-h6r6) | The sample HTML page inserts status values as HTML, enabling XSS. Existing deployed copies need updating separately. |
| [CVE-2026-151070 — MySQL escaping](https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph) | MySQLnd string escaping with the `gb18030` charset can permit SQL injection. |
| [CVE-2026-151083 — MySQL packet parsing](https://github.com/php/php-src/security/advisories/GHSA-588p-2r25-9crr) | MySQLnd can read beyond greeting and column-definition packets. |
| [CVE-2026-150690 — OPcache shared cache](https://github.com/php/php-src/security/advisories/GHSA-846w-7xwm-8x7c) | Shared-cache type confusion can crash PHP workers. |
| [CVE-2026-150691 — JIT compilation](https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m) | Terminating a process during JIT compilation can corrupt memory. Included in PHP 8.0/8.1; PHP 7.4 has no JIT. |
| [CVE-2026-151112 — Firebird BLOB fetch](https://github.com/php/php-src/security/advisories/GHSA-jh9v-8282-q3w8) | PDO Firebird can return uninitialized memory when reading a BLOB fails. |
| [CVE-2026-150728 — Session path disclosure](https://github.com/php/php-src/security/advisories/GHSA-8mvj-9vcm-2r68) | The native session-files handler can disclose whether paths exist in strict mode. |
| [CVE-2026-151055](https://github.com/php/php-src/security/advisories/GHSA-m3cq-rxj5-32q9), [CVE-2026-151056](https://github.com/php/php-src/security/advisories/GHSA-2j6r-mvv5-p6pf) — SOAP schema recursion | Self-referencing attributes and deeply nested group references in WSDL schemas can crash PHP. Also includes the XMLDSIG schema-import crash correction (GH-25628). |
| [CVE-2026-128988](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp), [CVE-2026-150185](https://github.com/php/php-src/security/advisories/GHSA-m3cg-vcm6-v2vc) — Shell escaping | Legacy character sets can bypass shell escaping and permit command injection; stale multibyte state can also hang ZTS requests. These images use non-ZTS builds. |

Extension-specific issues apply when the relevant extension is enabled. Patched
extension sources remain bundled for `docker-php-ext-install`.

### 19 November 2026 — PHP 8.2.36 backports

| Issue | Exposure and impact |
| --- | --- |
| [CVE-2026-129538 — CGI path handling](https://github.com/php/php-src/security/advisories/GHSA-5j3f-64r7-f564) | `php-cgi` with `cgi.fix_pathinfo=1` and inconsistent web-server path mapping: crashes, memory disclosure/corruption. PHP-FPM is unaffected by this CGI issue. |
| [CVE-2026-129496 — Timezone cache](https://github.com/php/php-src/security/advisories/GHSA-gr4f-wgx5-jpfv) | PHP file-based error logging, a suitable startup diagnostic, and an early request diagnostic in a fresh worker: memory corruption and possible RCE. |
| [CVE-2026-129289 — FPM request smuggling](https://github.com/php/php-src/security/advisories/GHSA-qc49-hpvq-g2w6) | Persistent FastCGI connections (`fastcgi_keep_conn on` / Apache `enablereuse=on`) plus an application opening `php://input` without draining it: routing bypass and unauthenticated RCE. |
| [CVE-2026-129292 — FPM status XSS](https://github.com/php/php-src/security/advisories/GHSA-3mg3-cr28-46gc) | An operator views full HTML status containing attacker-controlled request metadata: browser script execution. A private status endpoint alone does not prevent payload injection. |
| [CVE-2026-129291 — FPM privilege escalation](https://github.com/php/php-src/security/advisories/GHSA-jm4m-qfqx-967m) | Attacker already executes PHP in a worker; affected delayed-cleanup code, epoll and `catch_workers_output=yes` are present: escalation to master privileges, commonly container root. Introduced in 8.1.20/8.2.7. |
| [CVE-2026-128090 — PHAR signature bypass](https://github.com/php/php-src/security/advisories/GHSA-68fq-fh7h-f8gr) | An attacker replaces an OpenSSL-signed PHAR while its trusted `.pubkey` remains intact: signature bypass and code execution when the archive is executed. |
| [CVE-2026-126714 — Interrupted session-file writes](https://github.com/php/php-src/security/advisories/GHSA-fm2m-fjf5-v3cp) | Native PHP `files` sessions, attacker-influenced data and an interrupted overwrite: session corruption and possible RCE with a usable deserialization gadget chain. |
| [CVE-2026-115560 — Session serializer mismatch](https://github.com/php/php-src/security/advisories/GHSA-658j-r8rw-q6mx) | Upload progress writes sessions as `php_binary`/`php_serialize`, later read as `php`: possible deserialization RCE. **Mitigated by disabling upload progress**, rather than a feature-preserving backport. |
| [CVE-2026-15353 — SOAP array dimensions](https://github.com/php/php-src/security/advisories/GHSA-q23r-hr55-xmpg) | Untrusted SOAP requests/responses with malformed encoded-array dimensions: limited process-memory disclosure if the application exposes the decoded result. |
| [CVE-2026-129506 — SOAP DTD handling](https://github.com/php/php-src/security/advisories/GHSA-4646-p932-gw34) | SOAP processes untrusted XML/WSDL/schema content with DTD entity references: worker crashes/denial of service. RCE has not been confirmed. |
| [CVE-2026-128064 — Mixed-case HTTPS/FTPS](https://github.com/php/php-src/security/advisories/GHSA-f6gg-rchx-xw8j) | PHP stream wrappers receive schemes with uppercase `S`, such as `HTTPS://`, directly or via redirects: sensitive data sent in plaintext. This is not the cURL extension. |
| [CVE-2026-127960 — Folded HTTP headers](https://github.com/php/php-src/security/advisories/GHSA-mmf9-xm3v-hg2x) | PHP's HTTP stream wrapper fetches a malicious response with many folded header lines: excessive CPU consumption and worker exhaustion. |

Upload progress was already disabled by the October patch in these images.
Shared session stores used by other applications still require compatible
serializers across all readers and writers.

### 21 October 2026 — original mitigations

These minimal EOL mitigations remain included in the current vendor bundles.

| Issue | Exposure and impact |
| --- | --- |
| [CVE-2026-109618 — Out-of-memory corruption](https://github.com/php/php-src/security/advisories/GHSA-w8hw-w9fx-j79w) | Memory exhaustion interrupts initialization, leaving invalid data for request cleanup: possible unauthenticated RCE. Demonstrated before application code in Apache mod_php; FPM has application-dependent exposure. |
| [CVE-2026-109619 — Stale global state](https://github.com/php/php-src/security/advisories/GHSA-6wmf-4rv5-p3rp) | A worker retains freed request state, consumed by a later request before initialization resets it: possible RCE. Relevant paths include interrupted session handling and early configuration diagnostics. |

### Other earlier fixes in the cumulative bundles

The current bundles also carry earlier fixes for request-shutdown memory safety,
FPM IPv6 access-control bypass and status XSS, TLS certificate validation,
database escaping/protocol parsing, SOAP/PHAR parsing, and stream handling.
These were not all present in the original October-only images. For the complete
branch-specific inventory, see the pinned
[PHP 7.4 NEWS](https://github.com/remicollet/php-src-security/blob/cdb9eda202b5acb44e811c13f10802b29395e3b1/NEWS),
[PHP 8.0 NEWS](https://github.com/remicollet/php-src-security/blob/69b2bd4c6ce5f7844830919e32efc21a64e45a3f/NEWS), and
[PHP 8.1 NEWS](https://github.com/remicollet/php-src-security/blob/5b619c2412b32895b7c96345181627235c63e5e5/NEWS).
