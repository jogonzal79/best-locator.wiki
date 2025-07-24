# 🧭 Basic Usage – Best-Locator CLI

Essential commands and practical examples to get started with **Best-Locator** quickly.

---

## 🚀 Quick Start Commands

### ✅ Version and Help
```bash
bestlocator --version
bestlocator -V
bestlocator --help
bestlocator -h
bestlocator help pick
bestlocator help pick-toggle
```

### 👋 Hello Command
Verify installation:
```bash
bestlocator hello
```

---

## 🔧 Core Commands

### 1. Basic Element Selection – `pick`
Generate a selector for a single element.

| Usage                  | Example                                                                 |
|------------------------|-------------------------------------------------------------------------|
| Basic                  | `bestlocator pick https://saucedemo.com`                                |
| AI Enhanced            | `bestlocator pick https://saucedemo.com --ai`                           |
| AI + Explain           | `bestlocator pick https://saucedemo.com --ai --explain`                 |
| AI with Framework      | `bestlocator pick https://faucet.circle.com Playwright Python --ai`     |
| AI + Explain + FW/Lang | `bestlocator pick https://faucet.circle.com Playwright Python --ai --explain` |

---

### 2. Multiple Element Selection – `pick-multiple`

Generate selectors for multiple elements in sequence.

| Usage                  | Example                                                                 |
|------------------------|-------------------------------------------------------------------------|
| Basic                  | `bestlocator pick-multiple https://saucedemo.com`                       |
| AI Enhanced            | `bestlocator pick-multiple https://saucedemo.com --ai`                  |
| AI + Explain           | `bestlocator pick-multiple https://saucedemo.com --ai --explain`        |
| AI + FW/Lang           | `bestlocator pick-multiple https://faucet.circle.com Playwright Python --ai` |
| AI + Explain + FW/Lang | `bestlocator pick-multiple https://faucet.circle.com Playwright Python --ai --explain` |

#### Workflow:
1. Browser opens
2. Click to generate selectors
3. Continue selecting
4. Press `Esc` or close browser to finish

---

### 3. Interactive Toggle Mode – `pick-toggle`

| Usage                  | Example                                                                 |
|------------------------|-------------------------------------------------------------------------|
| Basic                  | `bestlocator pick-toggle https://saucedemo.com`                         |
| AI Enhanced            | `bestlocator pick-toggle https://saucedemo.com --ai`                    |
| AI + Explain           | `bestlocator pick-toggle https://saucedemo.com --ai --explain`          |
| AI + FW/Lang           | `bestlocator pick-toggle https://faucet.circle.com Playwright Python --ai` |
| AI + Explain + FW/Lang | `bestlocator pick-toggle https://faucet.circle.com Playwright Python --ai --explain` |

#### Features:
- Navigate organically
- Press `Ctrl+S` to capture
- Press `Ctrl+D` to toggle
- Live feedback, no browser reloads

---

### 4. Selector Validation – `validate`
```bash
bestlocator validate https://saucedemo.com "button[data-test='login-button']"
bestlocator validate https://playwright.dev "button[aria-label='Get started']"
```

---

## ⚙️ Configuration Commands

### Configuration Management – `config`
```bash
bestlocator config
```

### Initialize Config – `init`
```bash
bestlocator init
# Creates: best-locator.config.json
```

### URL Aliases – `go`

| Usage                       | Description                          |
|----------------------------|--------------------------------------|
| `bestlocator go demo`      | Open a predefined site               |
| `bestlocator go demo --ai` | Use AI on alias                      |
| `bestlocator go circle Selenium Java --ai --explain` | Full config usage |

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

## 🌐 Framework & Language Examples

| Framework  | Languages                            | Example Command                                                  |
|------------|--------------------------------------|------------------------------------------------------------------|
| Playwright | JavaScript, TypeScript, Python, Java, C# | `bestlocator pick https://saucedemo.com Playwright Python`     |
| Selenium   | JavaScript, TypeScript, Python, Java, C# | `bestlocator pick https://saucedemo.com Selenium Java`         |
| Cypress    | JavaScript, TypeScript               | `bestlocator pick https://saucedemo.com Cypress JavaScript`     |

---

## 💡 Practical Use Cases

### E-commerce Testing
```bash
bestlocator pick-multiple https://saucedemo.com --ai --explain
bestlocator pick https://saucedemo.com Playwright Python --ai
```

### DeFi App Testing
```bash
bestlocator pick-toggle https://faucet.circle.com --ai
bestlocator pick-multiple https://faucet.circle.com Selenium JavaScript --ai --explain
```

### Interactive Exploration
```bash
bestlocator pick-toggle https://saucedemo.com
```

---

## 🧠 Pro Tips

### 1. Choosing the Right Command

| Command      | Best Use Case                         |
|--------------|----------------------------------------|
| `pick`       | Quick selector generation              |
| `pick-multiple` | Test suites and workflows         |
| `pick-toggle`   | Complex navigation + selectors    |
| `validate`   | Confirm selector validity              |
| `go`         | URL shortcuts                          |
| `config`     | Show current settings                  |
| `init`       | Project setup                          |
| `ai-test`    | Verify AI setup                        |

---

### 2. Recommended Test Sites
```bash
bestlocator pick https://playwright.dev
bestlocator pick https://saucedemo.com
bestlocator pick https://faucet.circle.com
```

---

### 3. Framework & Language Guide

| Framework  | Supported Languages                    | Ideal Use Case              |
|------------|-----------------------------------------|-----------------------------|
| Playwright | JS, TS, Python, Java, C#                | Modern web apps             |
| Selenium   | JS, TS, Python, Java, C#                | Cross-browser testing       |
| Cypress    | JS, TS                                  | Fast E2E testing            |

---

### 4. AI Enhancements

| When to Use `--ai`            | When to Use `--explain`               |
|------------------------------|---------------------------------------|
| Complex or dynamic elements  | Learn selector logic                  |
| No helpful attributes        | Debug selector quality                |
| Semantic matching needed     | Understand AI reasoning               |

---

## 📁 Workflow Integration

### Project Setup
```bash
bestlocator init
bestlocator go staging --ai
```

### Suite Creation
```bash
bestlocator pick-multiple https://saucedemo.com Playwright TypeScript --ai
```

---

## 📚 Learning Path

### Beginner – Week 1
- Install and run `bestlocator hello`
- Learn `pick`, `validate`, `init`, `ai-test`
- Try different frameworks/languages

### Intermediate – Week 2
- Set URL aliases
- Use `pick-multiple` and `pick-toggle`
- Practice with `--ai` and `--explain`

### Advanced – Week 3+
- Integrate with test suites
- Create Page Object Models
- Use team-shared config files
