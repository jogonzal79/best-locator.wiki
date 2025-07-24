# 🔐 Security

Security considerations and best practices for Best-Locator users and developers.

---

## 🔐 API Key Security

### OpenAI API Key Management

#### ✅ Secure Practices

**Use Environment Variables**
```bash
# ✅ Correct: Set as environment variable
export OPENAI_API_KEY=sk-your-key-here

# ✅ Temporary session (Linux/macOS)
OPENAI_API_KEY=sk-your-key-here bestlocator pick https://example.com

# ✅ Windows PowerShell
$env:OPENAI_API_KEY="sk-your-key-here"
bestlocator pick https://example.com
```

**Create Keys with Minimal Permissions**
- ✅ Models: Read access only
- ✅ Model capabilities: Write access (for completions)
- ❌ Avoid: Full account access
- ❌ Avoid: Billing or user management permissions

**Key Rotation**
- Rotate API keys regularly (every 30–90 days)
- Monitor usage in OpenAI dashboard
- Delete unused keys immediately

#### ❌ Security Anti-Patterns

**Never store keys in code**
```javascript
// ❌ NEVER DO THIS
const apiKey = "sk-your-actual-key-here";

const config = {
  openaiKey: "sk-your-actual-key-here"
};
```

**Never commit keys to version control**
```bash
# ❌ NEVER DO THIS
git add .env
git commit -m "Added API keys"

# ✅ Add to .gitignore instead
echo ".env" >> .gitignore
echo "*.key" >> .gitignore
```

**Never share keys in screenshots or logs**
- Blur API keys in screenshots
- Sanitize logs before sharing
- Use key prefixes only in docs (e.g., `sk-abc...xyz`)

---

### Ollama Security

#### Local Model Advantages
- No external API calls
- Data never leaves your machine
- No API key management needed

#### Network Security Considerations
```bash
# ✅ Bind to localhost only (default)
ollama serve --host 127.0.0.1

# ❌ Avoid exposing to network unless needed
ollama serve --host 0.0.0.0  # Only if you understand the risks
```

---

## 🌐 Network Security

### Browser Automation Security

#### Isolated Browser Contexts
```typescript
const context = await browser.newContext({
  storageState: undefined,
  ignoreDefaultArgs: ['--disable-web-security'],
  permissions: []
});
```

#### Site Access Considerations

**Public Websites** ✅
- Safe to use
- No auth data exposed
- No persistent storage

**Internal/Corporate Sites** ⚠️
- Consider network policies
- May need VPN
- Validate with security team

**Authenticated Sites** ⚠️
- Manual login required
- No auth management included
- Consider session timeouts

---

### Data Transmission

#### What Gets Sent to AI Providers
**Sent to AI:**
- Tag names and attributes
- Text content
- ARIA/accessibility info
- Partial DOM context

**Never Sent:**
- Full HTML
- Cookies or tokens
- Personal data
- Full URL query strings

#### Example Payload
```json
{
  "element": {
    "tagName": "button",
    "role": "button",
    "accessibleName": "Submit Form",
    "textContent": "Submit",
    "attributes": {
      "class": "btn btn-primary",
      "type": "submit"
    }
  },
  "context": {
    "parentContext": "form element",
    "purpose": "form submission"
  }
}
```

---

## 🛡️ Development Security

### Dependency Management
```bash
npm audit
npm audit fix
npm outdated
```

### TypeScript Benefits
- Compile-time type checking
- Strict mode security checks
- Interface validation (e.g., Zod)

---

### Build Security

**Package Integrity**
```bash
npm install --package-lock-only
npm ci
```

**Source Code Protection**
- All dependencies are public
- No obfuscation or minification
- Open-source for auditability

---

## 🔒 Runtime Security

### Browser Security

**Sandboxing**
- Contexts are isolated
- No system access
- Network is limited

**Content Security**
```typescript
// Best-Locator injects minimal, safe scripts
const injectedScript = `
// DOM selection utilities only
// No external requests
`;
```

### Process Isolation
- Browser and CLI run separately
- No shared memory or files

**Resource Limits**
```typescript
const context = await browser.newContext({
  viewport: { width: 1280, height: 720 },
  ignoreHTTPSErrors: false,
  extraHTTPHeaders: {}
});
```

---

## 🚨 Threat Model

### Identified Threats & Mitigations

| Threat                | Likelihood | Impact | Risk      | Mitigation            |
|-----------------------|------------|--------|-----------|------------------------|
| API Key Exposure      | Medium     | High   | High      | ✅ Mitigated           |
| Malicious Sites       | Low        | Medium | Low       | ✅ Mitigated           |
| Network Interception  | Low        | Medium | Low       | ✅ Mitigated           |
| Supply Chain Attacks  | Low        | High   | Medium    | ✅ Monitored           |

---

## 📋 Security Checklist

### For Users

**Before First Use**
- [ ] Use minimal-permission API keys
- [ ] Set API key via environment variable
- [ ] Use official Playwright browsers
- [ ] Test first on public websites

**Regular Practices**
- [ ] Rotate keys every 90 days
- [ ] Monitor OpenAI usage
- [ ] Keep Best-Locator up to date
- [ ] Review selectors before production

### For Developers

**Code Security**
- [ ] Run `npm audit` regularly
- [ ] Use strict TypeScript mode
- [ ] Validate all inputs
- [ ] Never hardcode secrets

**Build Security**
- [ ] Use `npm ci` in CI/CD
- [ ] Verify package integrity
- [ ] Sign releases
- [ ] Document security concerns

---

## 🐛 Security Reporting

### How to Report
1. **Do not** open public GitHub issues
2. Email: `security@[project-email]`
3. Include steps to reproduce
4. Allow time for response

**Report:**
- API key leaks
- Injection risks
- Privilege escalation
- Data leaks

### Responsible Disclosure
- Reply within 48 hours
- Fix timeline within 1 week
- Credit with permission
- Coordinate public disclosure

---

## 🔄 Security Updates

**Stay Informed:**
- Watch GitHub releases
- Follow advisories
- Update dependencies

**Versioning:**
- Patches for security
- Immediate fixes for critical issues
- Backward compatible when possible

### Changelog

**v2.2.0**
- API key validation
- Error message sanitization
- Dependency updates

**v2.1.0**
- Ollama support
- Reduced external dependency
- Context isolation

**v2.0.0**
- Architecture overhaul
- Process isolation
- Input validation

---

👉 **See the [Roadmap](#) for future plans**
