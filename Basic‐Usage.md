<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Basic Usage</h1>
<p>Essential commands and practical examples to get started with Best-Locator quickly.</p>
<h2>Quick Start Commands</h2>
<h3>Version and Help</h3>
<p>Check your installation and get help:</p>
<ul>
<li><code>bestlocator --version</code></li>
<li><code>bestlocator -V</code></li>
<li><code>bestlocator --help</code></li>
<li><code>bestlocator -h</code></li>
<li><code>bestlocator help pick</code></li>
<li><code>bestlocator help pick-toggle</code></li>
</ul>
<h3>Hello Command</h3>
<p>Verify your installation is working:</p>
<ul>
<li><code>bestlocator hello</code></li>
</ul>
<h2>Core Commands</h2>
<h3>1. Basic Element Selection - <code>pick</code></h3>
<p>Select a single element and generate a selector for it.</p>
<h4>Simple Usage</h4>
<ul>
<li><code>bestlocator pick https://saucedemo.com</code></li>
</ul>
<h4>With Framework and Language</h4>
<ul>
<li><code>bestlocator pick https://saucedemo.com Playwright JavaScript</code></li>
<li><code>bestlocator pick https://saucedemo.com Playwright TypeScript</code></li>
<li><code>bestlocator pick https://saucedemo.com Playwright Python</code></li>
<li><code>bestlocator pick https://saucedemo.com Playwright Java</code></li>
<li><code>bestlocator pick https://saucedemo.com Playwright C#</code></li>
<li><code>bestlocator pick https://saucedemo.com Selenium JavaScript</code></li>
<li><code>bestlocator pick https://saucedemo.com Selenium TypeScript</code></li>
<li><code>bestlocator pick https://saucedemo.com Selenium Python</code></li>
<li><code>bestlocator pick https://saucedemo.com Selenium Java</code></li>
<li><code>bestlocator pick https://saucedemo.com Selenium C#</code></li>
<li><code>bestlocator pick https://saucedemo.com Cypress JavaScript</code></li>
<li><code>bestlocator pick https://saucedemo.com Cypress TypeScript</code></li>
</ul>
<h4>AI-Enhanced Selection</h4>
<ul>
<li><code>bestlocator pick https://saucedemo.com --ai</code></li>
<li><code>bestlocator pick https://saucedemo.com --ai --explain</code></li>
<li><code>bestlocator pick https://faucet.circle.com Playwright Python --ai</code></li>
<li><code>bestlocator pick https://faucet.circle.com Playwright Python --ai --explain</code></li>
</ul>
<h3>2. Multiple Element Selection - <code>pick-multiple</code></h3>
<p>Select multiple elements in sequence without restarting the browser.</p>
<ul>
<li><code>bestlocator pick-multiple https://saucedemo.com</code></li>
<li><code>bestlocator pick-multiple https://saucedemo.com --ai</code></li>
<li><code>bestlocator pick-multiple https://saucedemo.com --ai --explain</code></li>
<li><code>bestlocator pick-multiple https://faucet.circle.com Playwright Python --ai</code></li>
<li><code>bestlocator pick-multiple https://faucet.circle.com Playwright Python --ai --explain</code></li>
</ul>
<h4>Workflow:</h4>
<ol>
<li>Browser opens with the specified URL</li>
<li>Click on first element - selector generated</li>
<li>Click on second element - selector generated</li>
<li>Continue selecting elements</li>
<li>Press Escape or close browser to finish</li>
</ol>
<h3>3. Interactive Toggle Mode - <code>pick-toggle</code></h3>
<p>Navigate through a website organically and select elements as needed.</p>
<ul>
<li><code>bestlocator pick-toggle https://saucedemo.com</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com --ai</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com --ai --explain</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com Playwright JavaScript</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com Playwright TypeScript</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com Playwright Python</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com Playwright Java</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com Playwright C#</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com Selenium JavaScript</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com Selenium TypeScript</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com Selenium Python</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com Selenium Java</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com Selenium C#</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com Cypress JavaScript</code></li>
<li><code>bestlocator pick-toggle https://saucedemo.com Cypress TypeScript</code></li>
<li><code>bestlocator pick-toggle https://faucet.circle.com Playwright Python --ai</code></li>
<li><code>bestlocator pick-toggle https://faucet.circle.com Playwright Python --ai --explain</code></li>
</ul>
<h4>Features:</h4>
<ul>
<li><strong>Natural Navigation</strong>: Click links, fill forms, interact normally</li>
<li><strong>Toggle Selection</strong>: Press <code>Ctrl+S</code> to capture selectors, <code>Ctrl+D</code> to toggle modes</li>
<li><strong>Real-time Feedback</strong>: See selectors generated immediately</li>
<li><strong>Session Persistence</strong>: Continue working until you close the browser</li>
</ul>
<h4>Usage Tips:</h4>
<ul>
<li>Use normal browsing to navigate to the elements you need</li>
<li>Press <code>Ctrl+S</code> to capture a selector for the current element</li>
<li>Press <code>Ctrl+D</code> to toggle between navigation and selection modes</li>
<li>Perfect for complex user flows and dynamic content</li>
</ul>
<h3>4. Selector Validation - <code>validate</code></h3>
<p>Test if a selector works correctly on a specific page.</p>
<ul>
<li><code>bestlocator validate https://saucedemo.com "button[data-test='login-button']"</code></li>
<li><code>bestlocator validate https://playwright.dev "button[aria-label='Get started']"</code></li>
</ul>
<h2>Configuration Commands</h2>
<h3>Configuration Management - <code>config</code></h3>
<p>Display current Best-Locator configuration.</p>
<ul>
<li><code>bestlocator config</code></li>
</ul>
<h3>Initialize Configuration - <code>init</code></h3>
<p>Create a sample configuration file in your project.</p>
<ul>
<li><code>bestlocator init</code></li>
</ul>
<p>Creates: <code>best-locator.config.json</code> file with default settings that you can customize.</p>
<h3>URL Aliases - <code>go</code></h3>
<p>Use configured URL aliases for quick access to frequently tested sites.</p>
<ul>
<li><code>bestlocator init</code></li>
<li><code>bestlocator go demo</code></li>
<li><code>bestlocator go demo Playwright Python</code></li>
<li><code>bestlocator go demo --ai</code></li>
<li><code>bestlocator go circle Selenium Java --ai --explain</code></li>
</ul>
<h4>Benefits:</h4>
<ul>
<li>Quick access to frequently tested URLs</li>
<li>Team can share common aliases via config file</li>
<li>Reduce typing for long URLs</li>
</ul>
<h2>Testing and Diagnostics</h2>
<h3>AI Functionality Test - <code>ai-test</code></h3>
<p>Test that AI providers are working correctly.</p>
<ul>
<li><code>bestlocator ai-test</code></li>
</ul>
<h4>What it tests:</h4>
<ul>
<li>OpenAI API connection and authentication</li>
<li>Ollama service availability and model access</li>
<li>AI response validation and parsing</li>
<li>Provider fallback mechanisms</li>
</ul>
<h2>Framework and Language Examples</h2>
<h3>Playwright Commands</h3>
<ul>
<li><code>bestlocator pick https://saucedemo.com Playwright JavaScript</code></li>
<li><code>bestlocator pick https://saucedemo.com Playwright TypeScript</code></li>
<li><code>bestlocator pick https://saucedemo.com Playwright Python</code></li>
<li><code>bestlocator pick https://saucedemo.com Playwright Java</code></li>
<li><code>bestlocator pick https://saucedemo.com Playwright C#</code></li>
</ul>
<h3>Selenium Commands</h3>
<ul>
<li><code>bestlocator pick https://saucedemo.com Selenium JavaScript</code></li>
<li><code>bestlocator pick https://saucedemo.com Selenium TypeScript</code></li>
<li><code>bestlocator pick https://saucedemo.com Selenium Python</code></li>
<li><code>bestlocator pick https://saucedemo.com Selenium Java</code></li>
<li><code>bestlocator pick https://saucedemo.com Selenium C#</code></li>
</ul>
<h3>Cypress Commands</h3>
<ul>
<li><code>bestlocator pick https://saucedemo.com Cypress JavaScript</code></li>
<li><code>bestlocator pick https://saucedemo.com Cypress TypeScript</code></li>
</ul>
<h2>AI-Enhanced Selection</h2>
<h3>Basic AI Commands</h3>
<ul>
<li><code>bestlocator pick https://saucedemo.com --ai</code></li>
<li><code>bestlocator pick https://saucedemo.com --ai --explain</code></li>
<li><code>bestlocator pick-multiple https://faucet.circle.com --ai</code></li>
<li><code>bestlocator pick-toggle https://faucet.circle.com --ai --explain</code></li>
</ul>
<h3>AI with Framework and Language</h3>
<ul>
<li><code>bestlocator pick https://faucet.circle.com Playwright Python --ai</code></li>
<li><code>bestlocator pick https://faucet.circle.com Selenium Java --ai --explain</code></li>
<li><code>bestlocator pick-toggle https://faucet.circle.com Cypress TypeScript --ai</code></li>
</ul>
<h2>Practical Examples</h2>
<h3>E-commerce Testing</h3>
<ul>
<li><code>bestlocator pick-multiple https://saucedemo.com --ai --explain</code></li>
<li><code>bestlocator pick https://saucedemo.com Playwright Python --ai</code></li>
<li><code>bestlocator pick https://saucedemo.com Selenium Java --ai</code></li>
<li><code>bestlocator pick https://saucedemo.com Cypress JavaScript --ai</code></li>
</ul>
<h3>DeFi Application Testing</h3>
<ul>
<li><code>bestlocator pick-toggle https://faucet.circle.com --ai</code></li>
<li><code>bestlocator pick https://faucet.circle.com Playwright Python --ai --explain</code></li>
<li><code>bestlocator pick-multiple https://faucet.circle.com Selenium JavaScript --ai --explain</code></li>
</ul>
<h3>Interactive Exploration</h3>
<ul>
<li><code>bestlocator pick-toggle https://saucedemo.com</code></li>
<li><code>bestlocator pick-toggle https://faucet.circle.com --ai --explain</code></li>
</ul>
<h2>Pro Tips</h2>
<h3>1. Choosing the Right Command</h3>
<ul>
<li><code>pick</code>: Single element, quick selector generation</li>
<li><code>pick-multiple</code>: Test suite setup, multiple elements at once</li>
<li><code>pick-toggle</code>: Complex workflows, exploring applications (use <code>Ctrl+S</code>/<code>Ctrl+D</code>)</li>
<li><code>validate</code>: Testing existing selectors, debugging</li>
<li><code>go</code>: Quick access using URL aliases</li>
<li><code>config</code>: Check current settings</li>
<li><code>init</code>: Setup project configuration</li>
<li><code>ai-test</code>: Verify AI providers are working</li>
</ul>
<h3>2. Site Selection Best Practices</h3>
<p><strong>Good Test Sites</strong>:</p>
<ul>
<li><code>bestlocator pick https://playwright.dev</code></li>
<li><code>bestlocator pick https://saucedemo.com</code></li>
<li><code>bestlocator pick https://faucet.circle.com</code></li>
</ul>
<h3>3. Framework and Language Selection Guide</h3>

