# Contributing to the Biscuit Standard

Thank you for your interest in contributing to the Biscuit Standard! This document provides guidelines for contributing to the specification, examples, and documentation.

## How to Contribute

### Reporting Issues

- Use [GitHub Issues](https://github.com/yourusername/biscuit-standard/issues) for bug reports and concrete spec changes
- Search existing issues before creating a new one
- Provide clear, detailed descriptions with examples where applicable

### Discussions

- Use [GitHub Discussions](https://github.com/yourusername/biscuit-standard/discussions) for:
  - Conceptual questions
  - Design debates
  - Implementation strategies
  - General feedback

### Pull Requests

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/my-contribution`)
3. **Make your changes**
4. **Test your changes** (for code examples)
5. **Commit with clear messages**
6. **Push to your fork**
7. **Open a Pull Request**

## Contribution Areas

### 1. Specification Changes

**What qualifies:**
- Clarifications to existing sections
- Technical corrections
- Security improvements
- New use cases or considerations

**Process:**
1. Open an issue first to discuss the change
2. Wait for maintainer feedback
3. Submit PR with changes to `spec/rfc-9999-biscuit-standard.md`
4. Include rationale in PR description

**Guidelines:**
- Maintain RFC-style formatting
- Keep language clear and technical
- Provide examples where helpful
- Consider backward compatibility

### 2. Implementation Examples

**What we need:**
- Additional language implementations (Rust, Ruby, Java, C#, etc.)
- Framework integrations (Laravel, Rails, Spring, ASP.NET, etc.)
- Client-side libraries
- Testing utilities

**Requirements:**
- Follow security best practices
- Include setup/usage documentation
- Provide working examples
- Add tests where appropriate

**File structure:**
```
examples/
├── your-language/
│   ├── README.md
│   ├── server.ext
│   ├── middleware.ext
│   └── tests/
```

### 3. Documentation

**Areas for improvement:**
- Tutorial content
- Integration guides
- Migration strategies
- Diagrams and visualizations
- Security analysis
- Performance benchmarks

### 4. Tools and Utilities

**Welcome contributions:**
- Browser polyfills
- Testing tools
- Linters/validators
- Development tools
- CI/CD integrations

## Code Style Guidelines

### Markdown

- Use GitHub-flavored Markdown
- One sentence per line for easier diffs
- Use proper heading hierarchy
- Include code fences with language identifiers

### Code Examples

**JavaScript/TypeScript:**
```javascript
// Use modern ES6+ syntax
// Include comments for clarity
// Follow standard formatting
const token = crypto.randomBytes(16).toString('hex');
```

**Python:**
```python
# Follow PEP 8
# Use type hints where appropriate
def generate_token() -> str:
    return secrets.token_hex(16)
```

**PHP:**
```php
<?php
// Follow PSR-12
// Use type declarations
function generateToken(): string {
    return bin2hex(random_bytes(16));
}
```

**Go:**
```go
// Follow Go conventions
// Use gofmt
func generateToken() (string, error) {
    token := make([]byte, 16)
    _, err := rand.Read(token)
    return hex.EncodeToString(token), err
}
```

## Security Considerations

When contributing code:

- ✅ Use cryptographically secure random number generators
- ✅ Implement constant-time comparison for tokens
- ✅ Store minimal session data
- ✅ Validate all inputs
- ✅ Include security comments where relevant
- ❌ Never use weak randomness (Math.random, timestamp-based, etc.)
- ❌ Never store passwords or sensitive data in examples
- ❌ Never disable security features for convenience

## Testing

### For Code Contributions

- Include unit tests where applicable
- Test both success and failure cases
- Verify token generation entropy
- Test MaxAge handling
- Validate security properties

### For Spec Changes

- Ensure examples are technically correct
- Verify no contradictions with other sections
- Check all internal links work
- Validate ABNF grammar if changed

## Review Process

1. **Automated checks** - CI runs formatting and link validation
2. **Maintainer review** - Technical review by project maintainers
3. **Community feedback** - Input from other contributors
4. **Approval** - Merge when consensus is reached

**Review criteria:**
- Technical correctness
- Security implications
- Backward compatibility
- Documentation quality
- Code quality (for examples)

## Communication

- Be respectful and professional
- Focus on technical merit
- Provide constructive feedback
- Assume good intentions
- Follow the [Code of Conduct](CODE_OF_CONDUCT.md)

## Questions?

- Open a [Discussion](https://github.com/yourusername/biscuit-standard/discussions)
- Tag maintainers if urgent
- Be patient - this is a volunteer project

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for helping make the web more secure and private!
