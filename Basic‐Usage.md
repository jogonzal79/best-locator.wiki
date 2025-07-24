<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Basic Usage</h1>
<p>Essential commands and practical examples to get started with Best-Locator quickly.</p>
<h2>🚀 Quick Start Commands</h2>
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
<h4>With Framework Specification</h4>
<pre><code class="language-bash"># Generate Playwright selector (default)
bestlocator pick https://example.com --framework playwright

# Generate Selenium selector
bestlocator pick https://example.com --framework selenium

# Generate Cypress selector  
bestlocator pick https://example.com --framework cypress
</code></pre>
<h4>Example Output</h4>
<pre><code class="language-javascript">// Playwright output
page.getByRole('button', { name: 'Get started' })

// Selenium output  
driver.findElement(By.xpath("//button[contains(text(), 'Get started')]"))

// Cypress output
cy.get('[data-testid="get-started-btn"]')
</code></pre>
<h3>2. Multiple Element Selection - <code>pick-multiple</code></h3>
<p><strong>Purpose:</strong> Select multiple elements in sequence without restarting the browser.</p>
<pre><code class="language-bash">bestlocator pick-multiple https://github.com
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
<pre><code class="language-bash">bestlocator pick-toggle https://todomvc.com/examples/react/
</code></pre>
<p><strong>Features:</strong></p>
<ul>
<li><strong>Natural Navigation:</strong> Click links, fill forms, interact normally</li>
<li><strong>Toggle Selection:</strong> Press designated key to switch between navigation and selection modes</li>
<li><strong>Real-time Feedback:</strong> See selectors generated immediately</li>
<li><strong>Session Persistence:</strong> Continue working until you close the browser</li>
</ul>
<p><strong>Usage Tips:</strong></p>
<ul>
<li>Use normal browsing to navigate to the elements you need</li>
<li>Switch to selection mode when you find the target element</li>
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
<h2>🎨 Framework-Specific Examples</h2>
<h3>Playwright Examples</h3>
<pre><code class="language-bash"># Basic button selection
bestlocator pick https://playwright.dev --framework playwright
# Output: page.getByRole('button', { name: 'Get started' })

# Form input selection  
bestlocator pick https://httpbin.org/forms/post --framework playwright
# Output: page.getByLabel('Customer name')

# Link selection
bestlocator pick https://example.com --framework playwright  
# Output: page.getByRole('link', { name: 'More information...' })
</code></pre>
<h3>Selenium Examples</h3>
<pre><code class="language-bash"># Button with XPath
bestlocator pick https://selenium.dev --framework selenium
# Output: driver.findElement(By.xpath("//button[text()='Download']"))

# Input field with CSS selector
bestlocator pick https://httpbin.org/forms/post --framework selenium
# Output: driver.findElement(By.cssSelector("input[name='custname']"))

# Complex element
bestlocator pick https://complex-site.com --framework selenium
# Output: driver.findElement(By.xpath("//div[@class='header']//button[contains(text(), 'Login')]"))
</code></pre>
<h3>Cypress Examples</h3>
<pre><code class="language-bash"># Data attribute preferred
bestlocator pick https://cypress.io --framework cypress
# Output: cy.get('[data-cy="get-started"]')

# Text-based selection
bestlocator pick https://example.com --framework cypress
# Output: cy.contains('button', 'Click me')

# Complex selector
bestlocator pick https://app.example.com --framework cypress
# Output: cy.get('.navbar').find('button').contains('Login')
</code></pre>
<hr>
<h2>🤖 AI-Enhanced Selection</h2>
<h3>Using OpenAI</h3>
<h4>Setup</h4>
<pre><code class="language-bash">export OPENAI_API_KEY=sk-your-api-key-here
</code></pre>
<h4>Enhanced Selection</h4>
<pre><code class="language-bash">bestlocator pick https://complex-app.com
</code></pre>
<p><strong>AI Benefits:</strong></p>
<ul>
<li><strong>Semantic Understanding:</strong> Recognizes button purposes even with generic classes</li>
<li><strong>Context Awareness:</strong> Understands element relationships</li>
<li><strong>Robust Selectors:</strong> Generates selectors that resist UI changes</li>
</ul>
<p><strong>Example AI Output:</strong></p>
<pre><code class="language-javascript">// Traditional tool might generate:
page.locator('div.css-1x2y3z4 &gt; button.css-5a6b7c8')