Framework | Languages | Best For
-- | -- | --
Playwright | JavaScript, TypeScript, Python, Java, C# | Modern web apps
Selenium | JavaScript, TypeScript, Python, Java, C# | Cross-browser testing
Cypress | JavaScript, TypeScript | E2E testing


<h3>4. AI Enhancement Guidelines</h3>
<p><strong>When to Use <code>--ai</code></strong>:</p>
<ul>
<li>Complex UI components without clear attributes</li>
<li>Dynamic content that changes frequently</li>
<li>Elements with generic class names</li>
<li>When you need semantic understanding</li>
</ul>
<p><strong>When to Use <code>--explain</code></strong>:</p>
<ul>
<li>Learning how selectors are chosen</li>
<li>Debugging selector quality issues</li>
<li>Understanding AI reasoning</li>
<li>Training team members</li>
</ul>
<h4>Examples:</h4>
<ul>
<li><code>bestlocator pick https://saucedemo.com</code></li>
<li><code>bestlocator pick https://saucedemo.com --ai</code></li>
<li><code>bestlocator pick https://saucedemo.com --ai --explain</code></li>
</ul>
<h2>Workflow Integration</h2>
<h3>Project Setup with Configuration</h3>
<ul>
<li><code>bestlocator init</code></li>
<li><code>bestlocator go staging --ai</code></li>
<li><code>bestlocator go prod Selenium Python --ai --explain</code></li>
</ul>
<h3>Test Suite Creation</h3>
<ul>
<li><code>bestlocator pick-multiple demo --ai</code></li>
<li><code>bestlocator pick-multiple https://saucedemo.com Playwright TypeScript --ai</code></li>
</ul>
<h2>Learning Path</h2>
<h3>Beginner (First Week)</h3>
<ul>
<li>Install Best-Locator and verify with <code>bestlocator hello</code></li>
<li>Check version and help: <code>bestlocator --version</code>, <code>bestlocator --help</code></li>
<li>Initialize configuration: <code>bestlocator init</code></li>
<li>Practice <code>pick</code> command on simple sites</li>
<li>Try different frameworks and languages</li>
<li>Learn to validate selectors with <code>validate</code></li>
<li>Test AI functionality with <code>ai-test</code></li>
</ul>
<h3>Intermediate (Second Week)</h3>
<ul>
<li>Set up URL aliases in configuration file</li>
<li>Use <code>go</code> command for quick access to test sites</li>
<li>Use <code>pick-multiple</code> for test suites</li>
<li>Explore <code>pick-toggle</code> with <code>Ctrl+S</code>/<code>Ctrl+D</code> shortcuts</li>
<li>Set up AI provider (OpenAI or Ollama)</li>
<li>Practice on real applications with <code>--ai</code> and <code>--explain</code></li>
</ul>
<h3>Advanced (Third Week+)</h3>
<ul>
<li>Integrate with existing test suites</li>
<li>Create page object patterns with generated selectors</li>
<li>Optimize selectors for stability and maintenance</li>
<li>Use configuration files for team standardization</li>
<li>Contribute feedback and use cases to the project</li>
</ul>
<p>Ready to dive deeper? Check out the <a href="https://grok.com/chat/eba95615-16a7-4f10-8fcb-ed673fae2324#">FAQ &amp; Troubleshooting</a> page for solutions to common issues, or explore the <a href="https://grok.com/chat/eba95615-16a7-4f10-8fcb-ed673fae2324#">Development Guide</a> if you want to contribute to Best-Locator!</p></body></html><!--EndFragment-->
</body>
</html>Basic Usage
Essential commands and practical examples to get started with Best-Locator quickly.
Quick Start Commands
Version and Help
Check your installation and get help:

