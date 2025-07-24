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

## 🤖 AI Features Issues

### ❓ AI fails or doesn't respond (OpenAI)
**Common causes and solutions:**

1. **Missing API key:**
   ```bash
   # Set your OpenAI API key
   export OPENAI_API_KEY=your-api-key-here
   ```

2. **Invalid API key:**
   - Verify your key at [[OpenAI Platform](https://platform.openai.com/api-keys)](https://platform.openai.com/api-keys)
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

### ❓ Selector is too complex or fragile
**Solutions:**
- Try selecting a parent element with more stable attributes
- Use AI mode for semantic selection: Enable AI provider
- Look for elements with `data-testid` or `aria-label` attributes

### ❓ Toggle mode not working properly
**Common issues:**
- **Elements not highlighting:** Move mouse slowly over elements
- **Can't exit toggle mode:** Press `Escape` key or close browser
- **Selection jumps around:** Make sure page is fully loaded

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
- Check if you have conflicting environment variables
- Try running with explicit parameters: `--provider openai`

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

### ❓ Slow performance
**Solutions:**
- Close other browser instances
- Try on simpler websites first
- Check your internet connection
- Restart Best-Locator if it becomes unresponsive

## 📊 Output & Format Issues

### ❓ Wrong output format
**Solution:** Specify the framework explicitly:
```bash
bestlocator pick https://example.com --framework playwright
bestlocator pick https://example.com --framework selenium
bestlocator pick https://example.com --framework cypress
```

### ❓ Selector syntax looks wrong
- Make sure you're using the correct framework parameter
- Check if the selector needs escaping in your test code
- Verify the element actually exists on the page

## 🔍 Debugging Tips

### Enable Verbose Logging
```bash
bestlocator pick https://example.com --verbose
```

### Test with Simple Websites
Start with well-structured sites:
- `https://playwright.dev`
- `https://example.com`
- `https://httpbin.org/forms/post`

### Check Your Setup
```bash
# Verify installation
bestlocator hello

# Check version
bestlocator --version

# Test with minimal command
bestlocator pick https://example.com
```

## 🆘 Still Need Help?

### Report a Bug
If you've found a bug or issue not covered here:
1. Check [[existing issues](https://github.com/jogonzal79/best-locator/issues)](https://github.com/jogonzal79/best-locator/issues)
2. Create a new issue with:
   - Your operating system
   - Node.js version (`node --version`)
   - Best-Locator version (`bestlocator --version`)
   - Steps to reproduce the issue
   - Error messages (if any)

### Get Community Help
Join the discussion:
- [[GitHub Discussions](https://github.com/jogonzal79/best-locator/discussions)](https://github.com/jogonzal79/best-locator/discussions)
- Share your use case and get advice from other users

### Common Error Messages

**"playwright not found"**
- Run: `npx playwright install`

**"OpenAI API error"**
- Check your API key and account balance

**"Element not found"**
- The selector might be too specific or the element changed

**"Timeout waiting for selector"**
- Page might be loading slowly, try waiting longer

---

**Didn't find your answer?** Feel free to ask in [[GitHub Discussions](https://github.com/jogonzal79/best-locator/discussions)](https://github.com/jogonzal79/best-locator/discussions)!