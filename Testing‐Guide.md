# Testing Guide

Comprehensive testing strategies for Best-Locator to ensure reliability and quality.

## 🧪 Testing Philosophy

Best-Locator uses a multi-layered testing approach:

1. **Unit Tests** - Test individual components in isolation
2. **Integration Tests** - Test component interactions
3. **End-to-End Tests** - Test complete user workflows
4. **Manual Testing** - Real-world usage validation
5. **Performance Testing** - Ensure acceptable response times

## 🚀 Quick Testing

### Basic Test Suite
Run the basic package tests to verify core functionality:

```bash
node scripts/test-package.js
```

This script tests:
- Package installation and imports
- CLI command registration
- Basic functionality verification
- Build integrity

### Expected Output
```
✅ Package can be imported
✅ Main commands are registered
✅ Build artifacts are present
✅ Basic functionality works
```

## 🔧 Development Testing

### Setting Up Test Environment

1. **Clone and Setup**
   ```bash
   git clone https://github.com/jogonzal79/best-locator.git
   cd best-locator
   npm install
   npm run build
   ```

2. **Prepare Test Sites**
   Use these reliable test websites:
   - `https://playwright.dev` - Modern, well-structured
   - `https://example.com` - Simple, stable
   - `https://httpbin.org/forms/post` - Form testing
   - `https://todomvc.com/examples/react/` - Interactive elements

### Manual Testing Checklist

#### Core Commands Testing
Test each command with different scenarios:

```bash
# Basic element selection
node dist/index.js pick https://playwright.dev

# Multiple element selection
node dist/index.js pick-multiple https://playwright.dev

# Interactive toggle mode
node dist/index.js pick-toggle https://playwright.dev

# Validation command
node dist/index.js validate "button[aria-label='Get started']" https://playwright.dev
```

#### Framework Output Testing
Verify correct output for each supported framework:

```bash
# Playwright format (default)
node dist/index.js pick https://example.com --framework playwright

# Selenium format
node dist/index.js pick https://example.com --framework selenium

# Cypress format
node dist/index.js pick https://example.com --framework cypress
```

#### AI Provider Testing
Test both AI providers if available:

```bash
# OpenAI testing
OPENAI_API_KEY=your-key node dist/index.js pick https://complex-site.com

# Ollama testing (with Ollama running)
node dist/index.js pick https://complex-site.com --provider ollama
```

## 🎯 Comprehensive Testing Scenarios

### Website Type Testing

#### Static Websites
- Simple HTML sites
- Documentation sites
- Landing pages

**Test Focus**: Basic selector generation, stable attributes

#### Single Page Applications (SPAs)
- React applications
- Vue.js applications
- Angular applications

**Test Focus**: Dynamic content handling, component selectors

#### E-commerce Sites
- Product listings
- Shopping carts
- Checkout forms

**Test Focus**: Complex forms, dynamic pricing, inventory changes

#### Admin Dashboards
- Data tables
- Complex forms
- Modal dialogs

**Test Focus**: Table navigation, form handling, overlay elements

### Element Type Testing

#### Text Elements
```bash
# Headlines, paragraphs, labels
node dist/index.js pick https://example.com
# Select: h1, h2, p, span elements
```

#### Interactive Elements
```bash
# Buttons, links, inputs
node dist/index.js pick https://playwright.dev
# Select: buttons, links, form inputs
```

#### Complex Components
```bash
# Dropdowns, modals, carousels
node dist/index.js pick-toggle https://complex-ui-site.com
# Select: select elements, modal triggers, carousel controls
```

#### Accessibility Elements
```bash
# ARIA-labeled elements, roles
node dist/index.js pick https://accessible-site.com
# Select: elements with aria-label, role attributes
```

## 🔍 Quality Assurance Testing

### Selector Quality Metrics

#### Stability Test
1. Generate selector for an element
2. Refresh the page
3. Verify selector still works
4. Make minor UI changes
5. Verify selector remains valid

#### Uniqueness Test
1. Generate selector
2. Run `document.querySelectorAll(selector)`
3. Verify only one element matches
4. Test on similar elements

#### Readability Test
Review generated selectors for:
- Semantic meaning
- Human readability
- Maintenance friendliness

### Performance Testing

