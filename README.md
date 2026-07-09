# Biscuit Standard (draft-pjmdev-biscuit-00)

> A browser-managed, auth-only replacement for cookies — a successor to HTTP State Tokens

Biscuits are a proposed HTTP state management mechanism that separates **authentication** from **general-purpose storage**. Cookies conflate the two, and almost every cookie pathology — XSS token theft, CSRF-by-default, consent theatre, eternal identifiers — flows from that conflation. A biscuit is an opaque, browser-managed, mandatory-expiry token that can carry a session and nothing else.

> **Status:** Discussion document. This is an early-stage proposal intended for the W3C Privacy CG as a conversation starter, not a finished spec. The draft name follows IETF convention (`draft-pjmdev-biscuit-00`); no RFC number is claimed or implied.

## Prior Art: HTTP State Tokens, and Why Try Again

This has been tried before, almost exactly. In ~2019 Mike West at Google proposed **HTTP State Tokens** ([draft-west-http-state-tokens](https://datatracker.ietf.org/doc/draft-west-http-state-tokens/)): browser-managed opaque tokens delivered via a `Sec-HTTP-State` header, invisible to JavaScript, designed to replace cookies for session state. It had Chrome team backing and still stalled.

The honest reason it stalled is the **adoption paradox**: a well-configured cookie (`__Host-` prefix, `HttpOnly`, `Secure`, `SameSite=Strict`, random 128-bit server-side session ID) already delivers ~95% of what a purpose-built token would. Our own polyfill proves this. The marginal benefit to browser vendors was *enforcement of best practice*, not new capability — a weak pitch in 2019.

What has changed since:

- **Third-party cookie deprecation** landed. The ecosystem has already absorbed the cost of losing cross-site cookies, removing the biggest compatibility objection.
- **GDPR enforcement matured.** Regulators now issue fines for consent violations at scale; "technically demonstrable exemption" has real monetary value it didn't have in 2019.
- **DBSC (Device Bound Session Credentials)** shows browser vendors are still willing to ship new auth-specific primitives when the security case is concrete.

Biscuits are explicitly framed as a successor to HTTP State Tokens: same core instinct, updated for a post-third-party-cookie web, with the deployment problems (see [Open Design Questions](#open-design-questions)) treated as first-class spec work rather than afterthoughts.

## Key Features

- **128-bit cryptographically random tokens** — browser validates token strength
- **Opaque to JavaScript** — XSS-safe by design; tokens never exposed to script
- **Same-origin by default** — CSRF protection built into the protocol
- **Mandatory expiration** — maximum 30 days; no eternal identifiers baked into the mechanism
- **No data storage in the token** — the token is a random handle, not a container; user data cannot be smuggled into it
- **No cross-site tracking** — tokens are never sent cross-site, eliminating the third-party tracking vector entirely
- **Privacy by design** — makes the ePrivacy "strictly necessary" exemption easy to demonstrate and audit
- **Backwards-compatible** — works with existing caching infrastructure

### What biscuits do and don't claim about tracking

Biscuits **eliminate cross-site tracking** and **prevent storage of user data in the token itself**. They do not make first-party tracking impossible: a stable session token is still an identifier, and a server can log it, join it against IP or fingerprint data, or silently reissue it to outlive the 30-day cap. No token mechanism can prevent that — it is server behaviour, not client behaviour. What biscuits guarantee is that the *mechanism* carries nothing but an opaque handle, which makes compliant behaviour the default and misuse auditable.

### What biscuits do and don't claim about GDPR

The ePrivacy consent exemption is judged by **purpose, not mechanism** — a strictly-necessary auth cookie is already exempt today, and a biscuit whose token the server correlates with analytics would lose the exemption just the same. Biscuits' claim is narrower and honest: **privacy by design makes the exemption easy to demonstrate**, because the mechanism is incapable of carrying anything beyond an opaque session handle. Consent banners driven by analytics and advertising — the overwhelming majority — are out of scope; biscuits do not replace those technologies and will not remove those banners.

See [docs/gdpr-compliance.md](docs/gdpr-compliance.md) for the full analysis.

## Quick Start

### Server-Side (Node.js/Express)

```typescript
import express from 'express';
import crypto from 'crypto';

const app = express();

// Login endpoint
app.post('/login', async (req, res) => {
  // Authenticate user...
  const user = await authenticateUser(req.body);

  // Generate 128-bit token
  const token = crypto.randomBytes(16).toString('hex');

  // Set biscuit
  res.setHeader('Set-Biscuit', `session=${token}; MaxAge=3600; SameOrigin`);

  // Store session server-side
  await redis.setEx(`session:${token}`, 3600, JSON.stringify({ userId: user.id }));

  res.json({ success: true });
});

// Protected endpoint
app.get('/api/profile', async (req, res) => {
  const token = req.headers['biscuit']?.split('=')[1];

  if (!token) {
    return res.status(401).json({ error: 'Not authenticated' });
  }

  const session = await redis.get(`session:${token}`);
  if (!session) {
    return res.status(401).json({ error: 'Invalid session' });
  }

  // Return user data...
});

// Logout endpoint — revokes the server-side session.
// navigator.biscuits.delete() alone only removes the client token;
// the server session must be revoked or it dangles until expiry.
app.post('/logout', async (req, res) => {
  const token = req.headers['biscuit']?.split('=')[1];
  if (token) {
    await redis.del(`session:${token}`);
  }
  res.setHeader('Set-Biscuit', 'session=; MaxAge=0; SameOrigin');
  res.json({ success: true });
});
```

### Client-Side (JavaScript)

```javascript
// Check if user is authenticated
if (navigator.biscuits?.has('session')) {
  console.log('User is logged in');
}

// Get biscuit metadata (not the token value)
const info = navigator.biscuits?.get('session');
console.log(`Expires at: ${info?.expiresAt}`);

// Logout: hit the server first so the session is revoked,
// then the Set-Biscuit response header clears the client token.
await fetch('/logout', { method: 'POST' });
```

## Open Design Questions

These are known gaps that must be resolved before any pilot deployment. Contributions on any of them are especially welcome.

1. **Subdomain / related-origin scoping.** Strict same-origin breaks the single most common architecture on the web: app on `www.example.com`, API on `api.example.com`. Cookies' `Domain` attribute exists precisely for this. The spec needs either registrable-domain scoping (effectively same-*site* rather than same-*origin*) or an explicit related-origin declaration mechanism. Without one, the first real integration fails on day one.

2. **Logout revocation signal.** `navigator.biscuits.delete()` removes the client token but leaves the server session dangling. The spec should mandate a revocation signal (e.g. the browser fires a request to a server-declared revocation endpoint on delete) rather than relying on every application getting the two-step flow right.

3. **Server-side state as an explicit non-goal.** Random-token-only design forces server-side session storage. That is fine for a Fastify+Redis shop but excludes stateless auth at the edge — CDN validation, serverless, JWT-at-the-gateway — which is exactly why large platforms moved away from opaque sessions. Biscuits deliberately do not serve that use case; the spec states this as a non-goal rather than leaving reviewers to discover it.

4. **Naming.** "Biscuit" collides with [Biscuit](https://biscuitsec.org), an established authorization-token project in the same conceptual space. A rename before any standards submission is likely necessary; suggestions welcome.

## Repository Contents

- **[spec/](spec/)** - Full draft specification
- **[examples/](examples/)** - Implementation examples (Node.js, Python, PHP, Go)
- **[docs/](docs/)** - Security model and GDPR compliance analysis
- **[.github/](.github/)** - Contributing guidelines

## Documentation

### Specification

Read the full specification at [spec/draft-pjmdev-biscuit-00.md](spec/draft-pjmdev-biscuit-00.md)

The specification covers:

- Problem statement and design principles
- Technical specification (ABNF grammar, HTTP headers, JavaScript API)
- Security model and threat analysis
- GDPR compliance and legal framework
- Browser and server implementation requirements
- Caching strategy and performance characteristics
- Migration path from cookies

### Security Model

See [docs/security-model.md](docs/security-model.md) for detailed security analysis including:

- CSRF protection mechanisms
- XSS mitigation strategies
- Session management best practices
- Threat model and attack scenarios

### GDPR Compliance

See [docs/gdpr-compliance.md](docs/gdpr-compliance.md) for legal analysis including:

- "Strictly necessary" exemption rationale and its limits
- Privacy by design principles
- Compliance checklist and documentation templates

## Why Biscuits?

### The Problem with Cookies

| Issue | Cookie Problem | Biscuit Solution |
|-------|---------------|------------------|
| **Security** | Weak tokens accepted | 128-bit enforced |
| **CSRF** | Sent cross-origin by default | Same-origin by default |
| **XSS** | JavaScript can read tokens | Opaque to JavaScript |
| **Data in token** | Can store arbitrary user data | Opaque random handle only |
| **Cross-site tracking** | Possible (historically rampant) | Eliminated by design |
| **GDPR** | Exemption must be argued case-by-case | Exemption easy to demonstrate |
| **Expiration** | Optional, can be permanent | Mandatory, max 30 days |

### Benefits by Stakeholder

| Stakeholder | Benefit |
|------------|---------|
| **Users** | No cross-site tracking, XSS-proof sessions, faster page loads |
| **Developers** | Best practice enforced by default, simpler code, smaller attack surface |
| **Regulators** | Technical enforcement, easy auditing, privacy by design |
| **Businesses** | Reduced legal risk, easier compliance documentation |

## Comparison with Alternatives

### vs HTTP Cookies

- **Size**: 16 bytes vs 4KB
- **Purpose**: Authentication only vs general storage
- **Security**: Enforced vs opt-in
- **GDPR**: Exemption demonstrable by design vs argued case-by-case
- **Cross-site tracking**: Eliminated vs mitigated by policy

### vs HTTP State Tokens (draft-west-http-state-tokens)

- **Core design**: Same instinct — browser-managed opaque token, invisible to JS
- **Timing**: Post-third-party-cookie-deprecation vs pre; the compatibility objection is largely gone
- **Scope**: Explicit non-goals (stateless edge auth) and explicit open problems (subdomain scoping) vs left implicit
- **Venue**: W3C Privacy CG discussion doc first vs IETF draft

### vs JWT

- **Storage**: Browser-managed vs localStorage/cookie
- **Size**: 16 bytes vs 200-2000 bytes
- **Revocation**: Easy (delete server session) vs difficult (requires blocklist)
- **XSS risk**: None vs high (if in localStorage)
- **Stateless validation**: Not supported (explicit non-goal) vs supported

### vs OAuth 2.0

- **Purpose**: Session management vs authorization delegation
- **Complexity**: Low (single purpose) vs high (multiple flows)
- **Implementation**: ~100 lines vs ~1000+ lines

## Browser Support

Currently a discussion-stage proposal. No browser implementation exists or is planned; the roadmap below is aspirational and contingent on standards-body interest.

### Polyfill

A polyfill is available for current browsers using secure cookies (`__Host-` prefix, `HttpOnly`, `Secure`, `SameSite=Strict`):

```html
<script src="/polyfill/biscuit-polyfill.js"></script>
```

The polyfill is also the proof of the adoption paradox above: well-configured cookies can emulate most of the biscuit contract today. What the polyfill cannot do is *enforce* that contract — that requires the browser.

## Examples

See the [examples/](examples/) directory for complete implementations in:

- **Node.js** - Express middleware and usage
- **Python** - Django and Flask implementations
- **PHP** - Standalone and Laravel integration
- **Go** - net/http handlers
- **Client-side** - React hooks and vanilla JavaScript

## Contributing

Contributions are welcome! See [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) for guidelines.

- **Discussions**: For conceptual debate and questions
- **Issues**: For concrete spec changes and bugs
- **Pull Requests**: For code examples and documentation improvements

The [Open Design Questions](#open-design-questions) are the highest-value areas for input.

## Roadmap

- [x] Initial specification draft
- [ ] Resolve subdomain/related-origin scoping (blocker for any pilot)
- [ ] Mandate logout revocation signal in the spec
- [ ] Rename to avoid collision with biscuitsec.org
- [ ] Reference implementations in major languages
- [ ] Browser polyfill
- [ ] Present to W3C Privacy CG as a discussion document
- [ ] Academic privacy review
- [ ] Production integrations (Next.js, Django, Laravel)

## License

MIT License - see [LICENSE](LICENSE)

## Acknowledgements

Created by **pjmdev** with assistance from Claude AI.

Prior art: Mike West's [HTTP State Tokens](https://datatracker.ietf.org/doc/draft-west-http-state-tokens/) proposal, whose core design this work builds on.

The goal: Restore privacy, security, and simplicity to web authentication.
