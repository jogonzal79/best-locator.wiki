# FAQ & Troubleshooting

Common questions and solutions for Best-Locator users.

## 🚀 Installation Issues

### ❓ Browser doesn't open when running a command
**Cause:** Missing Playwright browsers  
**Solution:** Install the required browsers:
```bash
npx playwright install
```

### ❓ "Command not found: bestlocator"
**Cause:** Best-Locator not installed globally or PATH issues  
**Solutions:**
1. Install globally: `npm install -g bestlocator`
2. Or use npx: `npx bestlocator pick https://example.com`
3. Check your PATH includes npm global directory

### ❓ Permission errors on macOS/Linux
**Solution:** Use sudo for global installation:
```bash
sudo npm install -g bestlocator
```

---

## 📱 Mobile Testing Issues

### ❓ Appium connection refused
**Common causes and solutions:**

1. **Appium server not running:**
   ```bash
   appium
   ```

2. **Wrong Appium version:**
   ```bash
   npm install -g appium@2.x
   ```

3. **Missing drivers:**
   ```bash
   appium driver install uiautomator2
   appium driver install xcuitest
   ```

### ❓ Android app won't start
**Solutions:**

1. **ANDROID_HOME not set:**
   ```bash
   # Add to your environment
   export ANDROID_HOME=/path/to/android/sdk
   ```

2. **App architecture mismatch:**
   - Use x86_64 compatible APK for emulators
   - Or test on physical device (recommended)

3. **Emulator not running:**
   ```bash
   # Start Android emulator
   emulator -avd YourEmulatorName
   ```

### ❓ iOS app issues (macOS only)
**Solutions:**

1. **Xcode not installed:**
   - Install Xcode from App Store
   - Run: `xcode-select --install`

2. **iOS Simulator not available:**
   ```bash
   # Check available simulators
   xcrun simctl list devices
   ```

3. **App not compatible:**
   - Ensure .app file is built for simulator
   - Use Xcode to build for simulator target

### ❓ Mobile Inspector shows black screen
**Possible causes:**
- **High-security apps:** Banking/password apps may block screenshots
- **App crashed:** Check device/emulator for app status
- **Network issues:** Inspector runs on localhost:8100

---

## 🤖 AI Features Issues

### ❓ AI fails or doesn't respond (OpenAI)
**Common causes and solutions:**

1. **Missing API key:**
   ```bash
   # Set your OpenAI API key
   export OPENAI_API_KEY=your-api-key-here
   ```

