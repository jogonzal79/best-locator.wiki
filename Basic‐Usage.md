<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Basic Usage</h1>
<p>Essential commands and practical examples to get started with Best-Locator quickly.</p>
<h2>🚀 Quick Start Commands</h2>
<h3>Version and Help</h3>
<p>Check your installation and get help:</p>
<pre><code class="language-bash"># Check version
bestlocator --version
bestlocator -V

# General help
bestlocator --help
bestlocator -h

# Help for specific command
bestlocator help pick
bestlocator help pick-toggle
</code></pre>
<h3>Hello Command</h3>
<p>Verify your installation is working:</p>
<pre><code class="language-bash">bestlocator hello
</code></pre>
<p><strong>Expected output:</strong> Welcome message and version information.</p>
<hr>
<h2>🎯 Core Commands</h2>
<h3>1. Basic Element Selection - <code>pick</code></h3>
<p><strong>Purpose:</strong> Select a single element and generate a selector for it.</p>
<h4>Simple Usage</h4>
<pre><code class="language-bash">bestlocator pick https://playwright.dev
</code></pre>
<h4>With Framework and Language Specification</h4>
<pre><code class="language-bash"># Playwright with different languages
bestlocator pick https://saucedemo.com Playwright JavaScript
bestlocator pick https://saucedemo.com Playwright TypeScript
bestlocator pick https://saucedemo.com Playwright Python
bestlocator pick https://saucedemo.com Playwright Java
bestlocator pick https://saucedemo.com Playwright C#

# Selenium with different languages  
bestlocator pick https://saucedemo.com Selenium JavaScript
bestlocator pick https://saucedemo.com Selenium TypeScript
bestlocator pick https://saucedemo.com Selenium Python
bestlocator pick https://saucedemo.com Selenium Java
bestlocator pick https://saucedemo.com Selenium C#

# Cypress with different languages
bestlocator pick https://saucedemo.com Cypress JavaScript
bestlocator pick https://saucedemo.com Cypress TypeScript
</code></pre>
<h4>AI-Enhanced Selection</h4>
<pre><code class="language-bash"># Basic selection with AI
bestlocator pick https://saucedemo.com --ai

# AI with explanation
bestlocator pick https://saucedemo.com --ai --explain

# AI with specific framework and language
bestlocator pick https://faucet.circle.com Playwright Python --ai

# AI with framework, language, and explanation
bestlocator pick https://faucet.circle.com Playwright Python --ai --explain
</code></pre>
<h3>2. Multiple Element Selection - <code>pick-multiple</code></h3>
<p><strong>Purpose:</strong> Select multiple elements in sequence without restarting the browser.</p>
<pre><code class="language-bash"># Basic multiple selection
bestlocator pick-multiple https://saucedemo.com

# With AI enhancement
bestlocator pick-multiple https://saucedemo.com --ai

# AI with explanation
bestlocator pick-multiple https://saucedemo.com --ai --explain

# Specific framework and language
bestlocator pick-multiple https://faucet.circle.com Playwright Python --ai

# Full options with explanation
bestlocator pick-multiple https://faucet.circle.com Playwright Python --ai --explain
</code></pre>
<p><strong>Workflow:</strong></p>
<ol>
<li>Browser opens with the specified URL</li>
<li>Click on first element → selector generated</li>
<li>Click on second element → selector generated</li>
<li>Continue selecting elements</li>
<li>Press <code>Escape</code> or close browser to finish</li>
</ol>
<p><strong>Example Session:</strong></p>
<pre><code class="language-bash">$ bestlocator pick-multiple https://github.com

🌐 Browser opened. Select your elements...

✅ Element 1: page.getByRole('link', { name: 'Sign in' })
✅ Element 2: page.getByRole('button', { name: 'Sign up' })
✅ Element 3: page.getByPlaceholder('Search GitHub')

🎉 Session complete! 3 selectors generated.
</code></pre>
<h3>3. Interactive Toggle Mode - <code>pick-toggle</code></h3>
<p><strong>Purpose:</strong> Navigate through a website organically and select elements as needed.</p>
<pre><code class="language-bash"># Basic toggle mode
bestlocator pick-toggle https://saucedemo.com

