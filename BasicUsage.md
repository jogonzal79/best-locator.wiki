# Basic Usage

Essential commands and practical examples to get started with **Best-Locator** quickly.

## 🚀 Quick Start Commands

### ✅ Version and Help
```bash
bestlocator --version
bestlocator -V
bestlocator --help
bestlocator -h
bestlocator help [command]
```

### 👋 Hello Command
Verify installation:
```bash
bestlocator hello
```

---

## 🌐 Web Testing Commands

### 1. Basic Element Selection – `pick`
Generate a selector for a single element.

```bash
# Basic usage
bestlocator pick <url> [framework] [language]

# Examples
bestlocator pick https://your-app.com
bestlocator pick https://your-app.com --ai --explain
bestlocator pick https://your-app.com --stack react
bestlocator pick https://your-app.com playwright typescript --ai --stack vue
```

### 2. Multiple Element Selection – `pick-multiple`
Generate selectors for multiple elements in sequence.

```bash
# Basic usage
bestlocator pick-multiple <url> [framework] [language]

# Examples
bestlocator pick-multiple https://your-app.com --ai
bestlocator pick-multiple https://your-app.com --stack angular --ai --explain
```

**Workflow:**
1. Browser opens
2. Click elements to generate selectors
3. Continue selecting as needed
4. Press `Esc` or close browser to finish

### 3. Professional Toggle Mode – `pick-toggle` ⭐
Navigate freely and toggle between navigation and capture modes.

```bash
# Basic usage
bestlocator pick-toggle <url> [framework] [language]

# Examples
bestlocator pick-toggle https://your-app.com --ai --explain --stack react
bestlocator pick-toggle https://your-app.com playwright python --ai
```

**Professional Workflow:**
1. **Navigate freely**: Browse through your app naturally (login, multi-step flows)
2. **Visual Controls**: Click "CAPTURE" button or press `CTRL+S` to start selecting
3. **Smart Selection**: Click elements with real-time visual feedback
4. **Seamless Navigation**: Click "NAV" button or press `CTRL+D` to continue browsing  
5. **Complete Session**: Click "FINISH" or press `ESC` to get all selectors

### 4. Selector Validation – `validate`
```bash
bestlocator validate <url> <selector>

# Examples
bestlocator validate https://your-app.com "button[data-test='login-button']"
bestlocator validate https://playwright.dev "button[aria-label='Get started']"
```

---

## 📱 Mobile Testing Commands

### 1. Mobile Element Selection – `pick-mobile`
```bash
bestlocator pick-mobile <app-path> [platform] [language]

# Examples
bestlocator pick-mobile path/to/app.apk android
bestlocator pick-mobile path/to/app.app ios typescript
```

### 2. Multiple Mobile Elements – `pick-mobile-multiple`
```bash
bestlocator pick-mobile-multiple <app-path> [platform] [language]

# Examples
bestlocator pick-mobile-multiple path/to/app.apk android python
```

### 3. Mobile Inspector – `mobile-inspector` ⭐
Interactive visual mobile app inspector.

```bash
bestlocator mobile-inspector <app-path> [platform]

# Examples
bestlocator mobile-inspector path/to/app.apk android
bestlocator mobile-inspector path/to/app.app ios
```

**Professional Mobile Workflow:**
1. **Navigate naturally** on your device/emulator
2. **Visual Inspector** opens at http://localhost:8100 with live screenshots
3. **Interactive Selection** - click elements directly on the screenshot
4. **Generate Code** - get production-ready selectors instantly

---

## ⚙️ Configuration Commands

### Configuration Management – `config`
```bash
bestlocator config
```

### Initialize Config – `init`
```bash
bestlocator init
# Creates: best-locator.config.js
```

### URL Aliases – `go`
```bash
bestlocator go <alias> [options]

# Examples
bestlocator go local --ai --stack react
bestlocator go staging playwright typescript --ai --explain
```

---

## 🧪 Testing & Diagnostics

### AI Test – `ai-test`
```bash
bestlocator ai-test
```

**What it checks:**
- OpenAI/Ollama connection
- AI model availability
- Selector parsing
- Provider fallback logic

---

## 🏗️ Framework-Aware Selection

Best-Locator adapts its selector generation strategy based on your project's technology stack:

### Using Stack Options
```bash
# React project - prioritizes data-testid and React patterns
bestlocator pick-toggle https://react-app.com --stack react --ai

# Angular project - recognizes ng-* directives  
bestlocator pick-toggle https://angular-app.com --stack angular --ai

# Vue project - understands Vue-specific attributes
bestlocator pick-toggle https://vue-app.com --stack vue --ai
```

### Supported Stacks

| Stack | Framework | Optimizations |
|-------|-----------|---------------|
| `react` | React.js | `data-testid`, accessible roles, React DevTools |
| `vue` | Vue.js | Vue directives, component patterns |  
| `angular` | Angular | `ng-*` directives, `formControlName` |
| `aspnet` | ASP.NET | Server-rendered patterns, stable `id` conventions |
| `svelte` | Svelte | Svelte component patterns and bindings |
| `lit` | LitElement | Custom elements and shadow DOM patterns |
| `vanilla` | None | Semantic HTML and standard web patterns |
| `custom` | Custom | Specialized or mixed-framework applications |

