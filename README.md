# Biscuit Standard (RFC 9999 Draft)

> A Privacy-First, Secure, Non-Trackable Replacement for Cookies

Biscuits are a new HTTP state management mechanism designed to replace cookies for authentication while eliminating tracking, XSS token theft, CSRF risks, GDPR consent banners, and developer misconfigurations.

## Key Features

- **128-bit cryptographically enforced tokens** - Browser validates token strength
- **Opaque to JavaScript** - XSS-safe by design, tokens never exposed to JS
- **SameOrigin by default** - CSRF protection built into the protocol
- **Mandatory expiration** - Maximum 30 days, no eternal tracking identifiers
- **Impossible to use for tracking** - Technical enforcement, not policy-based
- **GDPR/ePrivacy consent exempt** - Qualifies as "strictly necessary"
- **Backwards-compatible** - Works with existing caching infrastructure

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

// Logout
await navigator.biscuits?.delete('session');
```

## Repository Contents

- **[spec/](spec/)** - Full RFC-9999 specification
- **[examples/](examples/)** - Implementation examples (Node.js, Python, PHP, Go)
- **[docs/](docs/)** - Security model and GDPR compliance analysis
- **[.github/](.github/)** - Contributing guidelines

## Documentation

### Specification

Read the full specification at [spec/rfc-9999-biscuit-standard.md](spec/rfc-9999-biscuit-standard.md)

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

- "Strictly necessary" exemption rationale
- Privacy by design principles
- Compliance checklist and documentation templates

## Why Biscuits?

### The Problem with Cookies

| Issue | Cookie Problem | Biscuit Solution |
|-------|---------------|------------------|
| **Security** | Weak tokens accepted | 128-bit enforced |
| **CSRF** | Sent cross-origin by default | SameOrigin by default |
| **XSS** | JavaScript can read tokens | Opaque to JavaScript |
| **Tracking** | Can store user data | Only opaque tokens |
| **GDPR** | Consent banners required | Exempt (strictly necessary) |
| **Expiration** | Optional, can be permanent | Mandatory, max 30 days |

### Benefits by Stakeholder

| Stakeholder | Benefit |
|------------|---------|
| **Users** | No consent banners, no tracking, faster page loads |
| **Developers** | No compliance burden, simpler code, no third-party scripts |
| **Regulators** | Technical enforcement, easy auditing, privacy by design |
| **Businesses** | Reduced legal risk, lower compliance costs |

## Comparison with Alternatives

### vs HTTP Cookies

- **Size**: 16 bytes vs 4KB
- **Purpose**: Authentication only vs general storage
- **Security**: Enforced vs opt-in
- **GDPR**: Exempt vs requires consent
- **Tracking**: Impossible vs possible

### vs JWT

- **Storage**: Browser-managed vs localStorage/cookie
- **Size**: 16 bytes vs 200-2000 bytes
- **Revocation**: Easy (delete server session) vs difficult (requires blocklist)
- **XSS risk**: None vs high (if in localStorage)

### vs OAuth 2.0

- **Purpose**: Session management vs authorization delegation
- **Complexity**: Low (single purpose) vs high (multiple flows)
- **Implementation**: ~100 lines vs ~1000+ lines

## Browser Support

Currently a draft specification. Implementation roadmap:

- **Year 1**: Experimental flags in Chrome/Edge/Firefox
- **Year 2**: Stable release in Chrome/Edge/Firefox
- **Year 3**: Safari support, polyfill for older browsers

### Polyfill

A polyfill is available for current browsers using secure cookies:

```html
<script src="/polyfill/biscuit-polyfill.js"></script>
```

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

## Roadmap

- [x] Initial specification draft
- [ ] Reference implementations in major languages
- [ ] Browser polyfill
- [ ] Submit to W3C Privacy CG
- [ ] Submit to IETF HTTP WG
- [ ] Academic privacy review
- [ ] Production integrations (Next.js, Django, Laravel)

## License

MIT License - see [LICENSE](LICENSE)

## Acknowledgements

Created by **pjmdev** with assistance from Claude AI.

The goal: Restore privacy, security, and simplicity to web authentication.

---

**The web works again.**