# With AI enhancement
bestlocator pick-toggle https://saucedemo.com --ai

# AI with explanation
bestlocator pick-toggle https://saucedemo.com --ai --explain

# Specific framework and language combinations
bestlocator pick-toggle https://saucedemo.com Playwright JavaScript
bestlocator pick-toggle https://saucedemo.com Playwright TypeScript
bestlocator pick-toggle https://saucedemo.com Playwright Python
bestlocator pick-toggle https://saucedemo.com Playwright Java
bestlocator pick-toggle https://saucedemo.com Playwright C#

bestlocator pick-toggle https://saucedemo.com Selenium JavaScript
bestlocator pick-toggle https://saucedemo.com Selenium TypeScript
bestlocator pick-toggle https://saucedemo.com Selenium Python
bestlocator pick-toggle https://saucedemo.com Selenium Java
bestlocator pick-toggle https://saucedemo.com Selenium C#

bestlocator pick-toggle https://saucedemo.com Cypress JavaScript
bestlocator pick-toggle https://saucedemo.com Cypress TypeScript

# Advanced combinations with AI
bestlocator pick-toggle https://faucet.circle.com Playwright Python --ai
bestlocator pick-toggle https://faucet.circle.com Playwright Python --ai --explain
</code></pre>
<p><strong>Features:</strong></p>
<ul>
<li><strong>Natural Navigation:</strong> Click links, fill forms, interact normally</li>
<li><strong>Toggle Selection:</strong> Press <code>Ctrl+S</code> to capture selectors, <code>Ctrl+D</code> to toggle modes</li>
<li><strong>Real-time Feedback:</strong> See selectors generated immediately</li>
<li><strong>Session Persistence:</strong> Continue working until you close the browser</li>
</ul>
<p><strong>Usage Tips:</strong></p>
<ul>
<li>Use normal browsing to navigate to the elements you need</li>
<li>Press <code>Ctrl+S</code> to capture a selector for the current element</li>
<li>Press <code>Ctrl+D</code> to toggle between navigation and selection modes</li>
<li>Perfect for complex user flows and dynamic content</li>
</ul>
<h3>4. Selector Validation - <code>validate</code></h3>
<p><strong>Purpose:</strong> Test if a selector works correctly on a specific page.</p>
<pre><code class="language-bash">bestlocator validate "button[aria-label='Get started']" https://playwright.dev
</code></pre>
<p><strong>Output Examples:</strong></p>
<pre><code class="language-bash">✅ Selector found 1 element
   Text content: "Get started"
   Position: 724x156

❌ Selector found 0 elements
   Suggestion: Try a more specific selector

⚠️  Selector found 3 elements (not unique)
   Suggestion: Add more specific attributes