bestlocator --version
bestlocator -V
bestlocator --help
bestlocator -h
bestlocator help pick
bestlocator help pick-toggle

Hello Command
Verify your installation is working:

bestlocator hello

Core Commands
1. Basic Element Selection - pick
Select a single element and generate a selector for it.
Simple Usage

bestlocator pick https://saucedemo.com

With Framework and Language

bestlocator pick https://saucedemo.com Playwright JavaScript
bestlocator pick https://saucedemo.com Playwright TypeScript
bestlocator pick https://saucedemo.com Playwright Python
bestlocator pick https://saucedemo.com Playwright Java
bestlocator pick https://saucedemo.com Playwright C#
bestlocator pick https://saucedemo.com Selenium JavaScript
bestlocator pick https://saucedemo.com Selenium TypeScript
bestlocator pick https://saucedemo.com Selenium Python
bestlocator pick https://saucedemo.com Selenium Java
bestlocator pick https://saucedemo.com Selenium C#
bestlocator pick https://saucedemo.com Cypress JavaScript
bestlocator pick https://saucedemo.com Cypress TypeScript

AI-Enhanced Selection

bestlocator pick https://saucedemo.com --ai
bestlocator pick https://saucedemo.com --ai --explain
bestlocator pick https://faucet.circle.com Playwright Python --ai
bestlocator pick https://faucet.circle.com Playwright Python --ai --explain