#### Response Time Testing
```bash
# Time the selector generation
time node dist/index.js pick https://example.com
```

**Acceptable benchmarks**:
- Rule-based generation: < 2 seconds
- AI-powered generation: < 10 seconds
- Page load + selection: < 15 seconds

#### Memory Usage Testing
Monitor memory consumption during:
- Long testing sessions
- Multiple consecutive selections
- Large, complex websites

### Error Handling Testing

#### Network Issues
- Test with slow internet connection
- Test with intermittent connectivity
- Test timeout scenarios

#### Invalid Inputs
```bash
# Invalid URLs
node dist/index.js pick "not-a-url"

# Inaccessible sites
node dist/index.js pick https://localhost:99999

# Malformed commands
node dist/index.js invalid-command
```

#### Browser Issues
- Test with missing Playwright browsers
- Test with browser crashes
- Test with permission issues

## 🤖 AI-Specific Testing

### OpenAI Provider Testing

#### API Key Validation
```bash
# Test with invalid key
OPENAI_API_KEY=invalid node dist/index.js pick https://example.com

# Test with expired key
OPENAI_API_KEY=expired node dist/index.js pick https://example.com

# Test with insufficient credits
OPENAI_API_KEY=no-credits node dist/index.js pick https://example.com
```

#### Response Quality Testing
1. Select complex elements
2. Verify AI generates semantic selectors
3. Test edge cases (nested elements, dynamic content)
4. Validate retry mechanism works

### Ollama Provider Testing

#### Service Availability
```bash
# Test with Ollama not running
node dist/index.js pick https://example.com --provider ollama

# Test with model not installed
node dist/index.js pick https://example.com --provider ollama
```

#### Model Performance
Test different models:
- `llama3.1` - Primary model
- `codellama` - Code-focused model
- `mistral` - Alternative model

## 📊 Test Reporting

### Manual Test Report Template

```markdown
## Test Session Report

**Date**: YYYY-MM-DD
**Tester**: Your Name
**Version**: v2.2.0
**Environment**: macOS/Windows/Linux + Node.js version

### Test Results

#### Core Functionality
- [ ] Basic element selection
- [ ] Multiple element selection
- [ ] Toggle mode
- [ ] Framework output formatting

#### AI Features
- [ ] OpenAI integration
- [ ] Ollama integration
- [ ] Fallback to rules engine

#### Quality Metrics
- Average generation time: X seconds
- Selector success rate: X%
- AI accuracy rate: X%

### Issues Found
1. Issue description
2. Steps to reproduce
3. Expected vs actual behavior

### Recommendations
- Suggested improvements
- Priority items for next release
```

### Automated Testing Script

Create a comprehensive test script:

```bash
#!/bin/bash
# comprehensive-test.sh

echo "🧪 Starting Best-Locator Test Suite"

# Test sites array
SITES=(
  "https://playwright.dev"
  "https://example.com"
  "https://httpbin.org/forms/post"
)

# Test each site with each framework
for site in "${SITES[@]}"; do
  for framework in playwright selenium cypress; do
    echo "Testing $site with $framework"
    timeout 30s node dist/index.js pick "$site" --framework "$framework"
    if [ $? -eq 0 ]; then
      echo "✅ Success: $site + $framework"
    else
      echo "❌ Failed: $site + $framework"
    fi
  done
done

echo "🏁 Test Suite Complete"
```

## 🐛 Bug Testing

### Regression Testing
Before each release:
1. Test all basic commands
2. Verify AI providers work
3. Check framework outputs
4. Test on previously problematic sites

### Edge Case Testing
- Empty pages
- Pages with no selectable elements
- Pages with identical elements
- Pages with complex CSS
- Pages with heavy JavaScript

### Browser Compatibility
- Test on different operating systems
- Test with different browser versions
- Test with browser extensions enabled

## 📝 Contributing Test Cases

### Adding New Test Cases
1. Identify untested scenarios
2. Create reproducible test steps
3. Document expected behavior
4. Add to manual testing checklist

### Reporting Test Results
1. Use GitHub Issues for bugs
2. Use GitHub Discussions for test feedback
3. Include detailed reproduction steps
4. Attach screenshots when helpful

---

**Ready for deep technical details?** Check out the **Architecture & Design** page for system internals!