</code></pre>
<hr>
<h2>🎨 Framework and Language Examples</h2>
<h3>Playwright Examples</h3>
<pre><code class="language-bash"># JavaScript (default)
bestlocator pick https://saucedemo.com Playwright JavaScript
</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="language-javascript">await page.getByRole('button', { name: 'Login' }).click();
</code></pre>
<pre><code class="language-bash"># TypeScript
bestlocator pick https://saucedemo.com Playwright TypeScript
</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="language-typescript">await page.getByRole('button', { name: 'Login' }).click();
</code></pre>
<pre><code class="language-bash"># Python
bestlocator pick https://saucedemo.com Playwright Python
</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="language-python">page.get_by_role("button", name="Login").click()
</code></pre>
<pre><code class="language-bash"># Java
bestlocator pick https://saucedemo.com Playwright Java
</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="language-java">page.getByRole(AriaRole.BUTTON, new Page.GetByRoleOptions().setName("Login")).click();
</code></pre>
<pre><code class="language-bash"># C#
bestlocator pick https://saucedemo.com Playwright C#
</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="language-csharp">await page.GetByRole(AriaRole.Button, new() { Name = "Login" }).ClickAsync();
</code></pre>
<h3>Selenium Examples</h3>
<pre><code class="language-bash"># JavaScript
bestlocator pick https://saucedemo.com Selenium JavaScript
</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="language-javascript">driver.findElement(By.xpath("//button[text()='Login']")).click();
</code></pre>
<pre><code class="language-bash"># Python
bestlocator pick https://saucedemo.com Selenium Python
</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="language-python">driver.find_element(By.XPATH, "//button[text()='Login']").click()
</code></pre>
<pre><code class="language-bash"># Java
bestlocator pick https://saucedemo.com Selenium Java
</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="language-java">driver.findElement(By.xpath("//button[text()='Login']")).click();
</code></pre>
<pre><code class="language-bash"># C#
bestlocator pick https://saucedemo.com Selenium C#
</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="language-csharp">driver.FindElement(By.XPath("//button[text()='Login']")).Click();
</code></pre>
<h3>Cypress Examples</h3>
<pre><code class="language-bash"># JavaScript
bestlocator pick https://saucedemo.com Cypress JavaScript
</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="language-javascript">cy.get('[data-test="login-button"]').click();
</code></pre>
<pre><code class="language-bash"># TypeScript  
bestlocator pick https://saucedemo.com Cypress TypeScript
</code></pre>
<p><strong>Output:</strong></p>
<pre><code class="language-typescript">cy.get('[data-test="login-button"]').click();
</code></pre>
<hr>
<h2>🤖 AI-Enhanced Selection</h2>
<h3>AI Flags and Options</h3>
<h4>Basic AI Usage</h4>
<pre><code class="language-bash"># Enable AI for better semantic selectors
bestlocator pick https://saucedemo.com --ai
</code></pre>
<h4>AI with Explanation</h4>
<pre><code class="language-bash"># Get AI reasoning behind selector choice
bestlocator pick https://saucedemo.com --ai --explain
bestlocator pick-multiple https://faucet.circle.com --ai --explain
bestlocator pick-toggle https://faucet.circle.com --ai --explain
</code></pre>
<h4>AI with Framework and Language</h4>
<pre><code class="language-bash"># Combine AI with specific output format
bestlocator pick https://faucet.circle.com Playwright Python --ai
bestlocator pick https://faucet.circle.com Selenium Java --ai --explain
bestlocator pick-toggle https://faucet.circle.com Cypress TypeScript --ai
</code></pre>
<h3>Setting up AI Providers</h3>
<h4>OpenAI (Default AI Provider)</h4>
<pre><code class="language-bash">export OPENAI_API_KEY=sk-your-api-key-here
bestlocator pick https://complex-app.com --ai
</code></pre>
<h4>Ollama (Local AI)</h4>
<pre><code class="language-bash"># Start Ollama service
ollama serve

# Download model
ollama pull llama3.1

# Use with Best-Locator
bestlocator pick https://your-site.com --ai
</code></pre>
<hr>
<h2>📝 Practical Examples</h2>
<h3>E-commerce Website Testing</h3>
<pre><code class="language-bash"># Test product page elements
bestlocator pick-multiple https://shop.example.com/product/123

# Typical selectors you might generate:
# 1. Add to cart button
# 2. Quantity selector
# 3. Price display
# 4. Product images
# 5. Reviews section
</code></pre>
<h3>Real-World Command Examples</h3>
<h4>E-commerce Testing (SauceDemo)</h4>
<pre><code class="language-bash"># Generate login selectors
bestlocator pick-multiple https://saucedemo.com --ai --explain

# Different framework outputs for same elements
bestlocator pick https://saucedemo.com Playwright Python --ai
bestlocator pick https://saucedemo.com Selenium Java --ai  
bestlocator pick https://saucedemo.com Cypress JavaScript --ai
</code></pre>
<h4>DeFi Application Testing (Circle Faucet)</h4>
<pre><code class="language-bash"># Complex web3 interface selectors
bestlocator pick-toggle https://faucet.circle.com --ai

