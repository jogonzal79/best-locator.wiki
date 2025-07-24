# Basic Usage

Essential commands and practical examples to get started with Best-Locator quickly.

## Quick Start Commands

### Version and Help

Check your installation and get help:

- `bestlocator --version`
- `bestlocator -V`
- `bestlocator --help`
- `bestlocator -h`
- `bestlocator help pick`
- `bestlocator help pick-toggle`

### Hello Command

Verify your installation is working:

- `bestlocator hello`

## Core Commands

### 1. Basic Element Selection - `pick`

Select a single element and generate a selector for it.

#### Simple Usage

- `bestlocator pick https://saucedemo.com`

#### With Framework and Language

- `bestlocator pick https://saucedemo.com Playwright JavaScript`
- `bestlocator pick https://saucedemo.com Playwright TypeScript`
- `bestlocator pick https://saucedemo.com Playwright Python`
- `bestlocator pick https://saucedemo.com Playwright Java`
- `bestlocator pick https://saucedemo.com Playwright C#`
- `bestlocator pick https://saucedemo.com Selenium JavaScript`
- `bestlocator pick https://saucedemo.com Selenium TypeScript`
- `bestlocator pick https://saucedemo.com Selenium Python`
- `bestlocator pick https://saucedemo.com Selenium Java`
- `bestlocator pick https://saucedemo.com Selenium C#`
- `bestlocator pick https://saucedemo.com Cypress JavaScript`
- `bestlocator pick https://saucedemo.com Cypress TypeScript`

#### AI-Enhanced Selection

- `bestlocator pick https://saucedemo.com --ai`
- `bestlocator pick https://saucedemo.com --ai --explain`
- `bestlocator pick https://faucet.circle.com Playwright Python --ai`
- `bestlocator pick https://faucet.circle.com Playwright Python --ai --explain`

### 2. Multiple Element Selection - `pick-multiple`

Select multiple elements in sequence without restarting the browser.

- `bestlocator pick-multiple https://saucedemo.com`
- `bestlocator pick-multiple https://saucedemo.com --ai`
- `bestlocator pick-multiple https://saucedemo.com --ai --explain`
- `bestlocator pick-multiple https://faucet.circle.com Playwright Python --ai`
- `bestlocator pick-multiple https://faucet.circle.com Playwright Python --ai --explain`

#### Workflow:

1. Browser opens with the specified URL
2. Click on first element - selector generated
3. Click on second element - selector generated
4. Continue selecting elements
5. Press Escape or close browser to finish

### 3. Interactive Toggle Mode - `pick-toggle`

Navigate through a website organically and select elements as needed.

- `bestlocator pick-toggle https://saucedemo.com`
- `bestlocator pick-toggle https://saucedemo.com --ai`
- `bestlocator pick-toggle https://saucedemo.com --ai --explain`
- `bestlocator pick-toggle https://saucedemo.com Playwright JavaScript`
- `bestlocator pick-toggle https://saucedemo.com Playwright TypeScript`
- `bestlocator pick-toggle https://saucedemo.com Playwright Python`
- `bestlocator pick-toggle https://saucedemo.com Playwright Java`
- `bestlocator pick-toggle https://saucedemo.com Playwright C#`
- `bestlocator pick-toggle https://saucedemo.com Selenium JavaScript`
- `bestlocator pick-toggle https://saucedemo.com Selenium TypeScript`
- `bestlocator pick-toggle https://saucedemo.com Selenium Python`
- `bestlocator pick-toggle https://saucedemo.com Selenium Java`
- `bestlocator pick-toggle https://saucedemo.com Selenium C#`
- `bestlocator pick-toggle https://saucedemo.com Cypress JavaScript`
- `bestlocator pick-toggle https://saucedemo.com Cypress TypeScript`
- `bestlocator pick-toggle https://faucet.circle.com Playwright Python --ai`
- `bestlocator pick-toggle https://faucet.circle.com Playwright Python --ai --explain`

#### Features:

- **Natural Navigation**: Click links, fill forms, interact normally
- **Toggle Selection**: Press `Ctrl+S` to capture selectors, `Ctrl+D` to toggle modes
- **Real-time Feedback**: See selectors generated immediately
- **Session Persistence**: Continue working until you close the browser

#### Usage Tips:

- Use normal browsing to navigate to the elements you need
- Press `Ctrl+S` to capture a selector for the current element
- Press `Ctrl+D` to toggle between navigation and selection modes
- Perfect for complex user flows and dynamic content

### 4. Selector Validation - `validate`

Test if a selector works correctly on a specific page.

- `bestlocator validate https://saucedemo.com "button[data-test='login-button']"`
- `bestlocator validate https://playwright.dev "button[aria-label='Get started']"`

## Configuration Commands

### Configuration Management - `config`

Display current Best-Locator configuration.

- `bestlocator config`

### Initialize Configuration - `init`

Create a sample configuration file in your project.

- `bestlocator init`

Creates: `best-locator.config.json` file with default settings that you can customize.

### URL Aliases - `go`

Use configured URL aliases for quick access to frequently tested sites.

- `bestlocator init`
- `bestlocator go demo`
- `bestlocator go demo Playwright Python`
- `bestlocator go demo --ai`
- `bestlocator go circle Selenium Java --ai --explain`

#### Benefits:

- Quick access to frequently tested URLs
- Team can share common aliases via config file
- Reduce typing for long URLs

## Testing and Diagnostics

### AI Functionality Test - `ai-test`

Test that AI providers are working correctly.

- `bestlocator ai-test`

