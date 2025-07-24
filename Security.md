<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Security</h1>
<p>Security considerations and best practices for Best-Locator users and developers.</p>
<h2>🔐 API Key Security</h2>
<p>The primary security consideration for Best-Locator is the secure handling of AI provider API keys.</p>
<h3>OpenAI API Key Management</h3>
<h4>✅ Secure Practices</h4>
<p><strong>Use Environment Variables</strong></p>
<pre><code class="language-bash"># ✅ Correct: Set as environment variable
export OPENAI_API_KEY=sk-your-key-here

# ✅ Temporary session (Linux/macOS)
OPENAI_API_KEY=sk-your-key-here bestlocator pick https://example.com

# ✅ Windows PowerShell
$env:OPENAI_API_KEY="sk-your-key-here"
bestlocator pick https://example.com
</code></pre>
<p><strong>Create Keys with Minimal Permissions</strong>
When creating OpenAI API keys:</p>
<ul>
<li>✅ <strong>Models</strong>: Read access only</li>
<li>✅ <strong>Model capabilities</strong>: Write access (for completions)</li>
<li>❌ <strong>Avoid</strong>: Full account access</li>
<li>❌ <strong>Avoid</strong>: Billing or user management permissions</li>
</ul>
<p><strong>Key Rotation</strong></p>
<ul>
<li>Rotate API keys regularly (every 30-90 days)</li>
<li>Monitor usage in OpenAI dashboard</li>
<li>Delete unused keys immediately</li>
</ul>
<h4>❌ Security Anti-Patterns</h4>
<p><strong>Never store keys in code:</strong></p>
<pre><code class="language-javascript">// ❌ NEVER DO THIS
const apiKey = "sk-your-actual-key-here";

// ❌ NEVER DO THIS  
const config = {
  openaiKey: "sk-your-actual-key-here"
};
</code></pre>
<p><strong>Never commit keys to version control:</strong></p>
<pre><code class="language-bash"># ❌ NEVER DO THIS
git add .env
git commit -m "Added API keys"

# ✅ Add to .gitignore instead
echo ".env" &gt;&gt; .gitignore
echo "*.key" &gt;&gt; .gitignore
</code></pre>
<p><strong>Never share keys in screenshots or logs:</strong></p>
<ul>
<li>Blur API keys in screenshots</li>
<li>Sanitize logs before sharing</li>
<li>Use key prefixes only in documentation (e.g., <code>sk-abc...xyz</code>)</li>
</ul>
<h3>Ollama Security</h3>
<h4>Local Model Advantages</h4>
<ul>
<li>No external API calls required</li>
<li>Data never leaves your machine</li>
<li>No API key management needed</li>
</ul>
<h4>Network Security Considerations</h4>
<pre><code class="language-bash"># ✅ Bind to localhost only (default)
ollama serve --host 127.0.0.1

