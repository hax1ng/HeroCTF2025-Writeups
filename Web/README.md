# Web Challenges

## Overview

| Challenge | Difficulty | Points | Vulnerability |
|-----------|------------|--------|---------------|
| [Tomwhat](tomwhat.md) | Easy | 379 | Shared Tomcat sessions |
| [SAMLevinson](samlevinson.md) | Medium | 445 | SAML assertion injection (CVE-2022-41912) |
| [Revoked](revoked.md) | Medium | - | SQL injection + JWT revocation bypass |

## Challenges

### Tomwhat
**TL;DR:** Tomcat server with shared session configuration across all webapps. Used the `/examples` webapp to set a forbidden username in the session, then accessed the admin panel with the poisoned session.

**Key Insight:** When `sessionCookiePath="/"` is configured, ALL webapps share session data.

---

### SAMLevinson
**TL;DR:** Exploited CVE-2022-41912 in the crewjam/saml Go library. The library checks the signature on the first SAML assertion but then merges attributes from multiple assertions.

**Key Insight:** Appending an unsigned assertion with `uid=admin` to a legitimately signed response tricks the app into granting admin access.

---

### Revoked
**TL;DR:** SQL injection to extract a revoked admin JWT from the database. Bypassed revocation check by adding `=` padding to the token - the JWT library ignores padding but the database string comparison fails to match.

**Key Insight:** Token revocation via exact string matching is vulnerable to encoding variations.