#### What it tests:

- OpenAI API connection and authentication
- Ollama service availability and model access
- AI response validation and parsing
- Provider fallback mechanisms

## Framework and Language Examples

### Playwright Commands

- `bestlocator pick https://saucedemo.com Playwright JavaScript`
- `bestlocator pick https://saucedemo.com Playwright TypeScript`
- `bestlocator pick https://saucedemo.com Playwright Python`
- `bestlocator pick https://saucedemo.com Playwright Java`
- `bestlocator pick https://saucedemo.com Playwright C#`

### Selenium Commands

- `bestlocator pick https://saucedemo.com Selenium JavaScript`
- `bestlocator pick https://saucedemo.com Selenium TypeScript`
- `bestlocator pick https://saucedemo.com Selenium Python`
- `bestlocator pick https://saucedemo.com Selenium Java`
- `bestlocator pick https://saucedemo.com Selenium C#`

### Cypress Commands

- `bestlocator pick https://saucedemo.com Cypress JavaScript`
- `bestlocator pick https://saucedemo.com Cypress TypeScript`

## AI-Enhanced Selection

### Basic AI Commands

- `bestlocator pick https://saucedemo.com --ai`
- `bestlocator pick https://saucedemo.com --ai --explain`
- `bestlocator pick-multiple https://faucet.circle.com --ai`
- `bestlocator pick-toggle https://faucet.circle.com --ai --explain`

### AI with Framework and Language

- `bestlocator pick https://faucet.circle.com Playwright Python --ai`
- `bestlocator pick https://faucet.circle.com Selenium Java --ai --explain`
- `bestlocator pick-toggle https://faucet.circle.com Cypress TypeScript --ai`

## Practical Examples

### E-commerce Testing

- `bestlocator pick-multiple https://saucedemo.com --ai --explain`
- `bestlocator pick https://saucedemo.com Playwright Python --ai`
- `bestlocator pick https://saucedemo.com Selenium Java --ai`
- `bestlocator pick https://saucedemo.com Cypress JavaScript --ai`

### DeFi Application Testing

- `bestlocator pick-toggle https://faucet.circle.com --ai`
- `bestlocator pick https://faucet.circle.com Playwright Python --ai --explain`
- `bestlocator pick-multiple https://faucet.circle.com Selenium JavaScript --ai --explain`

### Interactive Exploration

- `bestlocator pick-toggle https://saucedemo.com`
- `bestlocator pick-toggle https://faucet.circle.com --ai --explain`

## Pro Tips

### 1. Choosing the Right Command

- `pick`: Single element, quick selector generation
- `pick-multiple`: Test suite setup, multiple elements at once
- `pick-toggle`: Complex workflows, exploring applications (use `Ctrl+S`/`Ctrl+D`)
- `validate`: Testing existing selectors, debugging
- `go`: Quick access using URL aliases
- `config`: Check current settings
- `init`: Setup project configuration
- `ai-test`: Verify AI providers are working

### 2. Site Selection Best Practices

**Good Test Sites**:

- `bestlocator pick https://playwright.dev`
- `bestlocator pick https://saucedemo.com`
- `bestlocator pick https://faucet.circle.com`

### 3. Framework and Language Selection Guide

| Framework  | Languages                              | Best For                |
|------------|----------------------------------------|-------------------------|
| Playwright | JavaScript, TypeScript, Python, Java, C# | Modern web apps         |
| Selenium   | JavaScript, TypeScript, Python, Java, C# | Cross-browser testing   |
| Cypress    | JavaScript, TypeScript                 | E2E testing             |

### 4. AI Enhancement Guidelines

**When to Use `--ai`**:

- Complex UI components without clear attributes
- Dynamic content that changes frequently
- Elements with generic class names
- When you need semantic understanding

**When to Use `--explain`**:

- Learning how selectors are chosen
- Debugging selector quality issues
- Understanding AI reasoning
- Training team members

#### Examples:

- `bestlocator pick https://saucedemo.com`
- `bestlocator pick https://saucedemo.com --ai`
- `bestlocator pick https://saucedemo.com --ai --explain`

## Workflow Integration

### Project Setup with Configuration

- `bestlocator init`
- `bestlocator go staging --ai`
- `bestlocator go prod Selenium Python --ai --explain`

### Test Suite Creation

- `bestlocator pick-multiple demo --ai`
- `bestlocator pick-multiple https://saucedemo.com Playwright TypeScript --ai`

## Learning Path

### Beginner (First Week)

- Install Best-Locator and verify with `bestlocator hello`
- Check version and help: `bestlocator --version`, `bestlocator --help`
- Initialize configuration: `bestlocator init`
- Practice `pick` command on simple sites
- Try different frameworks and languages
- Learn to validate selectors with `validate`
- Test AI functionality with `ai-test`

### Intermediate (Second Week)

- Set up URL aliases in configuration file
- Use `go` command for quick access to test sites
- Use `pick-multiple` for test suites
- Explore `pick-toggle` with `Ctrl+S`/`Ctrl+D` shortcuts
- Set up AI provider (OpenAI or Ollama)
- Practice on real applications with `--ai` and `--explain`

### Advanced (Third Week+)

- Integrate with existing test suites
- Create page object patterns with generated selectors
- Optimize selectors for stability and maintenance
- Use configuration files for team standardization
- Contribute feedback and use cases to the project

Ready to dive deeper? Check out the [FAQ & Troubleshooting](#) page for solutions to common issues, or explore the [Development Guide](#) if you want to contribute to Best-Locator!