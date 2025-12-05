# Biscuit Implementation Examples

This directory contains complete implementation examples for the Biscuit Standard in various programming languages and frameworks.

## Quick Links

- [Node.js / Express](nodejs/) - Complete Express server with biscuit middleware
- [Python / Django](python/) - Django views and middleware
- [PHP](php/) - Standalone PHP implementation
- [Go](go/) - net/http handlers
- [Client-side](client/) - JavaScript/TypeScript client implementations

## Structure

Each directory contains:

- **Server implementation** - Complete working server code
- **Middleware/helpers** - Reusable biscuit parsing and generation utilities
- **README** - Setup instructions and usage examples
- **Tests** (where applicable) - Unit tests demonstrating functionality

## Common Patterns

All examples follow these patterns:

### 1. Token Generation

Always use cryptographically secure random number generators:

```javascript
// Node.js
const token = crypto.randomBytes(16).toString('hex');

// Python
token = secrets.token_hex(16)

// PHP
$token = bin2hex(random_bytes(16));

// Go
token := make([]byte, 16)
rand.Read(token)
tokenStr := hex.EncodeToString(token)
```

### 2. Server-Side Storage

Store minimal session data with appropriate TTL:

```javascript
// Redis example
await redis.setex(
  `session:${token}`,
  maxAge,  // Match biscuit MaxAge
  JSON.stringify({ userId: user.id })
);
```

### 3. Validation

Always validate on the server side:

```javascript
const token = req.headers['biscuit']?.split('=')[1];
const session = await redis.get(`session:${token}`);

if (!session) {
  return res.status(401).json({ error: 'Invalid session' });
}
```

## Running the Examples

### Node.js

```bash
cd examples/nodejs
npm install
npm start
```

### Python

```bash
cd examples/python
pip install -r requirements.txt
python manage.py runserver
```

### PHP

```bash
cd examples/php
php -S localhost:8000
```

### Go

```bash
cd examples/go
go run main.go
```

## Testing

Each example includes test requests you can use with `curl`:

```bash
# Login
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"test","password":"test"}'

# Access protected route
curl http://localhost:3000/api/profile \
  -H "Biscuit: session=YOUR_TOKEN_HERE"

# Logout
curl -X POST http://localhost:3000/auth/logout \
  -H "Biscuit: session=YOUR_TOKEN_HERE"
```

## Client Integration

See [client/](client/) for:

- React hooks (`useBiscuit`)
- Vanilla JavaScript examples
- TypeScript implementations
- Polyfill for older browsers

## Security Notes

All examples demonstrate:

- ✅ Cryptographically secure token generation
- ✅ Server-side session storage
- ✅ Proper MaxAge handling
- ✅ Constant-time comparison (where applicable)
- ✅ HTTPS-only in production
- ✅ Minimal data storage

## Contributing

To add examples for other languages/frameworks:

1. Create a new directory under `examples/`
2. Follow the patterns established in existing examples
3. Include a README with setup instructions
4. Submit a pull request

## License

All examples are released under the MIT License.
