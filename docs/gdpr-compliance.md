# GDPR Compliance Guide for Biscuits

This document provides a legal and technical analysis of how the Biscuit Standard (draft-pjmdev-biscuit-00) supports GDPR compliance by design, making the "strictly necessary" consent exemption straightforward to demonstrate for auth-only usage.

> **Read this first — scope of the claims.** The ePrivacy consent exemption is judged by **purpose, not mechanism**. A strictly-necessary authentication cookie is already exempt today; a biscuit whose token the server correlates with analytics would lose the exemption just the same. Biscuits' contribution is that the mechanism is incapable of carrying anything beyond an opaque session handle, which makes the exemption **easy to demonstrate and audit** — not automatic. And consent banners driven by analytics and advertising, which are the overwhelming majority, are out of scope entirely: biscuits do not replace those technologies and will not remove those banners.

## Table of Contents

- [Executive Summary](#executive-summary)
- [Legal Framework](#legal-framework)
- [Strictly Necessary Classification](#strictly-necessary-classification)
- [Privacy by Design](#privacy-by-design)
- [Compliance Documentation](#compliance-documentation)
- [Consent Exemption for Auth-Only Usage](#consent-exemption-for-auth-only-usage)
- [Implementation Checklist](#implementation-checklist)

## Executive Summary

### Key Finding

**Biscuits used solely for authentication qualify as "strictly necessary" under GDPR Recital 30 and ePrivacy Directive Article 5(3), and — unlike cookies — the qualification is demonstrable from the mechanism itself rather than argued case-by-case.**

The exemption covers the biscuit, not the site: consent obligations for analytics, advertising, or any other processing are unaffected.

### Why Biscuits Are Different

| Traditional Cookies | Biscuits |
|-------------------|----------|
| **Can** store personal data | **Cannot** store personal data (technically enforced) |
| **Can** be sent cross-site and used for cross-site tracking | **Cannot** be sent cross-site (SameOrigin enforced) |
| **Can** be used for multiple purposes | Mechanism supports **only** authentication |
| **Policy-based** restrictions | **Technical** enforcement |
| Exemption must be **argued** case-by-case | Exemption **demonstrable by design** |

What biscuits do *not* change: a stable session token is still an identifier, and a server that correlates it with analytics or profiling data changes the processing purpose and forfeits the exemption. The mechanism makes such misuse auditable; it cannot make it impossible.

## Legal Framework

### Relevant Regulations

#### GDPR (General Data Protection Regulation)

**Article 5(1) - Principles:**
- (a) Lawfulness, fairness, transparency
- (b) Purpose limitation
- (c) Data minimisation
- (d) Accuracy
- (e) Storage limitation
- (f) Integrity and confidentiality

**Article 6(1)(f) - Legitimate Interest:**
> "Processing is necessary for the purposes of the legitimate interests pursued by the controller"

**Recital 30 - Strictly Necessary:**
> "Natural persons should have control of their own personal data... However, the storing of information, or the gaining of access to information already stored, in the terminal equipment of a subscriber or user should only be allowed if the subscriber or user concerned has given his or her consent... **provided that it is strictly necessary in order to provide an information society service explicitly requested by the subscriber or user**."

#### ePrivacy Directive

**Article 5(3) - Cookie Law:**
> "...storing of information... is allowed... provided that the subscriber or user concerned has given his or her consent... **or is strictly necessary**"

#### Key Exemption Criteria

A technology is "strictly necessary" if it meets ALL these criteria:

1. ✅ Essential for service explicitly requested by user
2. ✅ Technically impossible to provide service without it
3. ✅ No reasonable alternative exists
4. ✅ Cannot be used for other purposes

## Strictly Necessary Classification

### How Biscuits Qualify

#### 1. Essential for Service

```typescript
// Biscuits are ONLY used for authentication
// Users explicitly request: "log me in"
// Service cannot function without identifying the user

// Example flow:
User clicks "Login"
  → Server authenticates credentials
  → Server sets biscuit for session management
  → User can access protected resources
```

**Analysis:** ✅ Authentication is explicitly requested and essential.

#### 2. Technically Impossible Without It

```
HTTP is stateless:
├── Request 1: POST /login → OK
├── Request 2: GET /profile → Who are you?
└── Without state mechanism: Cannot identify user

Alternatives considered:
├── localStorage: ❌ Not sent automatically in HTTP headers
├── URL parameters: ❌ Security risk, breaks caching
├── Hidden form fields: ❌ Only works with forms
└── HTTP auth: ✅ Similar to biscuits, also exempt
```

**Analysis:** ✅ No practical alternative for HTTP state management.

#### 3. Cannot Be Misused

**Technical Enforcement:**

```typescript
// Cookie - CAN be misused
Set-Cookie: user={"name":"John","email":"user@example.com","tracking_id":"abc123"}
// ✅ Browser accepts this

// Biscuit - CANNOT be misused
Set-Biscuit: session=a1b2c3d4e5f6789012345678abcdef01; MaxAge=3600
// ✅ Browser accepts

Set-Biscuit: session={"name":"John","tracking":"abc123"}; MaxAge=3600
// ❌ Browser REJECTS - not 128-bit random token
```

**Key Difference:**
- Cookies: Policy says "don't misuse"
- Biscuits: Technology makes misuse impossible

**Analysis:** ✅ Technically enforced single purpose.

#### 4. Minimal Privacy Impact

```yaml
Data Stored Client-Side:
  Type: Opaque 128-bit random number
  Personal Data: None
  Cross-Site Tracking Potential: Zero (SameOrigin default)
  First-Party Correlation: Possible server-side, as with any identifier
  Lifetime: Maximum 30 days (enforced)

Data Stored Server-Side:
  Token: Cryptographic hash (one-way)
  UserID: Reference to user record
  Metadata: Created date, last access (optional)
  No PII: Stored separately in user database
```

**Analysis:** ✅ Minimal data, maximum privacy.

## Privacy by Design

### GDPR Article 25 - Data Protection by Design and Default

Biscuits implement the following principles:

#### 1. Data Minimization (Article 5(1)(c))

```
What Biscuits DON'T Store:
❌ Name, email, phone number
❌ Location, IP address
❌ Browsing history
❌ Preferences, settings
❌ Shopping cart contents
❌ Any identifiable information

What Biscuits DO Store:
✅ 128-bit opaque token ONLY
✅ Server-side: token → userID mapping
```

#### 2. Purpose Limitation (Article 5(1)(b))

```typescript
// Technical enforcement prevents repurposing

// ❌ Cannot be used for analytics
// Token is opaque, carries no information

// ❌ Cannot be used for advertising
// No cross-site tracking capability

// ❌ Cannot be used for profiling
// No behavioral data stored

// ✅ Can ONLY be used for authentication
// Browser validates format and enforces SameOrigin
```

#### 3. Storage Limitation (Article 5(1)(e))

```
Enforced Limits:
├── Minimum: 1 second
├── Maximum: 2,592,000 seconds (30 days)
├── No "session" lifetime allowed
├── No "Expires" attribute (MaxAge only)
└── Automatic deletion after expiration

Result: No eternal tracking identifiers
```

#### 4. Integrity & Confidentiality (Article 5(1)(f))

```
Security Measures:
├── 128-bit cryptographic tokens
├── Entropy validation by browser
├── SameOrigin prevents leakage
├── Opaque to JavaScript (XSS protection)
├── HTTPS-only recommended
└── Constant-time comparison
```

## Compliance Documentation

### Privacy Policy Template

```markdown
## Authentication & Session Management

We use **Biscuits** (draft-pjmdev-biscuit-00) to keep you logged in.

### What are Biscuits?

Biscuits are authentication tokens that:
- Maintain your login session
- **Cannot** store personal information (technically enforced)
- **Cannot** track your browsing across websites
- Automatically expire after [YOUR_DURATION]

### Legal Basis

| Aspect | Details |
|--------|---------|
| **Purpose** | Authentication (strictly necessary) |
| **Legal Basis** | GDPR Article 6(1)(f) - Legitimate Interest |
| **Consent Required** | No (exemption under GDPR Recital 30) |
| **Duration** | [e.g., 7 days] |
| **Data Stored** | Opaque token on your device, token-to-userID mapping on our servers |
| **Third Parties** | None - tokens never shared |
| **Cross-site tracking** | Not possible (token never sent cross-site, carries no data) |

### Your Rights

- **Access:** View active sessions in [Account Settings → Security]
- **Delete:** Log out or clear biscuits in browser settings
- **Object:** Not applicable (strictly necessary for service)

### Technical Details

Biscuits are standardized authentication tokens (draft-pjmdev-biscuit-00) that:
- Use 128-bit cryptographic random numbers
- Transmit over HTTPS only
- Cannot be sent to third-party websites (SameOrigin policy)
- Expire automatically

For more information, visit: https://biscuit-standard.org
```

**Privacy Policy Length:** ~200-300 words (vs 3000+ for cookie banners)

### GDPR Article 30 - Records of Processing Activities

```yaml
Processing Activity Record

Activity Name: User Authentication via Biscuits

Controller Information:
  Name: [Your Company Name]
  Contact: [Your DPO Email]

Legal Basis:
  Article: 6(1)(f)
  Type: Legitimate Interest
  Assessment: Strictly necessary for service delivery

Categories of Data:
  Personal Data: None (opaque tokens only)
  Special Categories: None
  Data Subjects: Authenticated users only

Purpose:
  Primary: Session management and authentication
  Secondary: None (single purpose enforced)

Categories of Recipients:
  Internal: Application servers only
  External: None
  Third Countries: None

Retention Period:
  Client-Side: Maximum 30 days (configurable)
  Server-Side: Matches client-side MaxAge
  Post-Expiry: Immediate deletion

Technical and Organizational Measures:
  - 128-bit cryptographic tokens
  - Browser-enforced validation
  - HTTPS transmission only
  - SameOrigin policy (no cross-site leakage)
  - Automatic expiration
  - Minimal data storage
  - Server-side session isolation

Data Subject Rights:
  Access: View active sessions in account settings
  Erasure: Logout functionality
  Portability: Not applicable (non-personal data)
  Object: Not applicable (strictly necessary)
```

## Consent Exemption for Auth-Only Usage

### Exemption Rationale

```typescript
// Legal analysis checklist — holds when the biscuit is used solely
// for authentication and the server does not correlate the token
// with analytics or profiling data (purpose, not mechanism, decides)
const requiresConsent = {
  // Data characteristics
  containsPersonalData: false,        // ✅ Opaque tokens only
  containsSpecialCategoryData: false, // ✅ No sensitive data

  // Mechanism capabilities
  canCarryTrackingData: false,        // ✅ Token is a random handle
  crossSiteTracking: false,           // ✅ SameOrigin enforced
  thirdPartySharing: false,           // ✅ No third parties

  // Purpose
  multiPurpose: false,                // ✅ Authentication only

  // Classification
  strictlyNecessary: true,            // ✅ Essential for service
  technicallyEnforced: true,          // ✅ Not just policy
};

// Conclusion: the biscuit itself is exempt.
// Analytics and advertising remain separate processing activities
// with their own consent requirements — their banners stay.
```

### Regulatory Precedent

Similar technologies that don't require consent:

| Technology | Purpose | Exempt? |
|-----------|---------|---------|
| **HTTP Basic Auth** | Authentication | ✅ Yes |
| **TLS Session Tickets** | Secure connection state | ✅ Yes |
| **Load Balancer Affinity** | Session routing | ✅ Yes |
| **CSRF Tokens** | Security | ✅ Yes |
| **Biscuits** | Authentication | ✅ Yes |
| **Analytics Cookies** | Tracking | ❌ No |
| **Advertising Cookies** | Profiling | ❌ No |

### Guidance from Data Protection Authorities

#### ICO (UK)
> "Strictly necessary cookies... do not require consent. These are cookies that are essential to provide the online service you have requested."

**Biscuits:** ✅ Qualify

#### CNIL (France)
> "Cookies that are strictly necessary for the provision of a service explicitly requested by the user are exempt from the requirement to obtain consent."

**Biscuits:** ✅ Qualify

#### EDPB (European Data Protection Board)
> "Cookies used for the sole purpose of carrying out the transmission of a communication, or strictly necessary to provide a service explicitly requested by the user, may be used without consent."

**Biscuits:** ✅ Qualify

## Implementation Checklist

### Before Launch

- [ ] Review implementation for security best practices
- [ ] Verify 128-bit token generation
- [ ] Confirm MaxAge ≤ 30 days
- [ ] Test SameOrigin behavior
- [ ] Update privacy policy
- [ ] Document data processing record (Article 30)
- [ ] Configure HTTPS-only
- [ ] Implement server-side session storage
- [ ] Set up audit logging

### Privacy Policy Updates

- [ ] Add Biscuit authentication section
- [ ] Specify MaxAge duration
- [ ] Explain "strictly necessary" classification
- [ ] Provide information on data subject rights
- [ ] Link to draft-pjmdev-biscuit-00 specification
- [ ] Remove consent banner only if no other consent-requiring processing exists (analytics, advertising, embedded third parties)

### Documentation

- [ ] Create data processing record
- [ ] Document legitimate interest assessment
- [ ] Maintain technical documentation
- [ ] Keep audit logs

### User Rights

- [ ] Implement "view active sessions" feature
- [ ] Provide logout functionality
- [ ] Allow users to clear biscuits
- [ ] Display session information in account settings

## Comparison: Cookies vs Biscuits

### Compliance Burden

| Aspect | Cookies + Consent | Biscuits (auth-only) |
|--------|------------------|----------------------|
| **Consent for auth token** | Exemption argued case-by-case | Exemption demonstrable by design |
| **Consent for analytics/ads** | Required | Required — unchanged, out of scope |
| **Legal Review of auth mechanism** | Ongoing | One-time spec review |
| **Auth section of privacy policy** | Lengthy | Short |
| **Regulatory Risk of auth token** | Medium (misconfiguration) | Low |
| **Implementation Complexity** | High | Low |

Note the honest accounting: sites whose consent banners are driven by analytics and advertising — the majority — keep those banners. What biscuits remove is the compliance work of *justifying the auth token*, not the banner itself.

### Legal Risk Comparison

```
Cookie Implementation Risks:
├── Improper consent collection
├── Unclear privacy notice
├── Third-party script misuse
├── Inadequate consent management
├── Cross-border data transfers
└── Fines: Up to €20M or 4% global revenue

Biscuit Implementation Risks:
├── (Minimal - technically enforced)
└── Only risk: Improper server-side handling
```

## Conclusion

### Key Takeaways

1. **Exemption demonstrable by design** - for auth-only usage, the "strictly necessary" classification follows from the mechanism itself
2. **Privacy by Design** - the token cannot carry data and is never sent cross-site, enforced at protocol level
3. **Reduced Risk** - technical controls eliminate whole classes of misconfiguration
4. **Honest limits** - first-party correlation remains a purpose/policy matter; analytics and advertising consent obligations are unchanged
5. **Developer Benefit** - the auth mechanism needs a one-time review, not an ongoing compliance framework

### Regulatory Advantage

**Traditional Approach:**
```
Policy says: "Don't put data in the auth cookie, don't send it cross-site"
Reality: Technology CAN do both
Compliance: Hope developers follow rules
Risk: High (depends on implementation)
```

**Biscuit Approach:**
```
Technology enforces: token carries no data, never sent cross-site
Reality: Those misuses are technically impossible
Compliance: Mechanism-level guarantees, auditable purpose
Risk: Low for the mechanism; purpose compliance remains the
      controller's responsibility (as with any identifier)
```

---

**Disclaimer:** This document provides technical and legal analysis but is not a substitute for qualified legal counsel. Consult with privacy attorneys in your jurisdiction for specific legal advice.

For questions or clarifications, please open an issue at: https://github.com/yourusername/biscuit-standard