2. **Invalid API key:**
   - Verify your key at [OpenAI Platform](https://platform.openai.com/api-keys)
   - Make sure it has the correct permissions (Models:Read, Model capabilities:Write)

3. **No account balance:**
   - Check your OpenAI account has sufficient credits
   - Add payment method if needed

4. **Rate limiting:**
   - Wait a few minutes and try again
   - Consider upgrading your OpenAI plan for higher limits

### ❓ AI fails or doesn't respond (Ollama)
**Solutions:**

1. **Ollama service not running:**
   ```bash
   ollama serve
   ```

2. **Model not installed:**
   ```bash
   ollama pull llama3.1
   ```

3. **Wrong model name:**
   - Check available models: `ollama list`
   - Use the exact model name shown

4. **Ollama not in PATH:**
   - Restart terminal after installation
   - Or use full path to ollama

### ❓ AI test command fails
**Check with diagnostic:**
```bash
bestlocator ai-test
```

**Common solutions:**
- Verify API key is set correctly
- Check internet connection for OpenAI
- Ensure Ollama service is running for local AI

---

## 🏗️ Framework-Aware Issues

### ❓ Stack detection not working
**Solutions:**

1. **Specify stack explicitly:**
   ```bash
   bestlocator pick https://app.com --stack react
   ```

2. **Check default configuration:**
   ```bash
   bestlocator config
   # Look for defaultStack setting
   ```

3. **Update config file:**
   ```javascript
   // best-locator.config.js
   export default {
     defaultStack: 'react', // Set your framework
     // ... rest of config
   }
   ```

### ❓ Wrong selectors for my framework
**Possible causes:**

1. **Stack mismatch:** Using wrong stack option
   - React app: Use `--stack react`
   - Vue app: Use `--stack vue`
   - Angular app: Use `--stack angular`

2. **Missing framework-specific attributes:**
   - Add `data-testid` attributes to your components
   - Use semantic HTML and ARIA labels
   - Follow framework testing best practices

### ❓ Custom stack configuration not working
**Solution:** Check your config file format:
```javascript
// best-locator.config.js
export default {
  defaultStack: 'react',
  stackConfig: {
    react: {
      priorityAttributes: ['data-testid', 'data-cy'],
      avoidPatterns: [/^css-/, /^emotion-/]
    }
  }
}
```

---

## 🎯 Selector Generation Issues

### ❓ Generated selector doesn't work
**Possible causes:**

1. **Dynamic content:** The element changes after page load
   - Try selecting the element after it's fully loaded
   - Use a more stable parent element

2. **Multiple matching elements:** The selector isn't unique enough
   - Select a more specific element
   - Use AI mode for better semantic selection

3. **Framework mismatch:** Wrong output format
   - Specify the correct framework: `--framework playwright`

4. **Stack awareness needed:**
   - Use appropriate stack: `--stack react`

### ❓ Selector is too complex or fragile
**Solutions:**
- Try selecting a parent element with more stable attributes
- Use AI mode for semantic selection: `--ai`
- Look for elements with `data-testid` or `aria-label` attributes
- Use framework-aware selection: `--stack <your-framework>`

### ❓ Toggle mode not working properly
**Common issues:**
- **Elements not highlighting:** Move mouse slowly over elements
- **Can't exit toggle mode:** Press `Escape` key or close browser
- **Selection jumps around:** Make sure page is fully loaded
- **Visual controls missing:** Check if page blocks overlays

---

## 🔧 Configuration Issues

### ❓ Environment variables not working
**Windows Command Prompt:**
```cmd
set OPENAI_API_KEY=your-key-here
bestlocator pick https://example.com
```

**Windows PowerShell:**
```powershell
$env:OPENAI_API_KEY="your-key-here"
bestlocator pick https://example.com
```

**macOS/Linux:**
```bash
export OPENAI_API_KEY=your-key-here
bestlocator pick https://example.com
```

**Permanent setup (macOS/Linux):**
Add to your `~/.bashrc` or `~/.zshrc`:
```bash
export OPENAI_API_KEY=your-key-here
```

### ❓ Best-Locator ignoring my configuration
**Solutions:**
- Check if you have conflicting environment variables
- Try running with explicit parameters: `--provider openai`
- Verify config file location and format
- Run `bestlocator config` to see current settings

### ❓ URL aliases not working
**Check your configuration:**
```javascript
// best-locator.config.js
export default {
  urls: {
    local: 'http://localhost:3000',
    staging: 'https://staging.myapp.com',
  }
}
```

**Usage:**
```bash
bestlocator go local --ai --stack react
```

---

## 🌐 Browser & Website Issues

### ❓ Certain websites don't work
**Common issues:**

1. **CORS restrictions:** Some sites block external tools
   - Try with a different website first
   - Use sites like `https://playwright.dev` for testing

2. **Heavy JavaScript sites:** Page not fully loaded
   - Wait for the page to completely load
   - Try refreshing the page

3. **Login required sites:** Authentication issues
   - Best-Locator works best on public pages
   - For private sites, ensure you're logged in first

4. **Modern SPAs:** Complex routing
   - Use toggle mode for multi-page flows
   - Allow page to fully render before selecting

### ❓ Slow performance
**Solutions:**
- Close other browser instances
- Try on simpler websites first
- Check your internet connection
- Restart Best-Locator if it becomes unresponsive
- Use physical device for mobile testing

---

## 📊 Output & Format Issues

### ❓ Wrong output format
**Solution:** Specify the framework explicitly:
```bash
bestlocator pick https://example.com playwright typescript
bestlocator pick https://example.com selenium python
bestlocator pick https://example.com cypress javascript
```

### ❓ Selector syntax looks wrong
**Common issues:**
- Make sure you're using the correct framework parameter
- Check if the selector needs escaping in your test code
- Verify the element actually exists on the page
- Ensure stack option matches your framework

### ❓ Mobile selectors not working
**Solutions:**
- Verify Appium setup is correct
- Check if app elements have accessibility labels
- Try different selector strategies (id, xpath, accessibility)

---

## 🔍 Debugging Tips

### Enable Verbose Mode
```bash
# Web testing
bestlocator pick https://example.com --ai --explain

# Mobile testing  
bestlocator mobile-inspector path/to/app.apk android
```

### Test with Simple Websites
Start with well-structured sites:
- `https://playwright.dev`
- `https://example.com`
- `https://saucedemo.com`

### Check Your Setup
```bash
# Verify installation
bestlocator hello

# Check version
bestlocator --version

# Test AI connection
bestlocator ai-test

# Show current config
bestlocator config

# Test with minimal command
bestlocator pick https://example.com
```

### Mobile Debugging
```bash
# Check Appium connection
appium driver list

# Verify device connection
adb devices  # For Android
xcrun simctl list devices  # For iOS

# Test basic mobile command
bestlocator pick-mobile path/to/app.apk android
```

---

## 🆘 Still Need Help?

### Report a Bug
If you've found a bug or issue not covered here:
1. Check [existing issues](https://github.com/jogonzal79/best-locator/issues)
2. Create a new issue with:
   - Your operating system
   - Node.js version (`node --version`)
   - Best-Locator version (`bestlocator --version`)
   - Steps to reproduce the issue
   - Error messages (if any)
   - Whether testing web or mobile
   - Framework and stack being used

### Get Community Help
Join the discussion:
- [GitHub Discussions](https://github.com/jogonzal79/best-locator/discussions)
- Share your use case and get advice from other users

### Common Error Messages

**"playwright not found"**
- Run: `npx playwright install`

**"appium connection refused"**
- Start Appium server: `appium`

**"OpenAI API error"**
- Check your API key and account balance

**"Element not found"**
- The selector might be too specific or the element changed
- Try using framework-aware selection

**"Timeout waiting for selector"**
- Page might be loading slowly, try waiting longer

**"ANDROID_HOME not set"**
- Configure Android SDK environment variable

**"Stack detection failed"**
- Specify stack explicitly: `--stack react`

---

**Didn't find your answer?** Feel free to ask in [GitHub Discussions](https://github.com/jogonzal79/best-locator/discussions)!