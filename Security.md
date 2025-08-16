# 🔐 Security

Security considerations and best practices for Best-Locator users and developers across web and mobile platforms.

---

## 🔐 API Key Security

### OpenAI API Key Management

#### ✅ Secure Practices

**Use Environment Variables**
```bash
# ✅ Correct: Set as environment variable
export OPENAI_API_KEY=sk-your-key-here

# ✅ Temporary session (Linux/macOS)
OPENAI_API_KEY=sk-your-key-here bestlocator pick https://example.com --stack react

# ✅ Windows PowerShell
$env:OPENAI_API_KEY="sk-your-key-here"
bestlocator pick https://example.com --stack vue
```

**Create Keys with Minimal Permissions**
- ✅ Models: Read access only
- ✅ Model capabilities: Write access (for completions)
- ❌ Avoid: Full account access
- ❌ Avoid: Billing or user management permissions

**Key Rotation and Monitoring**
- Rotate API keys regularly (every 30–90 days)
- Monitor usage in OpenAI dashboard
- Delete unused keys immediately
- Set usage limits to prevent unauthorized consumption

#### ❌ Security Anti-Patterns

**Never store keys in configuration files**
```javascript
// ❌ NEVER DO THIS
// best-locator.config.js
export default {
  ai: {
    openai: {
      apiKey: "sk-your-actual-key-here" // DANGEROUS!
    }
  }
};

// ✅ CORRECT: Use environment variables
export default {
  ai: {
    openai: {
      // apiKey read from OPENAI_API_KEY environment variable
      model: "gpt-4o"
    }
  }
};
```

**Never commit keys to version control**
```bash
# ❌ NEVER DO THIS
git add .env
git add best-locator.config.js  # if it contains keys
git commit -m "Added API keys"

# ✅ Add to .gitignore instead
echo ".env" >> .gitignore
echo "*.key" >> .gitignore
echo "best-locator.config.js" >> .gitignore  # if contains secrets
```

**Never share keys in screenshots or logs**
- Blur API keys in screenshots
- Sanitize logs before sharing
- Use key prefixes only in docs (e.g., `sk-abc...xyz`)
- Be careful when sharing configuration examples

---

### Ollama Security

#### Local Model Advantages
- ✅ No external API calls
- ✅ Data never leaves your machine
- ✅ No API key management needed
- ✅ Full control over AI processing
- ✅ Works offline

#### Network Security Considerations
```bash
# ✅ Bind to localhost only (default)
ollama serve --host 127.0.0.1

# ❌ Avoid exposing to network unless needed
ollama serve --host 0.0.0.0  # Only if you understand the risks
```

#### Model Security
- Download models only from official Ollama repositories
- Verify model checksums when possible
- Keep Ollama updated to latest version
- Monitor disk space usage for models

---

## 🌐 Cross-Platform Network Security

### Web Browser Automation Security

#### Isolated Browser Contexts
```typescript
const context = await browser.newContext({
  storageState: undefined,
  ignoreDefaultArgs: ['--disable-web-security'],
  permissions: [],
  bypassCSP: false,
  extraHTTPHeaders: {}
});
```

#### Site Access Considerations

**Public Websites** ✅
- Safe to use for testing
- No authentication data exposed
- No persistent storage
- Framework detection works normally

**Internal/Corporate Sites** ⚠️
- Consider network security policies
- May require VPN or network access
- Validate with security team before use
- Be aware of corporate data policies

**Authenticated Sites** ⚠️
- Manual login required
- Best-Locator doesn't manage authentication
- Consider session timeouts
- Use toggle mode for complex authentication flows

### Mobile Security Considerations

#### Appium Security
- ✅ Appium server runs locally
- ✅ No data sent to external services
- ⚠️ Mobile inspector exposes localhost:8100
- ⚠️ Consider network access when using physical devices

#### Mobile Device Security
```bash
# Android security considerations
adb devices  # Verify connected devices
adb shell settings get secure android_id  # Device identification

# iOS security considerations (macOS only)
xcrun simctl list devices  # List available simulators
```

**Physical Device Considerations:**
- Use dedicated test devices when possible
- Avoid testing with personal devices containing sensitive data
- Be aware of app permissions and access
- Consider using device farms for CI/CD

**Mobile Inspector Network Security:**
```javascript
// Mobile inspector creates local web server
const server = http.createServer(app);
server.listen(8100, '127.0.0.1');  // Localhost only

// ⚠️ Be aware: Screenshots may contain sensitive data
// ✅ Use test apps without sensitive information
```

---

## 🔒 Data Privacy and Transmission

### What Gets Processed Locally vs. Externally

#### Local Processing (All Platforms)
- ✅ Framework detection and strategy selection
- ✅ DOM analysis and element extraction
- ✅ Rules-based selector generation
- ✅ Framework-specific optimizations
- ✅ Mobile screenshot processing
- ✅ Configuration file handling