# Framework-specific with explanations
bestlocator pick https://faucet.circle.com Playwright Python --ai --explain
bestlocator pick-multiple https://faucet.circle.com Selenium JavaScript --ai --explain
</code></pre>
<h4>Interactive Exploration</h4>
<pre><code class="language-bash"># Use toggle mode for dynamic exploration
bestlocator pick-toggle https://saucedemo.com
# Navigate naturally, then press selector key when you find target elements

# AI-enhanced exploration with explanations
bestlocator pick-toggle https://faucet.circle.com --ai --explain
# Get detailed reasoning for each selector generated
</code></pre>
<hr>
<h2>💡 Pro Tips</h2>
<h3>1. Choosing the Right Command</h3>
<ul>
<li><strong><code>pick</code></strong> - Single element, quick selector generation</li>
<li><strong><code>pick-multiple</code></strong> - Test suite setup, multiple elements at once</li>
<li><strong><code>pick-toggle</code></strong> - Complex workflows, exploring applications (use <code>Ctrl+S</code>/<code>Ctrl+D</code>)</li>
<li><strong><code>validate</code></strong> - Testing existing selectors, debugging</li>
<li><strong><code>go</code></strong> - Quick access using URL aliases</li>
<li><strong><code>config</code></strong> - Check current settings</li>
<li><strong><code>init</code></strong> - Setup project configuration</li>
<li><strong><code>ai-test</code></strong> - Verify AI providers are working</li>
</ul>
<h3>2. Site Selection Best Practices</h3>
<h4>✅ Good Test Sites</h4>
<pre><code class="language-bash"># Well-structured sites for learning
bestlocator pick https://playwright.dev
bestlocator pick https://example.com  
bestlocator pick https://httpbin.org/forms/post
bestlocator pick https://todomvc.com/examples/react/
</code></pre>
<h4>⚠️ Challenging Sites</h4>
<pre><code class="language-bash"># Use these after mastering basics
bestlocator pick https://complex-spa.com
bestlocator pick https://dynamic-content-site.com
</code></pre>
<h3>3. Framework and Language Selection Guide</h3>

Framework | Languages | Best For | Selector Style
-- | -- | -- | --
Playwright | JavaScript, TypeScript, Python, Java, C# | Modern web apps | Role-based, semantic
Selenium | JavaScript, TypeScript, Python, Java, C# | Cross-browser testing | XPath, CSS selectors
Cypress | JavaScript, TypeScript | E2E testing | Data attributes, commands


<h3>4. AI Enhancement Guidelines</h3>
<h4>When to Use <code>--ai</code></h4>
<ul>
<li>Complex UI components without clear attributes</li>
<li>Dynamic content that changes frequently</li>
<li>Elements with generic class names</li>
<li>When you need semantic understanding</li>
</ul>
<h4>When to Use <code>--explain</code></h4>
<ul>
<li>Learning how selectors are chosen</li>
<li>Debugging selector quality issues</li>
<li>Understanding AI reasoning</li>
<li>Training team members</li>
</ul>
<h4>Examples</h4>
<pre><code class="language-bash"># Standard selection (fast, rule-based)
bestlocator pick https://saucedemo.com

# AI-enhanced (semantic, robust)  
bestlocator pick https://saucedemo.com --ai

# AI with learning (detailed explanation)
bestlocator pick https://saucedemo.com --ai --explain
</code></pre>
<h3>4. Troubleshooting Common Issues</h3>
<h4>Slow Loading Pages</h4>
<pre><code class="language-bash"># Wait for page to fully load before selecting
bestlocator pick https://slow-loading-site.com
# Wait for spinners to disappear, then select elements
</code></pre>
<h4>Dynamic Content</h4>
<pre><code class="language-bash"># Use toggle mode for dynamic content
bestlocator pick-toggle https://dynamic-app.com
# Navigate to trigger content changes, then select
</code></pre>
<h4>Complex Selectors</h4>
<pre><code class="language-bash"># Enable AI for complex elements
OPENAI_API_KEY=your-key bestlocator pick https://complex-ui.com
# AI will generate more semantic selectors
</code></pre>
<hr>
<h2>🔄 Workflow Integration</h2>
<h3>🔄 Workflow Integration</h3>
<h3>Project Setup with Configuration</h3>
<pre><code class="language-bash"># Initialize project configuration
bestlocator init

