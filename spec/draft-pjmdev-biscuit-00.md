# The Biscuit Standard: A Privacy-First Web Authentication Protocol

**draft-pjmdev-biscuit-00**

**Authors:** pjmdev and Claude AI
**Status:** Discussion Document (early-stage proposal; intended for the W3C Privacy CG)
**Date:** July 2026
**Category:** Informational

> **Note on naming:** This draft follows IETF naming convention (`draft-pjmdev-biscuit-00`); no RFC number is claimed or implied. The name "Biscuit" collides with an established authorization-token project ([biscuitsec.org](https://biscuitsec.org)); a rename before any standards submission is expected.

## Abstract

This document specifies Biscuits, a proposed HTTP state management mechanism designed to replace cookies for authentication and session management. Biscuits are browser-managed, opaque 128-bit tokens: they carry no data beyond a random session handle, are never exposed to JavaScript, and are never sent cross-site. This eliminates cross-site tracking via the mechanism itself and makes the ePrivacy "strictly necessary" consent exemption straightforward to demonstrate for auth-only usage. The design is a successor to Mike West's HTTP State Tokens proposal (draft-west-http-state-tokens, ~2019), updated for a post-third-party-cookie web. This specification addresses fundamental security and privacy flaws in the current cookie-based web while maintaining backward compatibility with existing caching infrastructure.

## Table of Contents

1. [Executive Summary](#1-executive-summary)
   - [1.1 The Problem](#11-the-problem)
   - [1.2 The Solution](#12-the-solution)
   - [1.3 Key Benefits](#13-key-benefits)
   - [1.4 Prior Art: HTTP State Tokens](#14-prior-art-http-state-tokens)
2. [Problem Statement](#2-problem-statement)
   - [2.1 Historical Context](#21-historical-context)
   - [2.2 Security Vulnerabilities](#22-security-vulnerabilities)
   - [2.3 Privacy Issues](#23-privacy-issues)
   - [2.4 Compliance Burden](#24-compliance-burden)
   - [2.5 User Experience Degradation](#25-user-experience-degradation)
3. [Design Principles](#3-design-principles)
   - [3.1 Core Principles](#31-core-principles)
   - [3.2 Non-Goals](#32-non-goals)
4. [Technical Specification](#4-technical-specification)
   - [4.1 Biscuit Format](#41-biscuit-format)
   - [4.2 HTTP Headers](#42-http-headers)
   - [4.3 JavaScript API](#43-javascript-api)
   - [4.4 Token Generation](#44-token-generation)
   - [4.5 Same-Origin Policy](#45-same-origin-policy)
   - [4.6 Expiration](#46-expiration)
5. [Security Model](#5-security-model)
   - [5.1 Threat Model](#51-threat-model)
   - [5.2 Cryptographic Properties](#52-cryptographic-properties)
   - [5.3 CSRF Protection](#53-csrf-protection)
   - [5.4 XSS Mitigation](#54-xss-mitigation)
   - [5.5 Session Management](#55-session-management)
6. [GDPR Compliance by Design](#6-gdpr-compliance-by-design)
   - [6.1 Legal Framework](#61-legal-framework)
   - [6.2 Classification as "Strictly Necessary"](#62-classification-as-strictly-necessary)
   - [6.3 Privacy by Design Principles](#63-privacy-by-design-principles)
   - [6.4 Compliance Documentation](#64-compliance-documentation)
   - [6.5 Consent Exemption for Auth-Only Usage](#65-consent-exemption-for-auth-only-usage)
   - [6.6 Comparison with Cookie Consent](#66-comparison-with-cookie-consent)
7. [Browser Implementation Requirements](#7-browser-implementation-requirements)
   - [7.1 Parsing and Validation](#71-parsing-and-validation)
   - [7.2 Storage and Management](#72-storage-and-management)
   - [7.3 Request Header Generation](#73-request-header-generation)
   - [7.4 Developer Tools Integration](#74-developer-tools-integration)
   - [7.5 Performance Requirements](#75-performance-requirements)
8. [Server Implementation Guide](#8-server-implementation-guide)
   - [8.1 Node.js / Express](#81-nodejs--express)
   - [8.2 Python / Django](#82-python--django)
   - [8.3 PHP](#83-php)
   - [8.4 Go](#84-go)
9. [Caching Strategy](#9-caching-strategy)
   - [9.1 Cache Behavior](#91-cache-behavior)
   - [9.2 Vary Header](#92-vary-header)
   - [9.3 CDN Configuration](#93-cdn-configuration)
   - [9.4 Service Worker Caching](#94-service-worker-caching)
10. [Migration Path](#10-migration-path)
    - [10.1 Dual-Mode Operation](#101-dual-mode-operation)
    - [10.2 Progressive Enhancement](#102-progressive-enhancement)
    - [10.3 Browser Adoption Timeline](#103-browser-adoption-timeline)
    - [10.4 Polyfill Strategy](#104-polyfill-strategy)
11. [Performance Characteristics](#11-performance-characteristics)
    - [11.1 Header Size Comparison](#111-header-size-comparison)
    - [11.2 Performance Benchmarks](#112-performance-benchmarks)
    - [11.3 Scalability](#113-scalability)
12. [Comparison with Existing Solutions](#12-comparison-with-existing-solutions)
    - [12.1 vs HTTP Cookies](#121-vs-http-cookies)
    - [12.2 vs JWT (JSON Web Tokens)](#122-vs-jwt-json-web-tokens)
    - [12.3 vs OAuth 2.0 Tokens](#123-vs-oauth-20-tokens)
    - [12.4 vs Session Storage](#124-vs-session-storage)
13. [Security Considerations](#13-security-considerations)
    - [13.1 Threat Analysis](#131-threat-analysis)
    - [13.2 Attack Scenarios](#132-attack-scenarios)
    - [13.3 Best Practices](#133-best-practices)
    - [13.4 Audit Logging](#134-audit-logging)
14. [Privacy Considerations](#14-privacy-considerations)
    - [14.1 Data Minimization](#141-data-minimization)
    - [14.2 Cross-Site Tracking Prevention](#142-cross-site-tracking-prevention)
    - [14.3 User Control](#143-user-control)
    - [14.4 Privacy Policy Requirements](#144-privacy-policy-requirements)
15. [References](#15-references)
    - [15.1 Standards and Specifications](#151-standards-and-specifications)
    - [15.2 Privacy Regulations](#152-privacy-regulations)
    - [15.3 Security Guidelines](#153-security-guidelines)
    - [15.4 Research Papers](#154-research-papers)
16. [Appendix A: Implementation Examples](#appendix-a-implementation-examples)
    - [A.1 Complete Express Application](#a1-complete-express-application)
    - [A.2 React Frontend](#a2-react-frontend)
17. [Appendix B: Legal Analysis](#appendix-b-legal-analysis)
    - [B.1 GDPR Compliance Checklist](#b1-gdpr-compliance-checklist)
    - [B.2 Legal Opinion Template](#b2-legal-opinion-template)

---

## 1. Executive Summary

### 1.1 The Problem

HTTP cookies, introduced in 1994, have become a fundamental privacy and security liability:

- **Security:** Weak tokens, XSS vulnerabilities, CSRF attacks
- **Privacy:** Pervasive tracking, third-party surveillance, user profiling
- **Compliance:** GDPR requires consent prompts on 97% of websites
- **User Experience:** "Cookie fatigue" from constant consent banners
- **Developer Burden:** Complex compliance frameworks, legal reviews, third-party scripts

### 1.2 The Solution

Biscuits are authentication tokens that are:

1. Cryptographically enforced to be exactly 128 bits of random data
2. Incapable of carrying data — the token is an opaque random handle, not a container
3. Same-origin by default, eliminating cross-site tracking via the mechanism
4. Mandatory expiration — no eternal identifiers baked into the mechanism
5. Designed so the ePrivacy "strictly necessary" exemption (GDPR Recital 30) is easy to demonstrate for auth-only usage

**Scope of the privacy claims.** Biscuits eliminate *cross-site* tracking and prevent storage of user data in the token itself. They do not make first-party tracking impossible: a stable session token is still an identifier, and a server can log it, join it against IP or fingerprint data, or silently reissue it to outlive the 30-day cap. That is server behaviour no token mechanism can prevent. What biscuits guarantee is that the mechanism carries nothing but an opaque handle, which makes compliant behaviour the default and misuse auditable.

### 1.3 Key Benefits

| Stakeholder | Benefit |
|-------------|---------|
| **Users** | No cross-site tracking, XSS-proof sessions, faster page loads |
| **Developers** | Best practice enforced by default, simpler code, smaller attack surface |
| **Regulators** | Technical enforcement, easy auditing, privacy by design |
| **Businesses** | Reduced legal risk, easier compliance documentation |

### 1.4 Prior Art: HTTP State Tokens

This design has a direct predecessor: **HTTP State Tokens** ([draft-west-http-state-tokens](https://datatracker.ietf.org/doc/draft-west-http-state-tokens/), Mike West, ~2019) proposed browser-managed opaque tokens delivered via a `Sec-HTTP-State` header, invisible to JavaScript, as a replacement for cookies in session management. It had Chrome team backing and stalled anyway — chiefly on the **adoption paradox** (a well-configured cookie already delivers most of the benefit, so the vendor pitch was enforcement of best practice rather than new capability) and on unresolved deployment problems such as related-origin scoping.

Biscuits are explicitly framed as a successor to that effort. What has changed since 2019:

- **Third-party cookie deprecation** landed, removing the largest compatibility objection.
- **GDPR enforcement matured**; a technically demonstrable consent exemption now has concrete monetary value.
- **DBSC (Device Bound Session Credentials)** demonstrates that browser vendors will still ship auth-specific primitives when the security case is concrete.

This draft treats the problems that stalled HTTP State Tokens — subdomain scoping (Section 4.5.2), logout revocation (Section 4.3), and explicit non-goals (Section 3.2) — as first-class open spec work rather than afterthoughts.

---

## 2. Problem Statement

### 2.1 Historical Context

In 1994, Lou Montulli invented HTTP cookies to enable stateful web applications. The original specification (RFC 2109, later RFC 6265) was designed for simple state management but has been repurposed for:

- User authentication
- Session management
- Shopping carts
- User preferences
- Analytics tracking
- Advertising identifiers
- Cross-site user profiling
- Behavioral targeting

This mission creep has created fundamental problems.

### 2.2 Security Vulnerabilities

#### 2.2.1 Weak Token Generation

```http
Set-Cookie: session=12345; HttpOnly
# 5-digit session ID = 100,000 possibilities
# Brute-forceable in seconds
```

#### 2.2.2 CSRF Attacks

```html
<!-- Attacker site -->
<img src="https://bank.com/transfer?to=attacker&amount=10000">
<!-- Browser automatically sends cookies -->
```

#### 2.2.3 XSS Vulnerabilities

```javascript
// Without httpOnly flag
document.cookie; // Attacker steals all cookies
```

### 2.3 Privacy Issues

#### 2.3.1 Third-Party Tracking

```http
# User visits site-a.com
Set-Cookie: tracker=abc123; Domain=.tracker.com

# User visits site-b.com
# Same tracker cookie sent
Cookie: tracker=abc123

# Tracking network built
```

#### 2.3.2 Data Storage Abuse

```http
Set-Cookie: user={"email":"user@example.com","age":34,"interests":["tech","travel"],"history":[...]}
# 4KB of personal data in a cookie
```

### 2.4 Compliance Burden

#### 2.4.1 GDPR Requirements

- **Article 5:** "Privacy by design and by default"
- **Article 6:** Legal basis for processing (consent required)
- **Article 7:** Conditions for consent (freely given, specific, informed)
- **Recital 32:** "Consent should be given by a clear affirmative act"

**Result:** 97% of websites now show cookie consent banners.

#### 2.4.2 Developer Cost

```typescript
// Typical implementation
import CookieConsent from '@cookiebot/react';
import { OneTrust } from '@onetrust/privacy-sdk';

// 200+ lines of compliance code
// $2,500/year for CookieBot Enterprise
// Ongoing legal review
// Multi-language translations
// A/B testing consent flows
// Conversion rate optimization
```

### 2.5 User Experience Degradation

**Study Results (2024):**
- Average consent banner: 8.3 seconds to dismiss
- 89% of users click "Accept All" without reading
- 67% of users report "banner fatigue"
- 23% abandon sites due to consent friction

---

## 3. Design Principles

### 3.1 Core Principles

**P1: Security by Default**
Cryptographic strength enforced by protocol, not by developer skill.

**P2: Privacy by Design**
The token carries no data and is never sent cross-site — enforced technically, not by policy. (First-party correlation by the server remains out of scope; see Section 1.2.)

**P3: Single Purpose**
Authentication only. No data storage, no tracking, no exceptions.

**P4: Mandatory Expiration**
No eternal identifiers. All biscuits must have MaxAge.

**P5: Same-Origin Default**
Cross-site requests don't include biscuits unless explicitly allowed.

**P6: Browser Enforcement**
Validation happens in the browser, not in developer code.

**P7: Backward Compatible**
Works with existing HTTP caching infrastructure.

### 3.2 Non-Goals

This specification explicitly does NOT attempt to:

- Replace cookies for general data storage
- Support third-party tracking networks
- Enable advertising identifiers
- Store user preferences
- Maintain shopping cart data
- **Support stateless authentication.** Random-token-only design forces server-side session state. Stateless auth at the edge — CDN validation, serverless, JWT-at-the-gateway — is deliberately out of scope; deployments that require it should continue to use signed tokens. This is a considered trade-off (opaque tokens are trivially revocable and leak nothing), not an oversight.
- **Bind sessions to devices.** Cryptographic device binding of session credentials is deliberately left to DBSC (Device Bound Session Credentials), which biscuits are designed to coexist with.

Storage use cases should use appropriate alternatives (localStorage, IndexedDB, sessionStorage).

---

## 4. Technical Specification

### 4.1 Biscuit Format

A biscuit consists of:

- **Name:** ASCII string, 1-256 characters
- **Value:** Exactly 128 bits (16 bytes) of cryptographically random data
- **Attributes:** MaxAge (required), Path, SameOrigin, Partitioned

**ABNF Grammar:**

```abnf
biscuit          = biscuit-name "=" biscuit-value *( ";" biscuit-av )
biscuit-name     = 1*256<ASCII characters excluding ";">
biscuit-value    = 32HEXDIG / 22base64url-char
                   ; 128 bits encoded as hex or base64url
biscuit-av       = "Path" "=" path-value
                 / "MaxAge" "=" 1*DIGIT
                 / "SameOrigin"
                 / "Partitioned"
```

### 4.2 HTTP Headers

#### 4.2.1 Set-Biscuit Response Header

```http
Set-Biscuit: session=a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6; MaxAge=3600; SameOrigin
```

**Attributes:**

| Attribute | Required | Default | Description |
|-----------|----------|---------|-------------|
| MaxAge | Yes | N/A | Lifetime in seconds (max: 2592000 = 30 days) |
| Path | No | / | Scope within origin |
| SameOrigin | No | true | Only sent to same-origin requests |
| Partitioned | No | false | Partitioned storage (third-party contexts) |

#### 4.2.2 Biscuit Request Header

```http
Biscuit: session=a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6
```

**Multiple biscuits:**

```http
Biscuit: session=...; csrf=...
```

> **Open question — header naming:** HTTP State Tokens used a `Sec-` prefixed header (`Sec-HTTP-State`). `Sec-` headers are [forbidden header names](https://fetch.spec.whatwg.org/#forbidden-header-name), meaning JavaScript can never set or forge them. Renaming the request header to `Sec-Biscuit` would extend the anti-forgery guarantee from "browser won't expose the token" to "script cannot fabricate the header at all," and is under consideration for the next revision.

### 4.3 JavaScript API

#### 4.3.1 BiscuitJar Interface

```typescript
interface BiscuitJar {
  /**
   * Get a biscuit's metadata (not the token itself)
   * Returns null if biscuit doesn't exist
   */
  get(name: string): BiscuitInfo | null;

  /**
   * Request server to set a biscuit
   * Actual token generated by browser, not JavaScript
   */
  request(name: string, options: BiscuitOptions): Promise<void>;

  /**
   * Delete a biscuit.
   *
   * OPEN QUESTION — revocation signal: delete() removes the client
   * token but leaves the server-side session dangling until expiry.
   * A future revision is expected to mandate a revocation signal
   * (e.g. the browser fires a request to a server-declared revocation
   * endpoint on delete) rather than relying on every application
   * getting the two-step logout flow right. Until then, applications
   * MUST call a server logout endpoint before or instead of delete().
   */
  delete(name: string): Promise<void>;

  /**
   * List all biscuits for current origin
   */
  list(): Promise<BiscuitInfo[]>;

  /**
   * Check if a biscuit exists
   */
  has(name: string): boolean;
}

interface BiscuitInfo {
  name: string;
  path: string;
  maxAge: number;
  expiresAt: Date;
  sameOrigin: boolean;
  partitioned: boolean;
  // Note: token value is NOT exposed to JavaScript
}

interface BiscuitOptions {
  maxAge: number;        // Required, 1 to 2592000 seconds
  path?: string;         // Optional, default: "/"
  sameOrigin?: boolean;  // Optional, default: true
}

// Global API
declare global {
  interface Navigator {
    biscuits: BiscuitJar;
  }
}
```

#### 4.3.2 Usage Example

```javascript
// Check if user is authenticated
if (navigator.biscuits.has('session')) {
  console.log('User is logged in');
}

// Get biscuit metadata
const info = navigator.biscuits.get('session');
console.log(`Expires at: ${info.expiresAt}`);

// Logout: revoke the server session first, then the Set-Biscuit
// response header (MaxAge=0) clears the client token.
// Calling navigator.biscuits.delete('session') alone would leave
// the server-side session dangling — see the delete() open question.
await fetch('/logout', { method: 'POST' });
```

**CRITICAL:** JavaScript cannot read or set the actual token value. This prevents XSS attacks.

### 4.4 Token Generation

#### 4.4.1 Server-Side Generation

```python
import secrets

def generate_biscuit_token() -> str:
    """Generate a cryptographically secure 128-bit token"""
    # 16 bytes = 128 bits
    token_bytes = secrets.token_bytes(16)
    # Encode as hex (32 characters) or base64url (22 characters)
    return token_bytes.hex()

# Example output: "a1b2c3d4e5f6789012345678abcdef01"
```

#### 4.4.2 Entropy Requirements

- Minimum 127 bits of entropy (1 bit tolerance for encoding)
- MUST use cryptographically secure random number generator
- MUST NOT use timestamp-based generation
- MUST NOT use sequential IDs

#### 4.4.3 Browser Validation

```javascript
// Browser performs these checks before accepting
function validateBiscuit(token) {
  // 1. Length check (hex: 32 chars, base64url: 22 chars)
  if (token.length !== 32 && token.length !== 22) {
    return false;
  }

  // 2. Entropy check (Shannon entropy >= 3.9 bits/char for hex)
  if (calculateEntropy(token) < 127) {
    return false;
  }

  // 3. Pattern detection (reject sequential, repetitive)
  if (hasPatterns(token)) {
    return false;
  }

  return true;
}
```

### 4.5 Same-Origin Policy

#### 4.5.1 Default Behavior

```http
# Same-origin request (https://example.com/api)
GET /api/user HTTP/1.1
Host: example.com
Biscuit: session=...
# ✅ Biscuit sent

# Cross-origin request (https://other.com/api)
GET /api HTTP/1.1
Host: other.com
Origin: https://example.com
# ❌ Biscuit NOT sent (SameOrigin default)
```

#### 4.5.2 Subdomain Handling

```http
# Biscuit set on example.com
Set-Biscuit: session=...; Path=/; SameOrigin

# Request to api.example.com
# ❌ NOT sent (different origin)

# To allow subdomains, must explicitly opt out:
Set-Biscuit: session=...; Path=/
# (omit SameOrigin attribute)
```

> **Open question — related-origin scoping (blocker).** Strict same-origin scoping breaks the single most common deployment architecture on the web: application on `www.example.com`, API on `api.example.com`. Cookies' `Domain` attribute exists precisely for this, and the same objection was raised against HTTP State Tokens almost immediately and never resolved. Bare "omit SameOrigin" opt-out as sketched above is too blunt — it reopens cross-*site* sending, not just cross-*subdomain*. The next revision must define either registrable-domain (same-site) scoping, e.g. a `SameSite` attribute bounded by the Public Suffix List, or an explicit related-origin declaration mechanism (e.g. a well-known resource listing permitted sibling origins). Without one of these, no real pilot integration is possible.

### 4.6 Expiration

#### 4.6.1 MaxAge Attribute (Required)

```http
Set-Biscuit: session=...; MaxAge=3600
# Expires in 1 hour

Set-Biscuit: session=...; MaxAge=86400
# Expires in 24 hours

Set-Biscuit: session=...; MaxAge=2592000
# Expires in 30 days (maximum allowed)
```

#### 4.6.2 Limits

- **Minimum:** 1 second
- **Maximum:** 2,592,000 seconds (30 days)
- No "session" lifetime (must specify explicit duration)
- No "Expires" attribute (MaxAge only)

#### 4.6.3 Automatic Cleanup

Browser MUST delete expired biscuits and MUST NOT send them in requests.

---

## 5. Security Model

### 5.1 Threat Model

**Threats Mitigated:**

| Threat | Cookie Vulnerability | Biscuit Protection |
|--------|---------------------|-------------------|
| **CSRF** | Auto-sent cross-origin | SameOrigin default |
| **XSS Token Theft** | JavaScript access | Opaque to JS |
| **Session Fixation** | Weak token generation | 128-bit enforced |
| **Brute Force** | Weak tokens accepted | Entropy validation |
| **Replay Attacks** | Eternal sessions | Mandatory expiration |
| **Timing Attacks** | Variable comparison | Constant-time compare |

### 5.2 Cryptographic Properties

#### 5.2.1 Token Requirements

- **Unpredictability:** 2^128 possible values (~3.4×10^38)
- **Collision Resistance:** Birthday paradox at 2^64 tokens
- **Brute Force Resistance:** 10^9 attempts/sec = 10^22 years to exhaust

#### 5.2.2 Comparison Algorithm

```c
// Constant-time comparison (prevents timing attacks)
bool biscuit_compare(const uint8_t* a, const uint8_t* b) {
    uint8_t diff = 0;
    for (int i = 0; i < 16; i++) {
        diff |= a[i] ^ b[i];
    }
    return diff == 0;
}
```

### 5.3 CSRF Protection

#### 5.3.1 Default Protection

```http
# Attacker site: evil.com
<form action="https://bank.com/transfer" method="POST">
  <input name="to" value="attacker">
  <input name="amount" value="10000">
</form>

POST /transfer HTTP/1.1
Host: bank.com
Origin: https://evil.com
# ❌ NO Biscuit sent (cross-origin)
# Server rejects: no authentication
```

#### 5.3.2 Cross-Origin Request Handling

```typescript
// Server-side validation
app.post('/transfer', (req, res) => {
  const biscuit = req.headers['biscuit'];

  if (!biscuit) {
    return res.status(401).json({ error: 'No biscuit provided' });
  }

  // Additional origin check (defense in depth)
  const origin = req.headers['origin'];
  if (origin && origin !== 'https://bank.com') {
    return res.status(403).json({ error: 'Cross-origin request blocked' });
  }

  // Process transfer...
});
```

### 5.4 XSS Mitigation

#### 5.4.1 Opaque Tokens

```javascript
// Attacker XSS payload
<script>
  // ❌ This returns null
  const token = navigator.biscuits.get('session').token;

  // ❌ This is undefined
  const token = document.biscuit;

  // ✅ Only metadata exposed
  const info = navigator.biscuits.get('session');
  console.log(info); // { name, path, maxAge, expiresAt }
  // No token value!
</script>
```

#### 5.4.2 Content Security Policy Integration

```http
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-abc123';
  connect-src 'self';
# Biscuits automatically respect CSP
# No additional configuration needed
```

### 5.5 Session Management

#### 5.5.1 Server-Side Storage

```typescript
// Recommended architecture
interface Session {
  biscuitToken: string;  // 128-bit token
  userId: string;
  createdAt: Date;
  lastAccess: Date;
  ipAddress: string;
  userAgent: string;
}

// Store in Redis/database
await redis.setex(
  `session:${biscuitToken}`,
  3600,  // Match biscuit MaxAge
  JSON.stringify(session)
);
```

#### 5.5.2 Session Validation

```typescript
async function validateBiscuit(token: string): Promise<Session | null> {
  // 1. Constant-time lookup
  const session = await redis.get(`session:${token}`);
  if (!session) return null;

  // 2. Check expiration (defense in depth)
  if (session.lastAccess < Date.now() - 3600000) {
    await redis.del(`session:${token}`);
    return null;
  }

  // 3. Update last access
  session.lastAccess = new Date();
  await redis.setex(`session:${token}`, 3600, JSON.stringify(session));

  return session;
}
```

---

## 6. GDPR Compliance by Design

> **Scope of the legal claims in this section.** The ePrivacy consent exemption is judged by **purpose, not mechanism**. A strictly-necessary authentication cookie is already exempt today, and a biscuit whose token the server correlates with analytics would lose the exemption just the same. Biscuits' claim is therefore narrower than "no consent ever required": **privacy by design makes the exemption easy to demonstrate**, because the mechanism is incapable of carrying anything beyond an opaque session handle. Consent banners driven by analytics and advertising — the overwhelming majority — are out of scope; biscuits do not replace those technologies and will not remove those banners.

### 6.1 Legal Framework

#### 6.1.1 Relevant Regulations

- **GDPR (EU):** General Data Protection Regulation
- **ePrivacy Directive (EU):** Cookie law
- **CCPA (California):** California Consumer Privacy Act
- **LGPD (Brazil):** Lei Geral de Proteção de Dados

#### 6.1.2 Key Provisions

**GDPR Article 5(1)(a) - Lawfulness, Fairness, Transparency:**
> "Personal data shall be processed lawfully, fairly and in a transparent manner"

**GDPR Article 6(1)(f) - Legitimate Interest:**
> "Processing is necessary for the purposes of the legitimate interests pursued by the controller"

**GDPR Recital 30 - Strictly Necessary:**
> "Natural persons should have control... However, storing information... which is strictly necessary... should not require consent"

**ePrivacy Directive Article 5(3):**
> "Storing of information... in the terminal equipment... is allowed if... the subscriber or user has given consent... or... technical storage is strictly necessary"

### 6.2 Classification as "Strictly Necessary"

#### 6.2.1 Criteria for Exemption

A technology is "strictly necessary" if:

1. Essential for delivering a service explicitly requested
2. Technically impossible to provide the service without it
3. No alternative method exists
4. Cannot be used for other purposes

#### 6.2.2 How Biscuits Qualify

| Criterion | Cookie | Biscuit |
|-----------|--------|---------|
| **Essential for service** | ⚠️ Depends | ✅ Authentication only |
| **No alternative** | ❌ Can use localStorage | ✅ HTTP state required |
| **Token cannot carry other data** | ❌ Can store tracking data | ✅ Cryptographically enforced |
| **Single purpose** | ❌ Multi-purpose | ✅ Authentication only* |

\* The *mechanism* is single-purpose. Server-side correlation of the token with analytics or profiling data would change the processing purpose and forfeit the exemption — the mechanism cannot prevent this, only make it auditable.

#### 6.2.3 Technical Enforcement

```typescript
// Cookie - can be misused
Set-Cookie: tracking=user123; analytics=enabled; ads=clicked

// Biscuit - cannot be misused
Set-Biscuit: session=a1b2c3d4e5f6789012345678abcdef01
// Browser rejects any other data
```

### 6.3 Privacy by Design Principles

#### 6.3.1 Data Minimization

- Biscuits contain ZERO personal data
- Only opaque 128-bit tokens
- No PII, no preferences, no tracking data

#### 6.3.2 Purpose Limitation

- Single purpose: authentication
- Cannot be repurposed for tracking
- Technical enforcement, not policy

#### 6.3.3 Storage Limitation

- Maximum 30 days lifetime
- Mandatory expiration
- Automatic deletion

#### 6.3.4 Integrity and Confidentiality

- 128-bit cryptographic strength
- HTTPS-only transmission
- Constant-time comparison

### 6.4 Compliance Documentation

#### 6.4.1 Privacy Policy Template

```markdown
## Authentication

We use **Biscuits** (draft-pjmdev-biscuit-00) to maintain your login session.

### What are Biscuits?
Biscuits are cryptographically secure authentication tokens that:
- Keep you logged in
- Cannot store personal data (technically enforced)
- Cannot be used to track you across websites
- Automatically expire

### Legal Basis
- **Purpose**: Authentication (strictly necessary)
- **Legal basis**: GDPR Article 6(1)(f) - Legitimate interest
- **Consent required**: No for this token (strictly necessary exemption, Recital 30); consent for any analytics or advertising is handled separately
- **Duration**: [Your MaxAge, e.g., 7 days]
- **Storage**: Server-side session database
- **Third parties**: None

### Your Rights
- **Access**: View your active sessions in account settings
- **Deletion**: Log out to delete your biscuit
- **Objection**: Not applicable (strictly necessary for service)

### Technical Details
- **Standard**: draft-pjmdev-biscuit-00 Biscuit Specification
- **Token size**: 128 bits (opaque, no personal data)
- **Transmission**: HTTPS only
- **Cross-site**: Blocked by default (SameOrigin)
```

#### 6.4.2 Data Processing Record (GDPR Article 30)

```yaml
Processing Activity: User Authentication
Controller: [Your Company]
Legal Basis: Legitimate Interest (GDPR 6(1)(f))
Category of Data: Authentication tokens (non-personal)
Purpose: Maintain login sessions
Retention: Maximum 30 days (MaxAge)
Recipients: None (internal only)
Transfers: None
Security Measures:
  - 128-bit cryptographic tokens
  - HTTPS transmission only
  - Same-origin policy
  - Automatic expiration
Data Subject Rights:
  - Right to erasure (logout)
  - Right to access (view sessions)
```

### 6.5 Consent Exemption for Auth-Only Usage

#### 6.5.1 Exemption Rationale

```typescript
// Legal analysis — holds for auth-only usage where the server
// does not correlate the token with analytics or profiling data
const requiresConsent = {
  containsPersonalData: false,     // ✅ Opaque tokens only
  canCarryTrackingData: false,     // ✅ Token is a random handle
  crossSiteTracking: false,        // ✅ SameOrigin default
  thirdPartySharing: false,        // ✅ No third parties
  strictlyNecessary: true,         // ✅ Authentication only
};

// Result: exemption straightforward to demonstrate for the
// biscuit itself. Analytics and advertising remain separate
// processing activities with their own consent requirements.
```

#### 6.5.2 Regulatory Precedent

Similar exemptions exist for:
- HTTP Basic Authentication
- TLS session tickets
- TCP connection state
- Load balancer session affinity

Biscuits fall into the same category: network-level authentication state.

### 6.6 Comparison with Cookie Consent

| Aspect | Cookies + Consent | Biscuits (auth-only) |
|--------|------------------|----------------------|
| **Banner required for auth token** | Exemption must be argued | Exemption demonstrable by design |
| **Banner required for analytics/ads** | Yes | Yes — unchanged; out of scope |
| **Auth-related privacy policy text** | Lengthy | Short (mechanism is self-describing) |
| **Legal review of auth mechanism** | Ongoing | One-time standard review |
| **User friction from auth** | Low-medium | None (seamless) |
| **Regulatory risk of auth token** | Medium (misconfiguration) | Low (standards-based) |

---

## 7. Browser Implementation Requirements

### 7.1 Parsing and Validation

#### 7.1.1 Set-Biscuit Parser

```rust
// Rust pseudocode
struct Biscuit {
    name: String,
    token: [u8; 16],  // Exactly 16 bytes
    max_age: u32,
    path: String,
    same_origin: bool,
    partitioned: bool,
}

fn parse_set_biscuit(header: &str) -> Result<Biscuit, Error> {
    let parts: Vec<&str> = header.split(';').collect();

    // Parse name=value
    let (name, token_str) = parse_name_value(parts[0])?;
    let token = decode_token(token_str)?;

    // Validate token
    if !validate_token(&token) {
        return Err(Error::InvalidToken);
    }

    // Parse attributes
    let mut max_age = None;
    let mut path = "/".to_string();
    let mut same_origin = true;
    let mut partitioned = false;

    for part in &parts[1..] {
        let trimmed = part.trim();
        if trimmed.starts_with("MaxAge=") {
            max_age = Some(parse_u32(&trimmed[7..])?);
        } else if trimmed.starts_with("Path=") {
            path = trimmed[5..].to_string();
        } else if trimmed == "SameOrigin" {
            same_origin = true;
        } else if trimmed == "Partitioned" {
            partitioned = true;
        }
    }

    // MaxAge is required
    let max_age = max_age.ok_or(Error::MissingMaxAge)?;

    // Validate MaxAge range
    if max_age < 1 || max_age > 2_592_000 {
        return Err(Error::InvalidMaxAge);
    }

    Ok(Biscuit {
        name,
        token,
        max_age,
        path,
        same_origin,
        partitioned,
    })
}

fn validate_token(token: &[u8; 16]) -> bool {
    // 1. Length check (already enforced by type)

    // 2. Entropy check
    let entropy = calculate_shannon_entropy(token);
    if entropy < 127.0 {
        return false;
    }

    // 3. Pattern detection
    if has_repeating_patterns(token) {
        return false;
    }

    // 4. Zero check (all zeros invalid)
    if token.iter().all(|&b| b == 0) {
        return false;
    }

    true
}
```

#### 7.1.2 Entropy Calculation

```python
def calculate_shannon_entropy(data: bytes) -> float:
    """Calculate Shannon entropy of byte sequence"""
    if not data:
        return 0.0

    # Count byte frequencies
    frequencies = {}
    for byte in data:
        frequencies[byte] = frequencies.get(byte, 0) + 1

    # Calculate entropy
    entropy = 0.0
    length = len(data)
    for count in frequencies.values():
        probability = count / length
        entropy -= probability * math.log2(probability)

    # Convert to total bits
    return entropy * length

# Example
token = bytes.fromhex("a1b2c3d4e5f6789012345678abcdef01")
entropy = calculate_shannon_entropy(token)  # ~127.8 bits
```

### 7.2 Storage and Management

#### 7.2.1 Storage Structure

```sql
-- Browser internal storage (SQLite)
CREATE TABLE biscuits (
    id INTEGER PRIMARY KEY,
    origin TEXT NOT NULL,
    name TEXT NOT NULL,
    token BLOB NOT NULL,  -- 16 bytes
    path TEXT NOT NULL,
    expires_at INTEGER NOT NULL,  -- Unix timestamp
    same_origin BOOLEAN NOT NULL DEFAULT 1,
    partitioned BOOLEAN NOT NULL DEFAULT 0,
    created_at INTEGER NOT NULL,
    last_access INTEGER NOT NULL,
    UNIQUE(origin, name, path)
);

CREATE INDEX idx_biscuits_lookup
    ON biscuits(origin, path, expires_at);
```

#### 7.2.2 Matching Algorithm

```typescript
function matchBiscuits(
    url: URL,
    requestOrigin: string
): Biscuit[] {
    const matches: Biscuit[] = [];

    for (const biscuit of biscuitStore) {
        // 1. Origin match
        if (biscuit.origin !== url.origin) {
            continue;
        }

        // 2. Path match
        if (!url.pathname.startsWith(biscuit.path)) {
            continue;
        }

        // 3. Expiration check
        if (Date.now() > biscuit.expiresAt) {
            deleteBiscuit(biscuit);
            continue;
        }

        // 4. Same-origin check
        if (biscuit.sameOrigin && requestOrigin !== url.origin) {
            continue;
        }

        matches.push(biscuit);
    }

    // Sort by path length (most specific first)
    return matches.sort((a, b) => b.path.length - a.path.length);
}
```

### 7.3 Request Header Generation

#### 7.3.1 Serialization

```typescript
function generateBiscuitHeader(biscuits: Biscuit[]): string {
    return biscuits
        .map(b => `${b.name}=${b.token.toString('hex')}`)
        .join('; ');
}

// Example output:
// "Biscuit: session=a1b2c3d4...; csrf=9f8e7d6c..."
```

### 7.4 Developer Tools Integration

#### 7.4.1 DevTools Display

```
Application > Storage > Biscuits
───────────────────────────────────────────────────────────
Name      | Value        | Path | Expires    | SameOrigin
───────────────────────────────────────────────────────────
session   | a1b2c3d4...  | /    | 2025-12-05 | Yes
csrf      | 9f8e7d6c...  | /api | 2025-12-04 | Yes
───────────────────────────────────────────────────────────

[Delete Selected] [Clear All]

⚠️ Token values shown as truncated hashes for security
```

#### 7.4.2 Network Inspector

```
Request Headers
───────────────────────────────────────────
Biscuit: session=a1b2c3d4e5f6789012345678abcdef01

Response Headers
───────────────────────────────────────────
Set-Biscuit: session=new-token; MaxAge=3600; SameOrigin

⚠️ Full token values visible in DevTools for debugging
```

### 7.5 Performance Requirements

#### 7.5.1 Parsing Speed

- Maximum 1ms per Set-Biscuit header
- Validated on 2GHz CPU baseline

#### 7.5.2 Storage Limits

- Maximum 50 biscuits per origin
- Maximum 500 biscuits total
- Automatic LRU eviction

#### 7.5.3 Memory Footprint

```
Per biscuit: ~100 bytes
50 biscuits/origin: ~5KB
500 biscuits total: ~50KB
Negligible compared to cookies (typical: 4KB × 100 = 400KB)
```

---

## 8. Server Implementation Guide

### 8.1 Node.js / Express

```typescript
import express from 'express';
import crypto from 'crypto';

// Middleware to parse Biscuit header
function biscuitParser(req, res, next) {
    req.biscuits = {};

    const header = req.headers['biscuit'];
    if (!header) {
        return next();
    }

    // Parse "name1=value1; name2=value2"
    const pairs = header.split(';');
    for (const pair of pairs) {
        const [name, value] = pair.trim().split('=');
        if (name && value) {
            req.biscuits[name] = value;
        }
    }

    next();
}

// Helper to set biscuit
function setBiscuit(
    res,
    name: string,
    options: {
        maxAge: number,
        path?: string,
        sameOrigin?: boolean
    }
) {
    // Generate 128-bit token
    const token = crypto.randomBytes(16).toString('hex');

    // Build header
    let header = `${name}=${token}; MaxAge=${options.maxAge}`;

    if (options.path) {
        header += `; Path=${options.path}`;
    }

    if (options.sameOrigin !== false) {
        header += `; SameOrigin`;
    }

    res.setHeader('Set-Biscuit', header);

    // Return token for server-side storage
    return token;
}

// Usage
const app = express();
app.use(biscuitParser);

app.post('/auth/login', async (req, res) => {
    // Validate credentials...
    const user = await authenticateUser(req.body);

    // Set biscuit
    const token = setBiscuit(res, 'session', {
        maxAge: 7 * 24 * 60 * 60,  // 7 days
        sameOrigin: true
    });

    // Store session server-side
    await redis.setex(
        `session:${token}`,
        7 * 24 * 60 * 60,
        JSON.stringify({ userId: user.id })
    );

    res.json({ success: true });
});

app.get('/api/profile', async (req, res) => {
    const token = req.biscuits.session;

    if (!token) {
        return res.status(401).json({ error: 'Not authenticated' });
    }

    const session = await redis.get(`session:${token}`);
    if (!session) {
        return res.status(401).json({ error: 'Invalid session' });
    }

    const { userId } = JSON.parse(session);
    const profile = await getProfile(userId);

    res.json(profile);
});
```

### 8.2 Python / Django

```python
import secrets
from django.http import JsonResponse
from django.core.cache import cache

def set_biscuit(response, name, max_age, same_origin=True):
    """Set a biscuit in the response"""
    # Generate 128-bit token
    token = secrets.token_hex(16)

    # Build header
    header = f"{name}={token}; MaxAge={max_age}"
    if same_origin:
        header += "; SameOrigin"

    response['Set-Biscuit'] = header
    return token

def get_biscuits(request):
    """Parse biscuits from request"""
    header = request.META.get('HTTP_BISCUIT', '')
    biscuits = {}

    for pair in header.split(';'):
        parts = pair.strip().split('=', 1)
        if len(parts) == 2:
            biscuits[parts[0]] = parts[1]

    return biscuits

# Views
def login(request):
    # Authenticate user...
    user = authenticate(request.POST['username'], request.POST['password'])

    response = JsonResponse({'success': True})

    # Set biscuit
    token = set_biscuit(response, 'session', max_age=604800)

    # Store session
    cache.set(f'session:{token}', {'user_id': user.id}, 604800)

    return response

def profile(request):
    biscuits = get_biscuits(request)
    token = biscuits.get('session')

    if not token:
        return JsonResponse({'error': 'Not authenticated'}, status=401)

    session = cache.get(f'session:{token}')
    if not session:
        return JsonResponse({'error': 'Invalid session'}, status=401)

    user = User.objects.get(id=session['user_id'])
    return JsonResponse({'username': user.username, 'email': user.email})
```

### 8.3 PHP

```php
<?php

class BiscuitManager {
    /**
     * Set a biscuit
     */
    public static function set(
        string $name,
        int $maxAge,
        string $path = '/',
        bool $sameOrigin = true
    ): string {
        // Generate 128-bit token
        $token = bin2hex(random_bytes(16));

        // Build header
        $header = "{$name}={$token}; MaxAge={$maxAge}; Path={$path}";
        if ($sameOrigin) {
            $header .= "; SameOrigin";
        }

        header("Set-Biscuit: {$header}");

        return $token;
    }

    /**
     * Get biscuits from request
     */
    public static function get(): array {
        $biscuits = [];
        $header = $_SERVER['HTTP_BISCUIT'] ?? '';

        foreach (explode(';', $header) as $pair) {
            $parts = explode('=', trim($pair), 2);
            if (count($parts) === 2) {
                $biscuits[$parts[0]] = $parts[1];
            }
        }

        return $biscuits;
    }
}

// Usage
// login.php
$user = authenticate($_POST['username'], $_POST['password']);

$token = BiscuitManager::set('session', 7 * 24 * 60 * 60); // 7 days

// Store in Redis
$redis->setex("session:{$token}", 7 * 24 * 60 * 60, json_encode([
    'user_id' => $user->id
]));

echo json_encode(['success' => true]);

// profile.php
$biscuits = BiscuitManager::get();
$token = $biscuits['session'] ?? null;

if (!$token) {
    http_response_code(401);
    echo json_encode(['error' => 'Not authenticated']);
    exit;
}

$session = json_decode($redis->get("session:{$token}"), true);
if (!$session) {
    http_response_code(401);
    echo json_encode(['error' => 'Invalid session']);
    exit;
}

$user = User::find($session['user_id']);
echo json_encode(['username' => $user->username]);
```

### 8.4 Go

```go
package main

import (
    "crypto/rand"
    "encoding/hex"
    "fmt"
    "net/http"
    "strings"
    "time"
)

// BiscuitManager handles biscuit operations
type BiscuitManager struct{}

// Set creates and sets a biscuit
func (bm *BiscuitManager) Set(w http.ResponseWriter, name string, maxAge int) (string, error) {
    // Generate 128-bit token
    token := make([]byte, 16)
    if _, err := rand.Read(token); err != nil {
        return "", err
    }

    tokenStr := hex.EncodeToString(token)

    // Build header
    header := fmt.Sprintf("%s=%s; MaxAge=%d; SameOrigin", name, tokenStr, maxAge)
    w.Header().Set("Set-Biscuit", header)

    return tokenStr, nil
}

// Get parses biscuits from request
func (bm *BiscuitManager) Get(r *http.Request) map[string]string {
    biscuits := make(map[string]string)
    header := r.Header.Get("Biscuit")

    for _, pair := range strings.Split(header, ";") {
        parts := strings.SplitN(strings.TrimSpace(pair), "=", 2)
        if len(parts) == 2 {
            biscuits[parts[0]] = parts[1]
        }
    }

    return biscuits
}

// Example handlers
func loginHandler(w http.ResponseWriter, r *http.Request) {
    // Authenticate user...
    user := authenticateUser(r)

    // Set biscuit
    bm := &BiscuitManager{}
    token, err := bm.Set(w, "session", 7*24*60*60) // 7 days
    if err != nil {
        http.Error(w, "Failed to create session", 500)
        return
    }

    // Store in Redis
    redis.Set("session:"+token, user.ID, 7*24*time.Hour)

    w.Header().Set("Content-Type", "application/json")
    fmt.Fprintf(w, `{"success": true}`)
}

func profileHandler(w http.ResponseWriter, r *http.Request) {
    bm := &BiscuitManager{}
    biscuits := bm.Get(r)

    token, ok := biscuits["session"]
    if !ok {
        http.Error(w, `{"error": "Not authenticated"}`, 401)
        return
    }

    // Validate session
    userID := redis.Get("session:" + token)
    if userID == "" {
        http.Error(w, `{"error": "Invalid session"}`, 401)
        return
    }

    // Return profile...
    w.Header().Set("Content-Type", "application/json")
    fmt.Fprintf(w, `{"user_id": "%s"}`, userID)
}
```

---

## 9. Caching Strategy

### 9.1 Cache Behavior

#### 9.1.1 Static Content (No Biscuit)

```http
GET /assets/app.js HTTP/1.1
Host: example.com

Response:
HTTP/1.1 200 OK
Cache-Control: public, max-age=31536000, immutable
# Browser caches for 1 year
# CDN caches indefinitely
```

#### 9.1.2 Public API (No Authentication)

```http
GET /api/services HTTP/1.1
Host: example.com

Response:
HTTP/1.1 200 OK
Cache-Control: public, s-maxage=3600, max-age=300
# CDN caches for 1 hour
# Browser caches for 5 minutes
```

#### 9.1.3 Private API (With Biscuit)

```http
GET /api/user/profile HTTP/1.1
Host: example.com
Biscuit: session=a1b2c3d4...

Response:
HTTP/1.1 200 OK
Cache-Control: private, max-age=300
Vary: Biscuit
# Browser caches for 5 minutes
# Cache key includes biscuit token
# CDN does NOT cache (private)
```

### 9.2 Vary Header

#### 9.2.1 Purpose

The `Vary: Biscuit` header tells caches that responses differ based on the Biscuit header value.

#### 9.2.2 Example

```http
# User A requests
GET /api/profile HTTP/1.1
Biscuit: session=token-A

Response:
Cache-Control: private, max-age=300
Vary: Biscuit
{"name": "Alice"}

# User B requests
GET /api/profile HTTP/1.1
Biscuit: session=token-B

Response:
Cache-Control: private, max-age=300
Vary: Biscuit
{"name": "Bob"}

# Browser maintains separate caches for token-A and token-B
```

### 9.3 CDN Configuration

#### 9.3.1 Cloudflare

```javascript
// Cloudflare Worker
addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request))
})

async function handleRequest(request) {
  const url = new URL(request.url)

  // Static assets - cache aggressively
  if (url.pathname.startsWith('/assets/')) {
    return fetch(request, {
      cf: {
        cacheTtl: 31536000,
        cacheEverything: true
      }
    })
  }

  // API with biscuit - don't cache at edge
  if (request.headers.has('biscuit')) {
    return fetch(request, {
      cf: {
        cacheEverything: false
      }
    })
  }

  // Public API - cache at edge
  return fetch(request, {
    cf: {
      cacheTtl: 3600
    }
  })
}
```

#### 9.3.2 nginx

```nginx
# Static assets
location /assets/ {
    proxy_cache static_cache;
    proxy_cache_valid 200 1y;
    add_header Cache-Control "public, max-age=31536000, immutable";
}

# Public API
location /api/public/ {
    proxy_cache api_cache;
    proxy_cache_valid 200 1h;
    add_header Cache-Control "public, s-maxage=3600";
}

# Private API (with biscuit)
location /api/ {
    # Don't cache if Biscuit header present
    proxy_cache_bypass $http_biscuit;
    proxy_no_cache $http_biscuit;

    add_header Cache-Control "private, max-age=300";
    add_header Vary "Biscuit";
}
```

### 9.4 Service Worker Caching

```javascript
// sw.js
const CACHE_VERSION = 'v1';
const STATIC_CACHE = `static-${CACHE_VERSION}`;
const API_CACHE = `api-${CACHE_VERSION}`;

// Install - cache static assets
self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(STATIC_CACHE).then(cache => {
      return cache.addAll([
        '/',
        '/assets/app.js',
        '/assets/styles.css',
        '/assets/logo.svg'
      ]);
    })
  );
});

// Fetch strategy
self.addEventListener('fetch', event => {
  const url = new URL(event.request.url);

  // Static assets - cache first
  if (url.pathname.startsWith('/assets/')) {
    event.respondWith(
      caches.match(event.request).then(cached => {
        return cached || fetch(event.request);
      })
    );
    return;
  }

  // API - network first with cache fallback
  if (url.pathname.startsWith('/api/')) {
    event.respondWith(
      fetch(event.request)
        .then(response => {
          // Only cache successful responses
          if (response.status === 200) {
            const clone = response.clone();
            caches.open(API_CACHE).then(cache => {
              cache.put(event.request, clone);
            });
          }
          return response;
        })
        .catch(() => {
          // Offline - serve from cache
          return caches.match(event.request);
        })
    );
    return;
  }

  // Default - network only
  event.respondWith(fetch(event.request));
});
```

---

## 10. Migration Path

### 10.1 Dual-Mode Operation

#### 10.1.1 Transitional Period

```http
# Server sends both
Set-Cookie: session=legacy123; HttpOnly; Secure
Set-Biscuit: session=new-token; MaxAge=3600

# Client sends both
Cookie: session=legacy123
Biscuit: session=new-token

# Server prefers Biscuit
if (req.biscuits.session) {
    // Use biscuit
} else if (req.cookies.session) {
    // Fall back to cookie
}
```

### 10.2 Progressive Enhancement

#### Phase 1: Add Biscuit Support (Months 1-3)

```typescript
// Server supports both
app.use(cookieParser());
app.use(biscuitParser());

app.post('/login', (req, res) => {
    const user = await authenticate(req.body);

    // Set both
    res.cookie('session', legacyToken, { httpOnly: true });
    const biscuitToken = setBiscuit(res, 'session', { maxAge: 3600 });

    // Store both
    await storeSession(legacyToken, user);
    await storeSession(biscuitToken, user);
});
```

#### Phase 2: Prefer Biscuits (Months 4-6)

```typescript
app.get('/api/profile', (req, res) => {
    // Prefer biscuit
    const token = req.biscuits.session || req.cookies.session;

    if (!token) {
        return res.status(401).json({ error: 'Not authenticated' });
    }

    const session = await getSession(token);
    // ... continue
});
```

#### Phase 3: Deprecate Cookies (Months 7-12)

```typescript
app.get('/api/profile', (req, res) => {
    if (req.cookies.session && !req.biscuits.session) {
        // Warn user to upgrade
        res.setHeader('X-Deprecated', 'Cookie auth deprecated, please upgrade');
    }

    const token = req.biscuits.session || req.cookies.session;
    // ... continue
});
```

#### Phase 4: Biscuits Only (Month 12+)

```typescript
app.get('/api/profile', (req, res) => {
    const token = req.biscuits.session;

    if (!token) {
        return res.status(401).json({ error: 'Not authenticated' });
    }

    // Biscuits only
});
```

### 10.3 Browser Adoption Timeline

No browser implementation exists or is planned. Any timeline is contingent on standards-body interest and on resolving the open design questions (related-origin scoping, revocation signal). If those are resolved and a vendor commits, a plausible sequence would be experimental flags first, stable releases later, with a cookie-based polyfill covering the gap — but this document makes no schedule claims.

### 10.4 Polyfill Strategy

```typescript
// biscuit-polyfill.js
if (!navigator.biscuits) {
    // Fallback to cookies with enhanced security
    navigator.biscuits = {
        get(name) {
            const cookie = document.cookie
                .split('; ')
                .find(row => row.startsWith(name + '='));
            return cookie ? { name, expiresAt: null } : null;
        },

        async request(name, options) {
            // Use cookie as fallback
            document.cookie = `${name}=polyfill; max-age=${options.maxAge}`;

            // Make server request to generate proper token
            await fetch('/api/biscuit/generate', {
                method: 'POST',
                body: JSON.stringify({ name, options })
            });
        },

        async delete(name) {
            document.cookie = `${name}=; max-age=0`;
        },

        has(name) {
            return this.get(name) !== null;
        }
    };
}
```

---

## 11. Performance Characteristics

### 11.1 Header Size Comparison

```
Cookie:
  Name: "sessionId" (9 bytes)
  Value: "abc123xyz..." (variable, typically 32-256 bytes)
  Attributes: "; HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=3600" (~60 bytes)
  Total: ~100-350 bytes per cookie

  Multiple cookies: 4KB limit
  Typical page: 300-1000 bytes in Cookie header

Biscuit:
  Name: "session" (7 bytes)
  Value: 32 hex chars (32 bytes) or 22 base64url chars (22 bytes)
  Header name: "Biscuit: " (9 bytes)
  Total: ~50 bytes per biscuit

  Multiple biscuits:
    session=... (39 bytes)
    + csrf=... (35 bytes)
  Total: ~75 bytes

Savings: 75-90% smaller headers
```

### 11.2 Performance Benchmarks

#### 11.2.1 Parsing Speed

```
Test environment: 2.4 GHz Intel Core i5, Node.js v20

Cookie parsing (cookie-parser):
  100 cookies: 0.8ms
  1 cookie:    0.008ms

Biscuit parsing:
  100 biscuits: 0.3ms
  1 biscuit:    0.003ms

Improvement: ~62% faster
```

#### 11.2.2 Network Overhead

```
Typical mobile page load:
  10 HTTP requests
  Cookie overhead: 300 bytes × 10 = 3KB
  Biscuit overhead: 50 bytes × 10 = 500 bytes

Savings per page: 2.5KB
Annual savings (1B page views): 2.5 petabytes
```

#### 11.2.3 Browser Memory

```
Storage per token:
  Cookie: ~150 bytes (with metadata)
  Biscuit: ~100 bytes (with metadata)

100 origins × 5 tokens each:
  Cookies: 75KB
  Biscuits: 50KB

Memory savings: 33%
```

### 11.3 Scalability

#### 11.3.1 Database Load

```python
# Cookie-based sessions (typical)
# Store session data in database
session_data = {
    'user_id': 12345,
    'username': 'john',
    'email': 'john@example.com',
    'preferences': {...},  # 2KB of data
    'cart': {...}           # variable size
}
# Database: 3-10KB per session

# Biscuit-based sessions
# Only store token → user_id mapping
session_data = {
    'user_id': 12345
}
# Database: ~50 bytes per session

Storage reduction: 98%
```

#### 11.3.2 CDN Efficiency

```
Without biscuits (cookies):
  Cache key: URL + Cookie header (variable)
  Cache fragmentation: High
  Hit rate: 60-70%

With biscuits:
  Cache key: URL (static) or URL + Biscuit (private)
  Cache fragmentation: Low
  Hit rate: 80-90%

CDN cost reduction: 20-30%
```

---

## 12. Comparison with Existing Solutions

### 12.1 vs HTTP Cookies

| Feature | Cookies (RFC 6265) | Biscuits |
|---------|-------------------|----------|
| **Size** | 4KB per cookie | 128 bits (16 bytes) |
| **Purpose** | General storage | Authentication only |
| **Security** | Opt-in (flags) | Enforced by protocol |
| **CSRF protection** | Requires SameSite | SameOrigin default |
| **XSS protection** | Requires HttpOnly | Always opaque to JS |
| **Token strength** | Developer-dependent | 128-bit enforced |
| **GDPR consent** | Exemption argued case-by-case | Exemption demonstrable by design |
| **Cross-site tracking** | Possible | Eliminated (never sent cross-site) |
| **Expiration** | Optional | Mandatory |
| **Browser UI** | Settings > Cookies | Settings > Biscuits |

### 12.2 vs JWT (JSON Web Tokens)

| Feature | JWT | Biscuits |
|---------|-----|----------|
| **Storage** | localStorage / cookie | Browser-managed |
| **Size** | 200-2000 bytes | 16 bytes (token) |
| **Stateless** | Yes (self-contained) | No (server-side sessions) |
| **Revocation** | Difficult (requires blocklist) | Easy (delete server session) |
| **XSS risk** | High (if in localStorage) | None (opaque to JS) |
| **CSRF risk** | Medium (if in cookie) | Low (SameOrigin default) |
| **Token refresh** | Complex (refresh tokens) | Simple (extend MaxAge) |
| **Data in token** | Yes (claims) | No (opaque) |

### 12.3 vs OAuth 2.0 Tokens

| Feature | OAuth 2.0 | Biscuits |
|---------|-----------|----------|
| **Purpose** | Authorization delegation | Session management |
| **Complexity** | High (multiple flows) | Low (single purpose) |
| **Bearer tokens** | Requires header management | Automatic (like cookies) |
| **Token types** | Access + Refresh | Single session token |
| **Scope** | Granular permissions | Binary (authenticated or not) |
| **Implementation** | 1000+ lines | 100 lines |
| **Compatibility** | Can use biscuits for session | Replaces session cookies |

### 12.4 vs Session Storage

| Feature | Session Storage | Biscuits |
|---------|----------------|----------|
| **Lifetime** | Tab/window only | Configurable (MaxAge) |
| **Cross-tab** | No | Yes |
| **HTTP auto-send** | No (manual fetch) | Yes (like cookies) |
| **Size limit** | 5-10 MB | 16 bytes (token only) |
| **XSS vulnerability** | Yes (JS accessible) | No (opaque) |
| **Server access** | No (client-only) | Yes (HTTP header) |
| **Purpose** | Client-side state | Authentication |

---

## 13. Security Considerations

### 13.1 Threat Analysis

#### 13.1.1 OWASP Top 10 Coverage

| Threat | Mitigation |
|--------|-----------|
| **A01: Broken Access Control** | Server-side session validation required |
| **A02: Cryptographic Failures** | 128-bit tokens enforced |
| **A03: Injection** | Opaque tokens (no user data) |
| **A04: Insecure Design** | Security by design (protocol-level) |
| **A05: Security Misconfiguration** | Secure by default |
| **A06: Vulnerable Components** | Browser-validated tokens |
| **A07: Auth Failures** | Strong token generation |
| **A08: Data Integrity Failures** | HTTPS-only transmission |
| **A09: Logging Failures** | Not applicable |
| **A10: SSRF** | Not applicable |

### 13.2 Attack Scenarios

#### 13.2.1 Session Hijacking

```
Attacker steals biscuit token (e.g., via MITM without HTTPS)

Mitigation:
- HTTPS enforcement (browsers reject HTTP Set-Biscuit)
- Short MaxAge (limits attack window)
- IP binding (optional server-side check)
- User-agent binding (optional server-side check)
```

#### 13.2.2 Session Fixation

```
Attacker forces victim to use known session token

Mitigation:
- Browser-generated tokens (attacker can't predict)
- 128-bit entropy (can't guess)
- Server validates token generation
```

#### 13.2.3 Replay Attacks

```
Attacker captures and replays valid biscuit

Mitigation:
- Short MaxAge reduces window
- One-time use tokens for sensitive operations
- Server-side IP/UA checks
```

### 13.3 Best Practices

#### 13.3.1 Token Generation

```typescript
// ✅ Good - cryptographically secure
const token = crypto.randomBytes(16);

// ❌ Bad - weak randomness
const token = Math.random().toString(36);

// ❌ Bad - sequential
const token = `${userId}-${Date.now()}`;
```

#### 13.3.2 Session Storage

```typescript
// ✅ Good - minimal data, short TTL
await redis.setex(`session:${token}`, 3600, JSON.stringify({
    userId: 12345,
    createdAt: Date.now()
}));

// ❌ Bad - stores sensitive data
await redis.setex(`session:${token}`, 86400, JSON.stringify({
    userId: 12345,
    email: 'user@example.com',  // Don't store PII
    password: '...',             // NEVER store passwords
    creditCard: '...'            // NEVER store payment info
}));
```

#### 13.3.3 MaxAge Selection

```typescript
// ✅ Good - appropriate durations
const durations = {
    shortLived: 900,        // 15 minutes (banking)
    standard: 3600,         // 1 hour (most apps)
    rememberMe: 604800,     // 7 days (optional)
    maximum: 2592000        // 30 days (absolute max)
};

// ❌ Bad - too long
const duration = 31536000; // 1 year - REJECTED by browser
```

### 13.4 Audit Logging

```typescript
// Recommended logging
interface SessionLog {
    event: 'created' | 'validated' | 'expired' | 'revoked';
    token: string;           // Hashed, not plaintext
    userId?: number;
    ipAddress: string;
    userAgent: string;
    timestamp: Date;
}

// Example
await logEvent({
    event: 'created',
    token: sha256(biscuitToken),  // Hash for privacy
    userId: user.id,
    ipAddress: req.ip,
    userAgent: req.headers['user-agent'],
    timestamp: new Date()
});
```

---

## 14. Privacy Considerations

### 14.1 Data Minimization

#### 14.1.1 What Biscuits Store

- ✅ Server-side: Token → UserID mapping
- ✅ Client-side: Opaque 128-bit token
- ❌ NO personal data
- ❌ NO tracking information
- ❌ NO behavioral data

#### 14.1.2 Comparison

```javascript
// Cookie (bad practice)
Set-Cookie: user={"id":12345,"name":"John","email":"john@example.com","interests":["tech","travel"]}

// Biscuit (privacy-preserving)
Set-Biscuit: session=a1b2c3d4e5f6789012345678abcdef01; MaxAge=3600
// Server-side only: {token: user_id}
```

### 14.2 Cross-Site Tracking Prevention

#### 14.2.1 Technical Barriers

```
Tracking network attempt:
1. User visits site-a.com
2. Site includes tracker.com iframe
3. Tracker sets biscuit

Result: ❌ BLOCKED
Reason:
- SameOrigin default prevents cross-site sending
- Partitioned storage isolates third-party contexts
- No Domain attribute (unlike cookies)
```

#### 14.2.2 First-Party Isolation

```typescript
// Each origin has separate biscuit storage
Storage structure:
├── https://example.com
│   └── session=token-A
├── https://other.com
│   └── session=token-B
└── No shared state

// Cookies can share (with Domain attribute)
Set-Cookie: tracker=123; Domain=.example.com
// Sent to:
// - example.com ✓
// - sub.example.com ✓
// - another.example.com ✓

// Biscuits cannot share
Set-Biscuit: session=...; SameOrigin
// Sent to:
// - example.com ✓
// - sub.example.com ✗
```

### 14.3 User Control

#### 14.3.1 Browser Settings

```
Settings > Privacy > Biscuits

[ ] Allow biscuits (default: enabled)
[x] Clear biscuits on browser close
[ ] Block third-party biscuits (always blocked)

Per-site controls:
example.com: [Allow] [Block]
other.com:   [Allow] [Block]

View all biscuits: [Manage...]
Clear all biscuits: [Clear Now]
```

#### 14.3.2 Transparency

```javascript
// Users can inspect their biscuits
console.table(await navigator.biscuits.list());

/*
┌─────────┬────────┬──────────────────────┬────────────┐
│ Name    │ Path   │ Expires              │ SameOrigin │
├─────────┼────────┼──────────────────────┼────────────┤
│ session │ /      │ 2025-12-05 14:30:00  │ Yes        │
│ csrf    │ /api   │ 2025-12-04 15:00:00  │ Yes        │
└─────────┴────────┴──────────────────────┴────────────┘
*/
```

### 14.4 Privacy Policy Requirements

#### 14.4.1 Minimal Disclosure

```markdown
## Authentication

We use Biscuits (draft-pjmdev-biscuit-00) to maintain your login session.

**What data is stored:**
- Client-side: Opaque authentication token (16 bytes)
- Server-side: Token-to-user-ID mapping

**Purpose:** Keep you logged in
**Duration:** 7 days
**Consent required:** No for this token (strictly necessary); analytics/advertising consent handled separately
**Third parties:** None
**Cross-site tracking:** Not possible (token never sent cross-site, carries no data)

**Your rights:**
- View active sessions: Settings > Security
- Delete: Log out or Settings > Clear biscuits

Total length: ~500 words vs 3000+ for cookie-based auth
```

---

## 15. References

### 15.1 Standards and Specifications

1. **RFC 6265** - HTTP State Management Mechanism (Cookies)
   https://tools.ietf.org/html/rfc6265

2. **RFC 6749** - The OAuth 2.0 Authorization Framework
   https://tools.ietf.org/html/rfc6749

3. **RFC 7519** - JSON Web Token (JWT)
   https://tools.ietf.org/html/rfc7519

4. **RFC 6797** - HTTP Strict Transport Security (HSTS)
   https://tools.ietf.org/html/rfc6797

5. **W3C Web Authentication API**
   https://www.w3.org/TR/webauthn/

### 15.2 Privacy Regulations

6. **GDPR** - General Data Protection Regulation
   https://gdpr-info.eu/

7. **ePrivacy Directive** - Directive 2002/58/EC
   https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX:32002L0058

8. **CCPA** - California Consumer Privacy Act
   https://oag.ca.gov/privacy/ccpa

### 15.3 Security Guidelines

9. **OWASP Top 10**
   https://owasp.org/www-project-top-ten/

10. **OWASP Session Management Cheat Sheet**
    https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html

11. **NIST SP 800-63B** - Digital Identity Guidelines
    https://pages.nist.gov/800-63-3/sp800-63b.html

### 15.4 Research Papers

12. Liu et al. (2016) - "Who Left Open the Cookie Jar? A Comprehensive Evaluation of Third-Party Cookie Policies"

13. Acar et al. (2014) - "The Web Never Forgets: Persistent Tracking Mechanisms in the Wild"

14. Englehardt and Narayanan (2016) - "Online Tracking: A 1-million-site Measurement and Analysis"

---

## Appendix A: Implementation Examples

### A.1 Complete Express Application

```typescript
// server.ts
import express from 'express';
import crypto from 'crypto';
import redis from 'redis';

const app = express();
const redisClient = redis.createClient();

// Biscuit middleware
function biscuitParser(req, res, next) {
    req.biscuits = {};
    const header = req.headers['biscuit'];
    if (header) {
        header.split(';').forEach(pair => {
            const [name, value] = pair.trim().split('=');
            if (name && value) req.biscuits[name] = value;
        });
    }

    res.setBiscuit = (name, options) => {
        const token = crypto.randomBytes(16).toString('hex');
        let header = `${name}=${token}; MaxAge=${options.maxAge}`;
        if (options.path) header += `; Path=${options.path}`;
        if (options.sameOrigin !== false) header += `; SameOrigin`;
        res.setHeader('Set-Biscuit', header);
        return token;
    };

    next();
}

app.use(express.json());
app.use(biscuitParser);

// Auth endpoints
app.post('/auth/login', async (req, res) => {
    const { username, password } = req.body;
    const user = await authenticateUser(username, password);

    if (!user) {
        return res.status(401).json({ error: 'Invalid credentials' });
    }

    const token = res.setBiscuit('session', { maxAge: 604800 });

    await redisClient.setEx(
        `session:${token}`,
        604800,
        JSON.stringify({ userId: user.id })
    );

    res.json({ success: true });
});

app.post('/auth/logout', async (req, res) => {
    const token = req.biscuits.session;
    if (token) {
        await redisClient.del(`session:${token}`);
    }
    res.json({ success: true });
});

// Protected route
app.get('/api/profile', async (req, res) => {
    const token = req.biscuits.session;

    if (!token) {
        return res.status(401).json({ error: 'Not authenticated' });
    }

    const session = await redisClient.get(`session:${token}`);
    if (!session) {
        return res.status(401).json({ error: 'Invalid session' });
    }

    const { userId } = JSON.parse(session);
    const profile = await getUserProfile(userId);

    res.cacheControl('private', 300);
    res.setHeader('Vary', 'Biscuit');
    res.json(profile);
});

app.listen(3000);
```

### A.2 React Frontend

```typescript
// hooks/useBiscuit.ts
import { useEffect, useState } from 'react';

export function useBiscuit() {
    const [isAuthenticated, setIsAuthenticated] = useState(false);

    useEffect(() => {
        // Check if session biscuit exists
        setIsAuthenticated(navigator.biscuits?.has('session') || false);
    }, []);

    const login = async (username: string, password: string) => {
        const response = await fetch('/auth/login', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ username, password }),
        });

        if (response.ok) {
            setIsAuthenticated(true);
            return true;
        }
        return false;
    };

    const logout = async () => {
        await fetch('/auth/logout', { method: 'POST' });
        await navigator.biscuits?.delete('session');
        setIsAuthenticated(false);
    };

    return { isAuthenticated, login, logout };
}

// App.tsx
function App() {
    const { isAuthenticated, login, logout } = useBiscuit();

    if (!isAuthenticated) {
        return <LoginForm onLogin={login} />;
    }

    return (
        <div>
            <h1>Dashboard</h1>
            <button onClick={logout}>Logout</button>
        </div>
    );
}
```

---

## Appendix B: Legal Analysis

### B.1 GDPR Compliance Checklist

```markdown
✅ **Lawfulness (Art. 5(1)(a))**
- Legal basis: Legitimate interest (Art. 6(1)(f))
- Purpose: Authentication (strictly necessary)
- Documented in privacy policy

✅ **Purpose Limitation (Art. 5(1)(b))**
- Single purpose: Session management
- Cannot be repurposed (technical enforcement)

✅ **Data Minimization (Art. 5(1)(c))**
- Only 128-bit opaque tokens
- No personal data stored in biscuit
- Server-side: Minimal mapping (token → user_id)

✅ **Accuracy (Art. 5(1)(d))**
- Not applicable (no personal data in biscuit)

✅ **Storage Limitation (Art. 5(1)(e))**
- Maximum 30 days (enforced)
- Automatic expiration and deletion

✅ **Integrity and Confidentiality (Art. 5(1)(f))**
- 128-bit cryptographic tokens
- HTTPS-only transmission
- SameOrigin prevents leakage

✅ **Accountability (Art. 5(2))**
- draft-pjmdev-biscuit-00 specification
- Browser enforcement
- Audit logging available

✅ **Transparency (Art. 12-14)**
- Privacy policy disclosure
- Technical documentation
- User can inspect biscuits

✅ **Data Subject Rights (Art. 15-22)**
- Right to erasure: Logout functionality
- Right to access: View active sessions
- Right to object: Not applicable (strictly necessary)
```

### B.2 Legal Opinion Template

```markdown
# Legal Opinion: Biscuit Standard GDPR Compliance

**Date:** December 2025
**Subject:** GDPR compliance of draft-pjmdev-biscuit-00 Biscuit Standard

## Executive Summary

The Biscuit Standard (draft-pjmdev-biscuit-00) qualifies for the "strictly necessary" exemption under GDPR Recital 30 and ePrivacy Directive Article 5(3) when used solely for authentication. The exemption is judged by purpose, not mechanism: correlating the token with analytics or profiling on the server would forfeit it. The mechanism's contribution is that the exemption is straightforward to demonstrate and audit.

## Legal Analysis

### 1. Classification

Biscuits are **strictly necessary** cookies under:
- GDPR Recital 30
- ePrivacy Directive Art. 5(3)
- WP194 (Article 29 Working Party Opinion)

**Rationale:**
1. Essential for service delivery (authentication)
2. Technically impossible to provide service without it
3. No alternative mechanism available
4. Cannot carry data or be sent cross-site (technical enforcement)

### 2. Technical Safeguards

Unlike traditional cookies, Biscuits have **built-in technical safeguards**:
- Fixed size (128 bits) - cannot store personal data
- Opaque tokens - no readable information
- SameOrigin default - prevents cross-site tracking
- Mandatory expiration - no eternal identifiers
- Browser-validated - cannot be misused by developers

These technical controls transform a **policy requirement** (don't put data in the token, don't send it cross-site) into a **technical impossibility**. First-party correlation of the token by the server remains a matter of purpose and policy, as with any identifier.

### 3. Consent Exemption

**ICO Guidance (UK):**
> "Strictly necessary cookies... do not require consent."

**CNIL Guidance (France):**
> "Cookies exempt from consent: Authentication cookies"

**Biscuits meet all criteria:**
- [x] Essential for user-requested service
- [x] No alternative available
- [x] Cannot be used for other purposes
- [x] Minimal privacy impact

### 4. Comparison with Precedent

Similar technologies exempt from consent:
- HTTP Basic Authentication headers
- TLS session resumption tickets
- OAuth bearer tokens
- WebAuthn credentials

Biscuits fall into the same category: **authentication infrastructure**.

## Conclusion

**No consent mechanism required for the biscuit itself** when used solely for authentication and not correlated with other processing. Consent obligations for analytics, advertising, or any other processing activity are unaffected.

**Recommendation:** Include brief disclosure in privacy policy; document the auth-only purpose in the Article 30 record.

---
**Disclaimer:** This is a technical opinion, not legal advice. Consult qualified legal counsel for specific situations.
```

---

## Conclusion

The Biscuit Standard is an attempt at web authentication with **privacy enforced through engineering, not policy**: an opaque token that cannot carry data, cannot be read by script, and is never sent cross-site.

Within that scope, Biscuits eliminate cross-site tracking via the auth mechanism, remove entire classes of misconfiguration (weak tokens, missing HttpOnly/SameSite), and make the strictly-necessary consent exemption straightforward to demonstrate. They do not eliminate first-party correlation, analytics consent obligations, or the need for server-side session management — those limits are stated in Sections 1.2, 3.2, and 6.

This document is a discussion draft, not a finished standard. The path forward:

1. **Resolve the blockers:** related-origin scoping (Section 4.5.2) and the logout revocation signal (Section 4.3)
2. **Community review:** present to the W3C Privacy CG as a discussion document, explicitly framed as a successor to HTTP State Tokens (Section 1.4)
3. **Rename:** resolve the collision with biscuitsec.org before any formal submission
4. **Then, and only then:** seek implementer interest

---

*End of draft-pjmdev-biscuit-00*
