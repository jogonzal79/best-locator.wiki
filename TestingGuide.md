# Testing Guide

Comprehensive testing strategies for Best-Locator to ensure reliability and quality across web and mobile platforms with framework-aware intelligence.

## 🧪 Testing Philosophy

Best-Locator uses a multi-layered testing approach:

1. **Unit Tests** - Test individual components and strategy implementations
2. **Integration Tests** - Test component interactions and framework integration
3. **Cross-Platform Tests** - Test web and mobile functionality
4. **Framework-Aware Tests** - Test stack-specific optimizations
5. **End-to-End Tests** - Test complete user workflows
6. **Manual Testing** - Real-world usage validation
7. **Performance Testing** - Ensure acceptable response times across platforms

## 🚀 Quick Testing

### Basic Test Suite
Run the basic package tests to verify core functionality:

```bash
node scripts/test-package.js
```

This script tests:
- Package installation and imports
- CLI command registration
- Framework-aware strategy loading
- Basic functionality verification
- Cross-platform capabilities
- Build integrity

### Framework Strategy Testing
```bash
node scripts/test-stack-strategies.js
```

This tests:
- React strategy implementation
- Vue strategy implementation
- Angular strategy implementation
- ASP.NET strategy implementation
- Custom strategy loading

### Expected Output
```
✅ Package can be imported
✅ Main commands are registered
✅ Framework strategies load correctly
✅ Cross-platform commands available
✅ Build artifacts are present
✅ Basic functionality works
✅ Mobile commands registered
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

2. **Setup Cross-Platform Testing**
   ```bash
   # Web testing setup
   npx playwright install
   
   # Mobile testing setup (optional)
   npm install -g appium
   appium driver install uiautomator2
   appium driver install xcuitest
   ```

3. **Prepare Test Applications**
   Use these reliable test targets:
   
   **Web Applications:**
   - `https://playwright.dev` - Modern, well-structured
   - `https://react-demo.com` - React application
   - `https://angular.io` - Angular application
   - `https://vuejs.org` - Vue.js application
   - `https://todomvc.com/examples/react/` - Interactive React elements
   
   **Mobile Applications:**
   - Sample APK files for Android testing
   - Sample .app files for iOS testing

### Manual Testing Checklist

#### Core Web Commands Testing
Test each command with different frameworks:

```bash
# Basic element selection with framework awareness
node dist/index.js pick https://react-app.com --stack react
node dist/index.js pick https://vue-app.com --stack vue
node dist/index.js pick https://angular-app.com --stack angular

# Multiple element selection with stack optimization
node dist/index.js pick-multiple https://react-app.com --stack react --ai

# Professional toggle mode with framework intelligence
node dist/index.js pick-toggle https://complex-app.com --stack react --ai --explain

# Validation with framework context
node dist/index.js validate https://react-app.com "button[data-testid='submit']"
```

#### Mobile Commands Testing
```bash
# Start Appium server first
appium &

# Mobile element selection
node dist/index.js pick-mobile path/to/app.apk android
node dist/index.js pick-mobile path/to/app.app ios

# Multiple mobile elements
node dist/index.js pick-mobile-multiple path/to/app.apk android

# Mobile visual inspector
node dist/index.js mobile-inspector path/to/app.apk android
```

#### Framework Output Testing
Verify correct output for each supported framework and language:

```bash
# Playwright with different languages
node dist/index.js pick https://app.com playwright typescript --stack react
node dist/index.js pick https://app.com playwright python --stack vue
node dist/index.js pick https://app.com playwright java --stack angular

# Selenium with framework awareness
node dist/index.js pick https://app.com selenium javascript --stack react
node dist/index.js pick https://app.com selenium csharp --stack aspnet

# Cypress with modern frameworks
node dist/index.js pick https://app.com cypress typescript --stack vue
```

#### AI Provider Testing with Framework Context
```bash
# OpenAI with framework-aware prompts
OPENAI_API_KEY=your-key node dist/index.js pick https://complex-app.com --stack react --ai --explain

# Ollama with framework context (with Ollama running)
node dist/index.js pick https://complex-app.com --stack angular --ai --explain
```

## 🎯 Comprehensive Testing Scenarios

### Framework-Specific Testing

#### React Applications
```bash
# Test React-specific patterns
node dist/index.js pick-toggle https://react-app.com --stack react --ai
```
**Test Focus**: 
- `data-testid` prioritization
- React DevTools attributes
- Component-based selectors
- CSS-in-JS pattern avoidance

#### Vue.js Applications
```bash
# Test Vue-specific patterns
node dist/index.js pick-toggle https://vue-app.com --stack vue --ai
```
**Test Focus**:
- Vue directives recognition
- Component pattern detection
- Scoped CSS avoidance
- Vue DevTools integration