2. Multiple Element Selection - pick-multiple
Select multiple elements in sequence without restarting the browser.

bestlocator pick-multiple https://saucedemo.com
bestlocator pick-multiple https://saucedemo.com --ai
bestlocator pick-multiple https://saucedemo.com --ai --explain
bestlocator pick-multiple https://faucet.circle.com Playwright Python --ai
bestlocator pick-multiple https://faucet.circle.com Playwright Python --ai --explain

Workflow:

Browser opens with the specified URL
Click on first element - selector generated
Click on second element - selector generated
Continue selecting elements
Press Escape or close browser to finish

3. Interactive Toggle Mode - pick-toggle
Navigate through a website organically and select elements as needed.

bestlocator pick-toggle https://saucedemo.com
bestlocator pick-toggle https://saucedemo.com --ai
bestlocator pick-toggle https://saucedemo.com --ai --explain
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
bestlocator pick-toggle https://faucet.circle.com Playwright Python --ai
bestlocator pick-toggle https://faucet.circle.com Playwright Python --ai --explain

Features:

Natural Navigation: Click links, fill forms, interact normally
Toggle Selection: Press Ctrl+S to capture selectors, Ctrl+D to toggle modes
Real-time Feedback: See selectors generated immediately
Session Persistence: Continue working until you close the browser