#### External Processing (AI Providers Only)
When using AI features with OpenAI:

**Sent to AI Provider:**
- Element tag names and semantic attributes
- Accessible names and roles
- Text content (sanitized)
- Framework context (React, Vue, etc.)
- Partial DOM structural context

**Never Sent:**
- Full HTML documents
- Cookies, tokens, or authentication data
- Personal or sensitive information
- Complete URLs with query parameters
- Mobile app screenshots or sensitive screens
- Configuration files or API keys

#### Example AI Payload (Web)
```json
{
  "element": {
    "tagName": "button",
    "role": "button",
    "accessibleName": "Submit Order",
    "textContent": "Submit",
    "framework": "react",
    "attributes": {
      "data-testid": "submit-button",
      "type": "submit"
    }
  },
  "context": {
    "framework": "react",
    "parentContext": "checkout form",
    "purpose": "form submission",
    "priorityAttributes": ["data-testid", "role"]
  }
}
```

#### Example AI Payload (Mobile)
```json
{
  "element": {
    "platform": "android",
    "resourceId": "com.app:id/submit_button",
    "contentDesc": "Submit Order",
    "text": "Submit",
    "className": "android.widget.Button"
  },
  "context": {
    "platform": "android",
    "purpose": "form submission",
    "parentActivity": "checkout"
  }
}
```

### Framework-Aware Data Sanitization

```typescript
class DataSanitizer {
  sanitizeForFramework(element: ElementInfo, framework: string): SanitizedElement {
    // Remove framework-specific sensitive patterns
    const sanitized = { ...element };
    
    // Remove potentially sensitive class names
    if (framework === 'react') {
      sanitized.attributes.class = this.sanitizeReactClasses(sanitized.attributes.class);
    }
    
    // Remove internal framework attributes
    delete sanitized.attributes['data-reactid'];
    delete sanitized.attributes['data-vue-reactive'];
    
    return sanitized;
  }
}
```

---

## 🛡️ Development Security

### Dependency Management
```bash
# Regular security audits
npm audit
npm audit fix

# Check for outdated packages
npm outdated

# Framework-specific security considerations
npm audit --audit-level moderate
```

### Cross-Platform Build Security

**Package Integrity**
```bash
# Verify package lock integrity
npm install --package-lock-only
npm ci

# Verify cross-platform dependencies
npm ls --depth=0
```

**Framework Strategy Security**
```typescript
// Secure strategy loading
class StrategyLoader {
  async loadStrategy(framework: string): Promise<ISelectorGeneratorStrategy> {
    // Validate framework name to prevent code injection
    if (!this.isValidFramework(framework)) {
      throw new SecurityError(`Invalid framework: ${framework}`);
    }
    
    // Safe dynamic import
    const strategy = await this.secureImport(framework);
    return strategy;
  }
  
  private isValidFramework(framework: string): boolean {
    const allowedFrameworks = ['react', 'vue', 'angular', 'aspnet', 'svelte', 'lit', 'vanilla'];
    return allowedFrameworks.includes(framework);
  }
}
```

### TypeScript Security Benefits
- Compile-time type checking prevents injection attacks
- Strict mode security checks
- Interface validation with Zod for AI responses
- Framework strategy type safety

---

## 🔒 Runtime Security

### Browser Security

**Sandboxing and Isolation**
```typescript
// Secure browser context creation
const context = await browser.newContext({
  viewport: { width: 1280, height: 720 },
  ignoreHTTPSErrors: false,
  bypassCSP: false,
  permissions: [],
  storageState: undefined,
  extraHTTPHeaders: {},
  httpCredentials: undefined
});
```

**Content Security**
```typescript
// Best-Locator injects minimal, safe scripts
const injectedScript = `
// Framework-aware DOM selection utilities only
// No external requests
// No eval() or dynamic code execution
// No access to sensitive browser APIs
`;
```

### Mobile Security

**Appium Session Security**
```typescript
const capabilities = {
  platformName: 'Android',
  'appium:app': appPath,
  'appium:noReset': true,  // Prevent data reset
  'appium:autoGrantPermissions': false,  // Manual permission control
  'appium:disableWindowAnimation': true  // Consistent screenshots
};
```

**Mobile Inspector Security**
- Screenshots processed locally only
- No screenshot data sent to external services
- Temporary screenshot files cleaned up automatically
- Mobile inspector web UI bound to localhost only

### Process Isolation
- Browser automation and CLI run in separate processes
- Mobile inspector runs isolated Appium sessions
- No shared memory or files between processes
- Framework strategies loaded in separate modules

---

## 🚨 Threat Model

### Cross-Platform Security Threats & Mitigations