#### Angular Applications
```bash
# Test Angular-specific patterns
node dist/index.js pick-toggle https://angular-app.com --stack angular --ai
```
**Test Focus**:
- `ng-*` directive recognition
- `formControlName` prioritization
- Angular Material pattern handling
- Angular testing utility compatibility

#### ASP.NET Applications
```bash
# Test ASP.NET patterns
node dist/index.js pick-toggle https://aspnet-app.com --stack aspnet --ai
```
**Test Focus**:
- Server-rendered patterns
- Stable `id` with `_` conventions
- ASP.NET control patterns
- ViewState handling

### Cross-Platform Testing Scenarios

#### Web to Mobile Workflow
1. Test web application with framework awareness
2. Test mobile version of same application
3. Compare selector strategies
4. Verify consistent user experience

#### Platform-Specific Optimizations
```bash
# Web-optimized selectors
node dist/index.js pick https://web-app.com --stack react --ai

# Mobile-optimized selectors (same app)
node dist/index.js mobile-inspector mobile-app.apk android
```

### Element Type Testing

#### Framework-Aware Element Selection

**React Components**:
- Test React components with `data-testid`
- Test React hooks and state management
- Test React router navigation elements

**Vue Components**:
- Test Vue components with `v-test` attributes
- Test Vue router links
- Test Vuex state-dependent elements

**Angular Components**:
- Test Angular form controls
- Test Angular Material components
- Test Angular router outlets

#### Complex UI Patterns
```bash
# Modern SPA navigation
node dist/index.js pick-toggle https://spa-app.com --stack react --ai

# Dynamic content with framework context
node dist/index.js pick https://dynamic-app.com --stack vue --ai --explain
```

## 🔍 Quality Assurance Testing

### Framework-Aware Selector Quality

#### Stability Test by Framework
```bash
# React stability test
node dist/index.js pick https://react-app.com --stack react
# Verify: Prioritizes data-testid over CSS classes

# Vue stability test  
node dist/index.js pick https://vue-app.com --stack vue
# Verify: Avoids Vue scoped styles, uses semantic attributes

# Angular stability test
node dist/index.js pick https://angular-app.com --stack angular
# Verify: Uses formControlName, avoids Angular internal classes
```

#### Cross-Framework Comparison
1. Select same logical element on different framework versions
2. Compare selector strategies
3. Verify framework-appropriate patterns
4. Test selector maintainability

### Performance Testing

#### Framework-Aware Performance
```bash
# Time framework detection and strategy selection
time node dist/index.js pick https://react-app.com --stack react

# Time cross-platform generation
time node dist/index.js mobile-inspector app.apk android
```

**Acceptable benchmarks**:
- Framework detection: < 500ms
- Strategy-based generation: < 2 seconds
- AI-powered with framework context: < 10 seconds
- Mobile inspector startup: < 5 seconds
- Cross-page toggle mode: < 3 seconds per element

#### Mobile Performance Testing
- Screenshot capture speed
- Element detection accuracy
- UI responsiveness on localhost:8100
- Memory usage during long sessions

### Error Handling Testing

#### Framework-Specific Errors
```bash
# Invalid stack specification
node dist/index.js pick https://app.com --stack invalid-framework

# Framework mismatch scenarios
node dist/index.js pick https://react-app.com --stack angular
# Should gracefully fallback or detect correct framework
```

#### Cross-Platform Error Handling
```bash
# Mobile without Appium
node dist/index.js mobile-inspector app.apk android
# Should provide clear Appium setup instructions

# Web with missing browsers
node dist/index.js pick https://app.com --stack react
# Should prompt for Playwright installation
```

## 🤖 AI-Specific Testing

### Framework-Aware AI Testing

#### Context Enhancement Testing
```bash
# Test AI with React context
OPENAI_API_KEY=key node dist/index.js pick https://react-app.com --stack react --ai --explain
# Verify: AI understands React patterns and recommends data-testid

# Test AI with Vue context
node dist/index.js pick https://vue-app.com --stack vue --ai --explain
# Verify: AI recognizes Vue directives and component patterns
```

#### Cross-Platform AI Testing
```bash
# Web AI with framework context
node dist/index.js pick https://web-app.com --stack react --ai

# Mobile AI (if implemented)
node dist/index.js pick-mobile app.apk android --ai
```

### Provider-Specific Framework Testing

#### OpenAI with Framework Context
```bash
# Test framework-aware prompts
OPENAI_API_KEY=key node dist/index.js pick https://complex-react-app.com --stack react --ai --explain
```

#### Ollama with Framework Context
```bash
# Test local AI with framework awareness
ollama serve &
node dist/index.js pick https://vue-app.com --stack vue --ai --explain
```

## 📱 Mobile-Specific Testing