# ❌ Avoid exposing to network unless needed
ollama serve --host 0.0.0.0  # Only if you understand the risks
</code></pre>
<h2>🌐 Network Security</h2>
<h3>Browser Automation Security</h3>
<h4>Isolated Browser Contexts</h4>
<p>Best-Locator uses isolated browser contexts for each session:</p>
<pre><code class="language-typescript">// Each session gets its own context
const context = await browser.newContext({
  // Isolated storage
  storageState: undefined,
  // No persistent data
  ignoreDefaultArgs: ['--disable-web-security'],
  // Restricted permissions
  permissions: []
});
</code></pre>
<h4>Site Access Considerations</h4>
<p><strong>Public Websites</strong> ✅</p>
<ul>
<li>Safe to use with any public website</li>
<li>No authentication data exposed</li>
<li>No persistent storage</li>
</ul>
<p><strong>Internal/Corporate Sites</strong> ⚠️</p>
<ul>
<li>Consider network policies</li>
<li>May require VPN or internal access</li>
<li>Validate with security team first</li>
</ul>
<p><strong>Authenticated Sites</strong> ⚠️</p>
<ul>
<li>Best-Locator doesn't handle authentication</li>
<li>Manual login before using tool</li>
<li>Consider session timeout implications</li>
</ul>
<h3>Data Transmission</h3>
<h4>What Gets Sent to AI Providers</h4>
<p><strong>Sent to AI:</strong></p>
<ul>
<li>Element tag names and attributes</li>
<li>Text content of selected elements</li>
<li>ARIA role and accessibility information</li>
<li>DOM structure context (limited)</li>
</ul>
<p><strong>Never Sent:</strong></p>
<ul>
<li>Full page HTML</li>
<li>Authentication tokens or cookies</li>
<li>Personal or sensitive form data</li>
<li>Complete URL parameters</li>
</ul>
<h4>Example of AI Payload</h4>
<pre><code class="language-json">{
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
</code></pre>
<h2>🛡️ Development Security</h2>
<h3>Code Security</h3>
<h4>Dependency Management</h4>
<pre><code class="language-bash"># Regular security audits
npm audit

# Fix vulnerabilities automatically
npm audit fix

# Check for outdated packages
npm outdated
</code></pre>
<h4>TypeScript Security Benefits</h4>
<ul>
<li>Compile-time type checking prevents many runtime errors</li>
<li>Strict mode catches potential security issues</li>
<li>Interface validation with libraries like Zod</li>
</ul>
<h3>Build Security</h3>
<h4>Package Integrity</h4>
<pre><code class="language-bash"># Verify package integrity
npm install --package-lock-only

# Use exact versions in package-lock.json
npm ci  # Instead of npm install in CI/CD
</code></pre>
<h4>Source Code Protection</h4>
<ul>
<li>All dependencies are publicly auditable</li>
<li>No minified or obfuscated code</li>
<li>Open source allows security review</li>
</ul>
<h2>🔒 Runtime Security</h2>
<h3>Browser Security</h3>
<h4>Sandboxing</h4>
<p>Playwright provides strong sandboxing:</p>
<ul>
<li>Each browser context is isolated</li>
<li>No access to host system files</li>
<li>Limited network access</li>
</ul>
<h4>Content Security</h4>
<pre><code class="language-typescript">// Best-Locator injects minimal, safe scripts
const injectedScript = `
  // Only DOM selection utilities
  // No external requests
  // No sensitive data access
`;
</code></pre>
<h3>Process Isolation</h3>
<h4>Separate Processes</h4>
<ul>
<li>Browser runs in separate process</li>
<li>CLI tool runs in separate process</li>
<li>No shared memory or file access</li>
</ul>
<h4>Resource Limits</h4>
<pre><code class="language-typescript">// Browser context with resource limits
const context = await browser.newContext({
  viewport: { width: 1280, height: 720 },
  // Limit resource usage
  ignoreHTTPSErrors: false,
  // Strict SSL validation
  extraHTTPHeaders: {
    // No sensitive headers
  }
});
</code></pre>
<h2>🚨 Threat Model</h2>
<h3>Identified Threats &amp; Mitigations</h3>
<h4>1. API Key Exposure</h4>
<p><strong>Threat</strong>: API keys leaked in logs, version control, or shared environments<br>
<strong>Mitigation</strong>:</p>
<ul>
<li>Environment variable enforcement</li>
<li>Key rotation policies</li>
<li>Minimal permission keys</li>
</ul>
<h4>2. Malicious Websites</h4>
<p><strong>Threat</strong>: Visiting malicious sites during testing<br>
<strong>Mitigation</strong>:</p>
<ul>
<li>Sandboxed browser contexts</li>
<li>No persistent storage</li>
<li>Limited script injection</li>
</ul>
<h4>3. Network Interception</h4>
<p><strong>Threat</strong>: API calls intercepted on untrusted networks<br>
<strong>Mitigation</strong>:</p>
<ul>
<li>HTTPS enforcement</li>
<li>Certificate validation</li>
<li>Local models with Ollama option</li>
</ul>
<h4>4. Supply Chain Attacks</h4>
<p><strong>Threat</strong>: Compromised dependencies<br>
<strong>Mitigation</strong>:</p>
<ul>
<li>Regular dependency audits</li>
<li>Package integrity verification</li>
<li>Minimal dependency footprint</li>
</ul>
<h3>Risk Assessment Matrix</h3>

Threat | Likelihood | Impact | Risk Level | Mitigation Status
-- | -- | -- | -- | --
API Key Exposure | Medium | High | High | ✅ Mitigated
Malicious Sites | Low | Medium | Low | ✅ Mitigated
Network Interception | Low | Medium | Low | ✅ Mitigated
Supply Chain | Low | High | Medium | ✅ Monitored


<h2>📋 Security Checklist</h2>
<h3>For Users</h3>
<h4>Before First Use</h4>
<ul>
<li>[ ] Create OpenAI API key with minimal permissions</li>
<li>[ ] Set API key as environment variable (never in code)</li>
<li>[ ] Verify Playwright browsers are from official sources</li>
<li>[ ] Test on public websites first</li>
</ul>
<h4>Regular Security Practices</h4>
<ul>
<li>[ ] Rotate API keys every 90 days</li>
<li>[ ] Monitor API usage in OpenAI dashboard</li>
<li>[ ] Keep Best-Locator updated to latest version</li>
<li>[ ] Review generated selectors before using in production</li>
</ul>
<h3>For Developers</h3>
<h4>Code Security</h4>
<ul>
<li>[ ] Run <code>npm audit</code> before each release</li>
<li>[ ] Use TypeScript strict mode</li>
<li>[ ] Validate all external inputs</li>
<li>[ ] No hardcoded secrets in code</li>
</ul>
<h4>Build Security</h4>
<ul>
<li>[ ] Use <code>npm ci</code> in CI/CD pipelines</li>
<li>[ ] Verify package integrity</li>
<li>[ ] Sign releases with GPG</li>
<li>[ ] Document security considerations</li>
</ul>
<h2>🐛 Security Reporting</h2>
<h3>Reporting Security Issues</h3>
<p><strong>For Security Vulnerabilities:</strong></p>
<ol>
<li><strong>DO NOT</strong> create public GitHub issues</li>
<li>Email security concerns to: <code>security@[project-email]</code></li>
<li>Include detailed reproduction steps</li>
<li>Allow reasonable disclosure timeline</li>
</ol>
<p><strong>What to Report:</strong></p>
<ul>
<li>API key exposure methods</li>
<li>Code injection possibilities</li>
<li>Privilege escalation vectors</li>
<li>Data leakage scenarios</li>
</ul>
<h3>Responsible Disclosure</h3>
<p>We follow responsible disclosure practices:</p>
<ul>
<li>Acknowledge receipt within 48 hours</li>
<li>Provide fix timeline within 1 week</li>
<li>Credit security researchers (with permission)</li>
<li>Coordinate public disclosure timing</li>
</ul>
<h2>🔄 Security Updates</h2>
<h3>Staying Secure</h3>
<p><strong>Monitor for Updates:</strong></p>
<ul>
<li>Subscribe to GitHub releases</li>
<li>Follow security advisories</li>
<li>Update dependencies regularly</li>
</ul>
<p><strong>Version Policy:</strong></p>
<ul>
<li>Security fixes released as patch versions</li>
<li>Critical security updates released immediately</li>
<li>Backward compatibility maintained when possible</li>
</ul>
<h3>Security Changelog</h3>
<p><strong>v2.2.0:</strong></p>
<ul>
<li>Enhanced API key validation</li>
<li>Improved error message sanitization</li>
<li>Dependency security updates</li>
</ul>
<p><strong>v2.1.0:</strong></p>
<ul>
<li>Added Ollama support for local processing</li>
<li>Reduced external API dependency</li>
<li>Enhanced context isolation</li>
</ul>
<p><strong>v2.0.0:</strong></p>
<ul>
<li>Complete architecture overhaul</li>
<li>Improved process isolation</li>
<li>Enhanced input validation</li>
</ul>
<hr>
<p><strong>Ready to see the project roadmap?</strong> Check out the <strong>Roadmap</strong> page for version history and future plans!</p></body></html><!--EndFragment-->
</body>
</html>