| Threat                | Platform    | Likelihood | Impact | Risk      | Mitigation            |
|-----------------------|-------------|------------|--------|-----------|------------------------|
| API Key Exposure      | All         | Medium     | High   | High      | ✅ Environment variables |
| Malicious Sites       | Web         | Low        | Medium | Low       | ✅ Sandboxed contexts   |
| App Permission Abuse  | Mobile      | Low        | Medium | Low       | ✅ Manual permissions   |
| Network Interception  | All         | Low        | Medium | Low       | ✅ HTTPS enforcement    |
| Framework Injection   | All         | Very Low   | High   | Medium    | ✅ Input validation     |
| Screenshot Exposure   | Mobile      | Low        | Medium | Low       | ✅ Local processing     |
| Supply Chain Attacks  | All         | Low        | High   | Medium    | ✅ Dependency auditing  |

### Framework-Specific Threats

**React Applications:**
- ✅ Avoids CSS-in-JS generated classes that might contain sensitive info
- ✅ Prioritizes data-testid over component internals

**Angular Applications:**
- ✅ Avoids Angular internal classes and IDs
- ✅ Uses form control names safely

**Mobile Applications:**
- ✅ Respects app sandbox boundaries
- ✅ No access to app data outside UI elements

---

## 📋 Security Checklist

### For Users

**Before First Use**
- [ ] Use minimal-permission API keys for OpenAI
- [ ] Set API key via environment variable only
- [ ] Use official Playwright browsers
- [ ] Test first on public, non-sensitive websites
- [ ] Configure Appium with appropriate permissions for mobile
- [ ] Use test devices/apps for mobile testing

**Regular Practices**
- [ ] Rotate API keys every 90 days
- [ ] Monitor OpenAI usage and costs
- [ ] Keep Best-Locator updated to latest version
- [ ] Review generated selectors before production use
- [ ] Audit mobile app permissions regularly
- [ ] Clean up mobile test data periodically

**Framework-Specific Security**
- [ ] Verify framework detection is accurate
- [ ] Review framework-specific selector patterns
- [ ] Ensure no sensitive framework internals are exposed
- [ ] Test framework strategies with non-sensitive applications

### For Developers

**Code Security**
- [ ] Run `npm audit` regularly
- [ ] Use strict TypeScript mode
- [ ] Validate all user inputs and framework parameters
- [ ] Never hardcode secrets or API keys
- [ ] Implement secure framework strategy loading
- [ ] Sanitize data before AI processing

**Cross-Platform Build Security**
- [ ] Use `npm ci` in CI/CD pipelines
- [ ] Verify package integrity across platforms
- [ ] Sign releases when possible
- [ ] Document platform-specific security considerations
- [ ] Test security on both web and mobile platforms

**Framework Strategy Security**
- [ ] Validate framework strategy implementations
- [ ] Ensure strategy isolation and sandboxing
- [ ] Review framework-specific data handling
- [ ] Test with multiple framework versions

---

## 🐛 Security Reporting

### How to Report Security Issues
1. **Do not** open public GitHub issues for security vulnerabilities
2. Email: `security@[project-email]` with detailed information
3. Include platform (web/mobile) and framework context
4. Provide steps to reproduce the issue
5. Allow reasonable time for response and fix

**Report These Security Concerns:**
- API key leaks or exposure
- Cross-platform injection risks
- Framework strategy vulnerabilities
- Mobile permission escalation
- Data leaks in AI processing
- Cross-site scripting in mobile inspector
- Unauthorized access to sensitive app data

### Responsible Disclosure Process
- **Response time**: Within 48 hours
- **Fix timeline**: Critical issues within 1 week, others within 30 days
- **Public disclosure**: Coordinated after fixes are available
- **Credit**: With reporter's permission in release notes

---

## 🔄 Security Updates and Versioning

### Stay Informed
- Watch GitHub releases for security updates
- Follow security advisories
- Update dependencies regularly
- Monitor framework-specific security best practices

**Update Priorities:**
1. Critical security fixes (immediate)
2. Framework strategy security improvements
3. Cross-platform security enhancements
4. Dependency security updates

### Security Changelog

**v3.0.0 (Current)**
- Framework-aware data sanitization
- Cross-platform security model
- Mobile inspector security hardening
- Enhanced API key validation

**v2.2.0**
- API key validation improvements
- Error message sanitization
- Dependency security updates
- Framework strategy isolation

**v2.1.0**
- Ollama support for local AI processing
- Reduced external dependencies
- Enhanced browser context isolation

**v2.0.0**
- Architecture security overhaul
- Process isolation implementation
- Comprehensive input validation

### Security Roadmap
- **Planned**: Framework strategy sandboxing
- **Planned**: Enhanced mobile security controls
- **Planned**: AI response validation improvements
- **Under review**: End-to-end encryption for AI communications

---

**Questions about security?** Please review our practices carefully and reach out through appropriate channels for any concerns.