Usage Tips:

Use normal browsing to navigate to the elements you need
Press Ctrl+S to capture a selector for the current element
Press Ctrl+D to toggle between navigation and selection modes
Perfect for complex user flows and dynamic content

4. Selector Validation - validate
Test if a selector works correctly on a specific page.

bestlocator validate https://saucedemo.com "button[data-test='login-button']"
bestlocator validate https://playwright.dev "button[aria-label='Get started']"

Configuration Commands
Configuration Management - config
Display current Best-Locator configuration.

bestlocator config

Initialize Configuration - init
Create a sample configuration file in your project.

bestlocator init

Creates: best-locator.config.json file with default settings that you can customize.
URL Aliases - go
Use configured URL aliases for quick access to frequently tested sites.

bestlocator init
bestlocator go demo
bestlocator go demo Playwright Python
bestlocator go demo --ai
bestlocator go circle Selenium Java --ai --explain

Benefits:

Quick access to frequently tested URLs
Team can share common aliases via config file
Reduce typing for long URLs

Testing and Diagnostics
AI Functionality Test - ai-test
Test that AI providers are working correctly.

bestlocator ai-test

What it tests:

OpenAI API connection and authentication
Ollama service availability and model access
AI response validation and parsing
Provider fallback mechanisms

Framework and Language Examples
Playwright Commands

bestlocator pick https://saucedemo.com Playwright JavaScript
bestlocator pick https://saucedemo.com Playwright TypeScript
bestlocator pick https://saucedemo.com Playwright Python
bestlocator pick https://saucedemo.com Playwright Java
bestlocator pick https://saucedemo.com Playwright C#

Selenium Commands

bestlocator pick https://saucedemo.com Selenium JavaScript
bestlocator pick https://saucedemo.com Selenium TypeScript
bestlocator pick https://saucedemo.com Selenium Python
bestlocator pick https://saucedemo.com Selenium Java
bestlocator pick https://saucedemo.com Selenium C#

Cypress Commands

bestlocator pick https://saucedemo.com Cypress JavaScript
bestlocator pick https://saucedemo.com Cypress TypeScript

AI-Enhanced Selection
Basic AI Commands