// Best-Locator AI generates:
page.getByRole('button', { name: 'Submit Order' })
</code></pre>
<h3>Using Ollama (Local AI)</h3>
<h4>Setup</h4>
<pre><code class="language-bash"># Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Download model
ollama pull llama3.1

# Start service
ollama serve
</code></pre>
<h4>Usage</h4>
<pre><code class="language-bash">bestlocator pick https://your-site.com --provider ollama
</code></pre>
<p><strong>Benefits:</strong></p>
<ul>
<li><strong>Privacy:</strong> All processing happens locally</li>
<li><strong>No API Costs:</strong> Free to use</li>
<li><strong>Offline Capable:</strong> Works without internet</li>
</ul>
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
<h3>Form Testing</h3>
<pre><code class="language-bash"># Complex form on test site
bestlocator pick-multiple https://httpbin.org/forms/post

# Expected selectors:
# page.getByLabel('Customer name')
# page.getByLabel('Telephone')  
# page.getByLabel('E-mail address')
# page.getByRole('button', { name: 'Submit order' })
</code></pre>
<h3>Navigation Testing</h3>
<pre><code class="language-bash"># Website navigation elements
bestlocator pick-toggle https://docs.example.com

# Navigate naturally, then select:
# - Main navigation links
# - Sidebar menu items  
# - Breadcrumb elements
# - Search functionality
</code></pre>
<hr>
<h2>💡 Pro Tips</h2>
<h3>1. Choosing the Right Command</h3>
<ul>
<li><strong><code>pick</code></strong> - Single element, quick selector generation</li>
<li><strong><code>pick-multiple</code></strong> - Test suite setup, multiple elements at once</li>
<li><strong><code>pick-toggle</code></strong> - Complex workflows, exploring applications</li>
<li><strong><code>validate</code></strong> - Testing existing selectors, debugging</li>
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
<h3>3. Framework Selection Guide</h3>

Framework | Best For | Selector Style
-- | -- | --
Playwright | Modern web apps | Role-based, semantic
Selenium | Cross-browser testing | XPath, CSS selectors
Cypress | E2E testing | Data attributes, commands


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
<h3>Test Suite Creation</h3>
<pre><code class="language-bash"># Generate selectors for login flow
bestlocator pick-multiple https://app.example.com/login

# Copy generated selectors to your test file:
</code></pre>
<pre><code class="language-javascript">// login.spec.js
const { test, expect } = require('@playwright/test');

test('user can login', async ({ page }) =&gt; {
  await page.goto('https://app.example.com/login');
  
  // Generated with Best-Locator:
  await page.getByLabel('Email').fill('user@example.com');
  await page.getByLabel('Password').fill('password123');
  await page.getByRole('button', { name: 'Sign in' }).click();
  
  await expect(page.getByText('Welcome back!')).toBeVisible();
});
</code></pre>
<h3>Page Object Integration</h3>
<pre><code class="language-javascript">// page-objects/LoginPage.js
class LoginPage {
  constructor(page) {
    this.page = page;
    // Selectors generated with Best-Locator:
    this.emailInput = page.getByLabel('Email');
    this.passwordInput = page.getByLabel('Password');  
    this.loginButton = page.getByRole('button', { name: 'Sign in' });
  }
  
  async login(email, password) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.loginButton.click();
  }
}
</code></pre>
<hr>
<h2>🎓 Learning Path</h2>
<h3>Beginner (First Week)</h3>
<ol>
<li>Install Best-Locator and verify with <code>hello</code></li>
<li>Practice <code>pick</code> command on simple sites</li>
<li>Try different frameworks (playwright, selenium, cypress)</li>
<li>Learn to validate selectors with <code>validate</code></li>
</ol>
<h3>Intermediate (Second Week)</h3>
<ol>
<li>Use <code>pick-multiple</code> for test suites</li>
<li>Explore <code>pick-toggle</code> for complex workflows</li>
<li>Set up AI provider (OpenAI or Ollama)</li>
<li>Practice on real applications</li>
</ol>
<h3>Advanced (Third Week+)</h3>
<ol>
<li>Integrate with existing test suites</li>
<li>Create page object patterns with generated selectors</li>
<li>Optimize selectors for stability and maintenance</li>
<li>Contribute feedback and use cases to the project</li>
</ol>
<hr>
<p><strong>Ready to dive deeper?</strong> Check out the <strong>FAQ &amp; Troubleshooting</strong> page for solutions to common issues, or explore the <strong>Development Guide</strong> if you want to contribute to Best-Locator!</p></body></html><!--EndFragment-->
</body>
</html>