# Edit best-locator.config.json to add your URLs
{
  "aliases": {
    "staging": "https://staging.yourapp.com",
    "prod": "https://yourapp.com",
    "demo": "https://saucedemo.com"
  },
  "defaultFramework": "Playwright",
  "defaultLanguage": "TypeScript"
}

# Use aliases in your workflow
bestlocator go staging --ai
bestlocator go prod Selenium Python --ai --explain
</code></pre>
<h3>Test Suite Creation</h3>
<pre><code class="language-bash"># Generate selectors for login flow using aliases
bestlocator pick-multiple demo --ai

# Or use full URLs
bestlocator pick-multiple https://saucedemo.com Playwright TypeScript --ai

### Test Suite Creation

```bash
# Generate selectors for login flow using aliases
bestlocator pick-multiple demo --ai

# Or use full URLs
bestlocator pick-multiple https://saucedemo.com Playwright TypeScript --ai
</code></pre>
<p><strong>Copy generated selectors to your test file:</strong></p>
<pre><code class="language-typescript">// login.spec.ts
import { test, expect } from '@playwright/test';

test('user can login', async ({ page }) =&gt; {
  await page.goto('https://saucedemo.com');
  
  // Generated with Best-Locator:
  await page.getByPlaceholder('Username').fill('standard_user');
  await page.getByPlaceholder('Password').fill('secret_sauce');
  await page.getByRole('button', { name: 'Login' }).click();
  
  await expect(page.getByText('Products')).toBeVisible();
});
</code></pre>
<h3>Page Object Integration</h3>
<pre><code class="language-typescript">// page-objects/LoginPage.ts
import { Page } from '@playwright/test';

export class LoginPage {
  constructor(private page: Page) {}
  
  // Selectors generated with Best-Locator:
  get usernameInput() { return this.page.getByPlaceholder('Username'); }
  get passwordInput() { return this.page.getByPlaceholder('Password'); }
  get loginButton() { return this.page.getByRole('button', { name: 'Login' }); }
  
  async login(username: string, password: string) {
    await this.usernameInput.fill(username);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }
}
</code></pre>
<hr>
<h2>🎓 Learning Path</h2>
<h3>Beginner (First Week)</h3>
<ol>
<li>Install Best-Locator and verify with <code>bestlocator hello</code></li>
<li>Check version and help: <code>bestlocator --version</code>, <code>bestlocator --help</code></li>
<li>Initialize configuration: <code>bestlocator init</code></li>
<li>Practice <code>pick</code> command on simple sites</li>
<li>Try different frameworks and languages</li>
<li>Learn to validate selectors with <code>validate</code></li>
<li>Test AI functionality with <code>ai-test</code></li>
</ol>
<h3>Intermediate (Second Week)</h3>
<ol>
<li>Set up URL aliases in configuration file</li>
<li>Use <code>go</code> command for quick access to test sites</li>
<li>Use <code>pick-multiple</code> for test suites</li>
<li>Explore <code>pick-toggle</code> with <code>Ctrl+S</code>/<code>Ctrl+D</code> shortcuts</li>
<li>Set up AI provider (OpenAI or Ollama)</li>
<li>Practice on real applications with <code>--ai</code> and <code>--explain</code></li>
</ol>
<h3>Advanced (Third Week+)</h3>
<ol>
<li>Integrate with existing test suites</li>
<li>Create page object patterns with generated selectors</li>
<li>Optimize selectors for stability and maintenance</li>
<li>Use configuration files for team standardization</li>
<li>Contribute feedback and use cases to the project</li>
</ol>
<hr>
<p><strong>Ready to dive deeper?</strong> Check out the <strong>FAQ &amp; Troubleshooting</strong> page for solutions to common issues, or explore the <strong>Development Guide</strong> if you want to contribute to Best-Locator!</p></body></html><!--EndFragment-->
</body>
</html>