bestlocator pick https://saucedemo.com --ai
bestlocator pick https://saucedemo.com --ai --explain
bestlocator pick-multiple https://faucet.circle.com --ai
bestlocator pick-toggle https://faucet.circle.com --ai --explain

AI with Framework and Language

bestlocator pick https://faucet.circle.com Playwright Python --ai
bestlocator pick https://faucet.circle.com Selenium Java --ai --explain
bestlocator pick-toggle https://faucet.circle.com Cypress TypeScript --ai

Practical Examples
E-commerce Testing

bestlocator pick-multiple https://saucedemo.com --ai --explain
bestlocator pick https://saucedemo.com Playwright Python --ai
bestlocator pick https://saucedemo.com Selenium Java --ai
bestlocator pick https://saucedemo.com Cypress JavaScript --ai

DeFi Application Testing

bestlocator pick-toggle https://faucet.circle.com --ai
bestlocator pick https://faucet.circle.com Playwright Python --ai --explain
bestlocator pick-multiple https://faucet.circle.com Selenium JavaScript --ai --explain

Interactive Exploration

bestlocator pick-toggle https://saucedemo.com
bestlocator pick-toggle https://faucet.circle.com --ai --explain

Pro Tips
1. Choosing the Right Command

pick: Single element, quick selector generation
pick-multiple: Test suite setup, multiple elements at once
pick-toggle: Complex workflows, exploring applications (use Ctrl+S/Ctrl+D)
validate: Testing existing selectors, debugging
go: Quick access using URL aliases
config: Check current settings
init: Setup project configuration
ai-test: Verify AI providers are working

2. Site Selection Best Practices
Good Test Sites:

bestlocator pick https://playwright.dev
bestlocator pick https://saucedemo.com
bestlocator pick https://faucet.circle.com

3. Framework and Language Selection Guide



Framework
Languages
Best For



Playwright
JavaScript, TypeScript, Python, Java, C#
Modern web apps


Selenium
JavaScript, TypeScript, Python, Java, C#
Cross-browser testing


Cypress
JavaScript, TypeScript
E2E testing


4. AI Enhancement Guidelines
When to Use --ai:

Complex UI components without clear attributes
Dynamic content that changes frequently
Elements with generic class names
When you need semantic understanding

When to Use --explain:

Learning how selectors are chosen
Debugging selector quality issues
Understanding AI reasoning
Training team members

Examples:

bestlocator pick https://saucedemo.com
bestlocator pick https://saucedemo.com --ai
bestlocator pick https://saucedemo.com --ai --explain

Workflow Integration
Project Setup with Configuration

bestlocator init
bestlocator go staging --ai
bestlocator go prod Selenium Python --ai --explain

Test Suite Creation

bestlocator pick-multiple demo --ai
bestlocator pick-multiple https://saucedemo.com Playwright TypeScript --ai

Learning Path
Beginner (First Week)

Install Best-Locator and verify with bestlocator hello
Check version and help: bestlocator --version, bestlocator --help
Initialize configuration: bestlocator init
Practice pick command on simple sites
Try different frameworks and languages
Learn to validate selectors with validate
Test AI functionality with ai-test

Intermediate (Second Week)

Set up URL aliases in configuration file
Use go command for quick access to test sites
Use pick-multiple for test suites
Explore pick-toggle with Ctrl+S/Ctrl+D shortcuts
Set up AI provider (OpenAI or Ollama)
Practice on real applications with --ai and --explain

Advanced (Third Week+)

Integrate with existing test suites
Create page object patterns with generated selectors
Optimize selectors for stability and maintenance
Use configuration files for team standardization
Contribute feedback and use cases to the project

Ready to dive deeper? Check out the [FAQ & Troubleshooting](https://grok.com/chat/eba95615-16a7-4f10-8fcb-ed673fae2324#) page for solutions to common issues, or explore the [Development Guide](https://grok.com/chat/eba95615-16a7-4f10-8fcb-ed673fae2324#) if you want to contribute to Best-Locator!