---

## 🌐 Framework & Language Examples

### Supported Combinations

| Framework | Languages | Example |
|-----------|-----------|---------|
| **Playwright** | JavaScript, TypeScript, Python, Java, C# | `bestlocator pick https://your-app.com playwright python --ai` |
| **Selenium** | JavaScript, TypeScript, Python, Java, C# | `bestlocator pick https://your-app.com selenium java --ai` |
| **Cypress** | JavaScript, TypeScript | `bestlocator pick https://your-app.com cypress typescript --ai` |
| **TestCafe** | JavaScript, TypeScript | `bestlocator pick https://your-app.com testcafe javascript --ai` |
| **WebdriverIO** | JavaScript, TypeScript | `bestlocator pick https://your-app.com webdriverio typescript --ai` |

### Mobile (Appium)

| Platform | Languages | Example |
|----------|-----------|---------|
| **Android** | JavaScript, TypeScript, Python, Java, C# | `bestlocator pick-mobile app.apk android python` |
| **iOS** | JavaScript, TypeScript, Python, Java, C# | `bestlocator pick-mobile app.app ios typescript` |

---

## 💡 Command Reference

### Core Flags

| Flag | Description | Example |
|------|-------------|---------|
| `--ai` | Enable AI-powered selector generation | `bestlocator pick https://app.com --ai` |
| `--explain` | Get AI explanation of selector choice | `bestlocator pick https://app.com --ai --explain` |
| `--stack <framework>` | Specify technology stack | `bestlocator pick https://app.com --stack react` |

### Command Patterns

```bash
# Basic pattern
bestlocator <command> <target> [framework] [language] [options]

# Web examples
bestlocator pick https://app.com --ai --stack react
bestlocator pick-toggle https://app.com playwright typescript --ai --explain

# Mobile examples  
bestlocator mobile-inspector app.apk android
bestlocator pick-mobile app.app ios python
```

---

## 🎯 Choosing the Right Command

| Command | Best Use Case | Key Features |
|---------|---------------|--------------|
| `pick` | Quick single selector | Fast, simple element selection |
| `pick-multiple` | Test suites and workflows | Sequential element capture |
| `pick-toggle` ⭐ | Complex navigation + selectors | Professional visual controls, cross-page sessions |
| `mobile-inspector` ⭐ | Mobile app testing | Visual screenshot interface |
| `validate` | Confirm selector validity | Test existing selectors |
| `go` | URL shortcuts | Predefined URL aliases |

---

## 🧠 Pro Tips

### 1. When to Use AI Enhancement

| Use `--ai` When | Use `--explain` When |
|-----------------|---------------------|
| Complex or dynamic elements | Learning selector logic |
| No helpful attributes available | Debugging selector quality |
| Semantic matching needed | Understanding AI reasoning |
| Framework-specific patterns | Training team members |

### 2. Framework-Aware Benefits

```bash
# Without stack awareness
bestlocator pick https://react-app.com
# Might generate: page.locator('.btn.btn-primary.mb-3')

# With React stack awareness  
bestlocator pick https://react-app.com --stack react
# Generates: page.getByTestId('submit-button')
```

### 3. Recommended Test Sites
```bash
bestlocator pick https://playwright.dev --ai
bestlocator pick-toggle https://saucedemo.com --stack react --ai
bestlocator pick https://faucet.circle.com --stack vue --ai --explain
```

---

## 📁 Workflow Integration

### Project Setup
```bash
# Initialize project configuration
bestlocator init

# Set up URL aliases and default stack
# Edit best-locator.config.js to add:
# - defaultStack: 'react'
# - urls: { local: 'http://localhost:3000' }

# Use with project settings
bestlocator go local --ai
```

### Test Suite Creation
```bash
# Generate selectors for entire user flow
bestlocator pick-toggle https://your-app.com --stack react --ai --explain

# Mobile test suite
bestlocator mobile-inspector path/to/app.apk android
```

---

## 📚 Learning Path

### Beginner – Week 1
1. **Install and verify**: `bestlocator hello`
2. **Basic commands**: `pick`, `validate`, `init`
3. **Try different frameworks**: playwright, selenium, cypress
4. **Test AI setup**: `bestlocator ai-test`

### Intermediate – Week 2
1. **Configuration**: Set up URL aliases and default stack
2. **Professional modes**: `pick-toggle` for web, `mobile-inspector` for mobile
3. **Framework awareness**: Practice with `--stack` option
4. **AI enhancement**: Use `--ai` and `--explain` flags

### Advanced – Week 3+
1. **Team integration**: Shared config files and workflows
2. **Complex scenarios**: Multi-page flows with toggle mode
3. **Mobile testing**: Complete iOS and Android workflows
4. **Page Object Models**: Generate selectors for maintainable test architecture

---

**Next Steps:** Check out **[Framework Support](Framework-Support)** to learn about all supported testing frameworks and languages!