### Mobile Inspector Testing
```bash
# Start mobile inspector
node dist/index.js mobile-inspector sample-app.apk android

# Test scenarios:
# 1. Navigate to http://localhost:8100
# 2. Verify screenshot loads
# 3. Click elements on screenshot
# 4. Verify selector generation
# 5. Test with complex mobile UI
```

### Cross-Platform Mobile Testing
```bash
# Android testing
node dist/index.js mobile-inspector android-app.apk android

# iOS testing (macOS only)
node dist/index.js mobile-inspector ios-app.app ios

# Cross-platform selector comparison
# Compare selectors generated for same app on different platforms
```

## 📊 Test Reporting

### Framework-Aware Test Report Template

```markdown
## Test Session Report

**Date**: YYYY-MM-DD
**Tester**: Your Name
**Version**: v3.0.0
**Environment**: macOS/Windows/Linux + Node.js version

### Framework Testing Results

#### React Stack Testing
- [ ] Framework detection accuracy
- [ ] data-testid prioritization
- [ ] CSS-in-JS pattern avoidance
- [ ] React DevTools compatibility

#### Vue Stack Testing
- [ ] Vue directive recognition
- [ ] Scoped CSS handling
- [ ] Component pattern detection
- [ ] Vue DevTools integration

#### Angular Stack Testing
- [ ] ng-* directive support
- [ ] formControlName prioritization
- [ ] Angular Material compatibility
- [ ] Angular testing utility support

#### Cross-Platform Testing
- [ ] Web framework awareness
- [ ] Mobile inspector functionality
- [ ] Consistent selector quality
- [ ] Performance across platforms

### AI Framework Integration
- [ ] Framework-aware AI prompts
- [ ] Stack-specific recommendations
- [ ] Cross-platform AI consistency

### Issues Found
1. Framework detection issues
2. Strategy selection problems
3. Cross-platform inconsistencies
4. Mobile inspector bugs

### Performance Metrics
- Framework detection time: X ms
- Average selector generation: X seconds
- Mobile inspector responsiveness: X/10
- AI accuracy with framework context: X%
```

### Automated Framework Testing Script

```bash
#!/bin/bash
# framework-aware-test.sh

echo "🧪 Starting Best-Locator Framework-Aware Test Suite"

# Framework test configurations
declare -A FRAMEWORKS
FRAMEWORKS[react]="https://react-demo.com"
FRAMEWORKS[vue]="https://vue-demo.com"
FRAMEWORKS[angular]="https://angular-demo.com"
FRAMEWORKS[aspnet]="https://aspnet-demo.com"

# Test each framework with different testing tools
for framework in "${!FRAMEWORKS[@]}"; do
  site="${FRAMEWORKS[$framework]}"
  echo "Testing $framework stack with $site"
  
  for tool in playwright selenium cypress; do
    echo "  Testing $framework + $tool combination"
    timeout 30s node dist/index.js pick "$site" "$tool" typescript --stack "$framework" --ai
    
    if [ $? -eq 0 ]; then
      echo "  ✅ Success: $framework + $tool"
    else
      echo "  ❌ Failed: $framework + $tool"
    fi
  done
done

# Test mobile platforms
echo "Testing mobile platforms"
if command -v appium &> /dev/null; then
  echo "  Testing Android mobile inspector"
  timeout 60s node dist/index.js mobile-inspector sample-app.apk android &
  sleep 5
  curl -f http://localhost:8100 > /dev/null
  if [ $? -eq 0 ]; then
    echo "  ✅ Mobile inspector accessible"
  else
    echo "  ❌ Mobile inspector failed"
  fi
  pkill -f "mobile-inspector"
fi

echo "🏁 Framework-Aware Test Suite Complete"
```

## 🐛 Bug Testing

### Framework-Specific Regression Testing
Before each release:
1. Test all framework strategies
2. Verify cross-platform functionality
3. Check mobile inspector stability
4. Test AI integration with framework context
5. Verify configuration file compatibility

### Edge Case Testing
- Mixed framework applications
- Legacy framework versions
- Custom framework configurations
- Mobile apps with web views
- Progressive Web Apps (PWAs)

### Browser and Device Compatibility
- Test across different browsers
- Test on various mobile devices
- Test with different screen sizes
- Test accessibility features

## 📝 Contributing Test Cases

### Adding Framework-Specific Tests
1. Identify untested framework scenarios
2. Create framework-specific test applications
3. Document expected framework behaviors
4. Add to automated testing suite

### Mobile Testing Contributions
1. Provide sample mobile applications
2. Test on various devices and OS versions
3. Document mobile-specific patterns
4. Report cross-platform inconsistencies

### Reporting Framework Issues
1. Specify framework and version
2. Include framework-specific configuration
3. Provide minimal reproduction steps
4. Compare with expected framework patterns

---

**Ready for deep technical details?** Check out the **[Architecture & Design](Architecture-&-Design)** page for system internals and framework implementation details!