# Changelog

Notable changes to the images and the repository. Newest first.

## 2026-12-18

### Security

Rebuilt with `NO_CACHE=1` and pushed for the PHP security release of
17 December 2026 (PHP 8.2.37, 8.4.29, 8.5.14; 15 CVEs, among them
CVE-2026-151113 and CVE-2026-150630 in mod_php):

| Tag | `libapache2-mod-php` | Source |
|-----|----------------------|--------|
| `8.4` | `8.4.29-1~deb13u1` | Debian, DSA-6720-1 |
| `8.2` | `8.2.37-1~deb12u1` | Debian LTS, DLA-4993-1 |
| `7.4`, `7` | `1:7.4.33-43+debsuryorg13.1+1` | Sury, 13 of 15 CVEs |
| `7.4-mongodb1.18` | `1:7.4.33-43+debsuryorg13.1+1` | Sury, 13 of 15 CVEs |
| `5.6`, `5` | `5.6.40-114+debsuryorg13.1+1` | Sury, 13 of 15 CVEs |

Sury did not backport CVE-2026-150691 (OPcache JIT, which PHP 7.4 and 5.6 do
not have) and CVE-2026-150739 (denial of service in
`DateTimeZone::getTransitions()`).

Not rebuilt:

- `8.5`, `8` (and `php8.5-node`) and `8.1`: Ubuntu has not shipped the fixes
  yet. Rebuild them when it does.
- `7.2`, `7.0`, `5.5` – `5.2`: no fixes will come. See the mitigations in the
  README, section "December 2026 security release".

### Documentation

- README: patch status for the December 2026 release in the support table, and
  a section on which CVEs reach these images and how to mitigate them where
  there is no fix ([#3](https://github.com/narel/php-docker/pull/3)).
- This changelog.
