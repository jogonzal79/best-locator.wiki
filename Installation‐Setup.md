# Installation & Setup

Get Best-Locator up and running on your system in just a few minutes.

## 📋 System Requirements

- **Node.js**: v18 or higher
- **npm**: Automatically installed with Node.js
- **Operating System**: Windows, macOS, or Linux

## 🚀 Quick Installation (Recommended)

### Step 1: Install Best-Locator Globally
```bash
npm install -g bestlocator
```

### Step 2: Install Playwright Browsers
```bash
npx playwright install
```

### Step 3: Verify Installation
```bash
bestlocator hello
```

If everything is working correctly, you should see a welcome message from Best-Locator.

## 🔧 Alternative Installation Methods

### Using npx (No Global Installation)
If you prefer not to install globally, you can use npx:

```bash
# Install Playwright browsers first
npx playwright install

# Run Best-Locator commands with npx
npx bestlocator pick https://example.com
```

### For Developers (Local Development)
If you want to contribute to Best-Locator or run it from source:

```bash
# Clone the repository
git clone https://github.com/jogonzal79/best-locator.git
cd best-locator

# Install dependencies
npm install

# Build the project
npm run build

# Run in development mode
node dist/index.js pick https://example.com
```

## ⚙️ Configuration

### Setting up AI Providers

Best-Locator supports multiple AI providers for enhanced selector generation:

#### OpenAI (Recommended)
1. Get an API key from [[OpenAI Platform](https://platform.openai.com/api-keys)](https://platform.openai.com/api-keys)
2. Create the key with minimal permissions:
   - **Models**: Read
   - **Model capabilities**: Write
3. Set the environment variable:

```bash
# Windows (Command Prompt)
set OPENAI_API_KEY=your-api-key-here

# Windows (PowerShell)
$env:OPENAI_API_KEY="your-api-key-here"

# macOS/Linux
export OPENAI_API_KEY=your-api-key-here
```

#### [Ollama](https://ollama.ai/) (Free Alternative)
1. Install [Ollama](https://ollama.ai/)
2. Download a model:
```bash
ollama pull llama3.1
```
3. Start Ollama service:
```bash
ollama serve
```

## 🎯 First Steps

Once installed, try these basic commands:

### Basic Element Selection
```bash
bestlocator pick https://example.com
```

### Multiple Element Selection
```bash
bestlocator pick-multiple https://example.com
```

### Interactive Toggle Mode
```bash
bestlocator pick-toggle https://example.com
```

## ✅ Verify Your Setup

Run this command to ensure everything is working:

```bash
bestlocator pick https://playwright.dev
```

You should see:
1. A browser window opens
2. The Playwright website loads
3. Instructions appear to select an element
4. After selection, a high-quality selector is generated

## 🚨 Troubleshooting

**Browser doesn't open:**
- Run `npx playwright install` to install missing browsers

**"Command not found" error:**
- Make sure you installed globally with `-g` flag
- Check that npm global bin directory is in your PATH

**AI features not working:**
- Verify your `OPENAI_API_KEY` environment variable is set
- For Ollama, ensure the service is running: `ollama serve`

**Permission errors on macOS/Linux:**
- You may need to use `sudo` for global installation: `sudo npm install -g bestlocator`

---

**Next Steps:** Head over to **Basic Usage** to learn the essential commands!