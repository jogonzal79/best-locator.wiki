# Installation & Setup

Get Best-Locator up and running on your system in just a few minutes.

## 📋 Prerequisites

### For Web Testing
Before installing, make sure you have:

- **Node.js** (v18 or higher) - [Download here](https://nodejs.org/)
- **npm** (installed automatically with Node.js)

Check your Node.js version:
```bash
node -v
```

### For Mobile Testing
All of the above, plus:

- **Appium 2.x**: The automation server
- **Android Studio**: For the Android SDK (ANDROID_HOME) and emulators
- **Xcode (on macOS)**: For iOS simulators and building .app files

---

## 🛠 Installation & Setup

### Step 1: Install Best-Locator
```bash
npm install -g bestlocator
```

### Step 2: Install Web Browsers
Best-Locator uses Playwright under the hood for web testing:
```bash
npx playwright install
```

### Step 3: Setup for Mobile Testing (Optional)
```bash
# Install Appium Server
npm install -g appium

# Install drivers for Android and iOS
appium driver install uiautomator2
appium driver install xcuitest
```

### Step 4: Verify Installation
```bash
bestlocator hello
```
You should see a welcome message. You're all set! 🎉

---

## 🤖 AI Configuration

Best-Locator's most powerful features are unlocked with AI. Choose between two providers:

- **Ollama**: Free, private, and runs on your own machine
- **OpenAI**: Paid (very inexpensive), cloud-based, and extremely powerful

### Option 1: Ollama (Free, Local)

#### 1. Install Ollama

**macOS & Windows:**
- Go to [ollama.com](https://ollama.com)
- Download, install, and run the application
- You'll see a llama icon in your menu bar (macOS) or system tray (Windows)

**Linux:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

#### 2. Download a Model
```bash
ollama pull llama3.1
```

#### 3. Verify Integration
```bash
bestlocator ai-test
# Expected: ✅ AI is working correctly!
```

### Option 2: OpenAI (Paid, Cloud-Based)

#### 1. Get an OpenAI API Key
1. Go to [OpenAI API Keys](https://platform.openai.com/account/api-keys)
2. Click **Create new secret key**
3. For maximum security, select **Permissions: Restricted**
4. Grant these permissions:
   - **Models**: Read
   - **Model capabilities**: Write
5. Copy the generated API key (`sk-...`) and save it securely

#### 2. Set the API Key
**Never write your API key directly in the config file.** Use an environment variable:

```bash
# Windows (CMD)
set OPENAI_API_KEY=sk-your-key-here

# Windows (PowerShell)
$env:OPENAI_API_KEY='sk-your-key-here'

# macOS / Linux
export OPENAI_API_KEY='sk-your-key-here'
```

#### 3. Configure Best-Locator
Edit your `best-locator.config.js` file:

```javascript
// best-locator.config.js
ai: {
  enabled: true,
  provider: 'openai', // Switch to openai
  openai: {
    model: 'gpt-4o', // Or 'gpt-3.5-turbo'
    // The apiKey is read automatically from the environment variable
  }
}
```

#### 4. Verify Integration
```bash
bestlocator ai-test
# Expected: ✅ Connection to openai is successful!
```

---

## ⚙️ Configuration File

Run `bestlocator init` in your project's root directory to create a `best-locator.config.js` file:

```javascript
// best-locator.config.js
export default {
  defaultFramework: 'playwright',
  defaultLanguage: 'typescript',
  defaultStack: 'react', // Framework-aware selector generation
  
  // AI Configuration with Provider model
  ai: {
    enabled: true,
    // Switch between 'ollama' or 'openai'
    provider: 'ollama', 
    
    ollama: {
      host: 'http://localhost:11434',
      model: 'llama3.1',
    },
    openai: {
      // API key is best set as an environment variable (OPENAI_API_KEY)
      model: 'gpt-4o',
    }
  },
  
  // Stack-specific configurations (optional)
  stackConfig: {
    react: {
      priorityAttributes: ['data-testid', 'data-cy', 'role', 'aria-label'],
      avoidPatterns: [/^css-/, /^emotion-/] // Avoid CSS-in-JS generated classes
    },
    angular: {
      priorityAttributes: ['data-testid', 'ng-reflect-name', 'formControlName'],
      avoidPatterns: [/^ng-/, /^_ng/] // Avoid Angular internal classes
    },
    vue: {
      priorityAttributes: ['data-testid', 'data-cy', 'v-test'],
      avoidPatterns: [/^v-[a-f0-9]/, /^data-v-/] // Avoid Vue scoped CSS
    }
  },
  
  // Custom data-* attributes for your web project
  projectAttributes: [
    'data-testid',
    'data-cy', 
    'data-test',
    'data-qa'
  ],

  // Appium Configuration for Mobile
  appium: {
    enabled: true,
    defaultPlatform: 'android',
    capabilities: {
      android: {
        'appium:platformVersion': '12.0', // Set to match your device/emulator
      },
      ios: {
        'appium:platformVersion': '16.0',
        'appium:deviceName': 'iPhone 14',
      }
    }
  },
  
  // URL shortcuts for the 'go' command
  urls: {
    local: 'http://localhost:3000',
    staging: 'https://staging.myapp.com',
  }
};
```

### Framework-Aware Configuration Examples

#### React Project Setup
```javascript
export default {
  defaultStack: 'react',
  defaultFramework: 'playwright',
  defaultLanguage: 'typescript',
  stackConfig: {
    react: {
      priorityAttributes: ['data-testid', 'role', 'aria-label'],
      avoidPatterns: [/^css-/, /^emotion-/, /^sc-/] // Styled-components
    }
  }
};
```

#### Angular Project Setup
```javascript
export default {
  defaultStack: 'angular',
  defaultFramework: 'playwright',
  defaultLanguage: 'typescript',
  stackConfig: {
    angular: {
      priorityAttributes: ['data-testid', 'formControlName', 'ng-reflect-name'],
      avoidPatterns: [/^ng-/, /^_ng/, /^mat-/] // Angular Material classes
    }
  }
};
```

#### Vue Project Setup
```javascript
export default {
  defaultStack: 'vue',
  defaultFramework: 'playwright',
  defaultLanguage: 'typescript',
  stackConfig: {
    vue: {
      priorityAttributes: ['data-testid', 'data-cy', 'v-test'],
      avoidPatterns: [/^v-[a-f0-9]/, /^data-v-/] // Vue scoped styles
    }
  }
};
```

### Using URL Aliases
Once configured, you can use shortcuts for your most-used URLs:

```bash
bestlocator go local --ai --stack react # Uses http://localhost:3000 from your config
bestlocator go staging --ai --explain   # Uses staging URL with AI explanations
```

---

## 🔧 Alternative Installation Methods

### Using npx (No Global Installation)
If you prefer not to install globally, you can use npx:
```bash
# Install Playwright browsers first
npx playwright install

# Run Best-Locator commands with npx
npx bestlocator pick https://example.com --stack react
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
node dist/index.js pick https://example.com --stack react
```

---

## ✅ Verify Your Setup

### Basic Web Testing
```bash
bestlocator pick https://playwright.dev --ai --stack react
```

### Framework-Aware Testing
```bash
# Test with your specific stack
bestlocator pick https://your-app.com --stack react --ai --explain
bestlocator pick https://your-app.com --stack angular --ai
bestlocator pick https://your-app.com --stack vue --ai
```

### Mobile Testing (if configured)
```bash
# Start Appium server first
appium

# In another terminal, test mobile
bestlocator mobile-inspector path/to/app.apk android
```

### Professional Toggle Mode
```bash
# Test the professional toggle mode with framework awareness
bestlocator pick-toggle https://your-app.com --ai --stack react --explain
```

You should see:
1. Browser/app opens correctly
2. Best-Locator interface loads with visual controls
3. Framework-aware selectors are generated based on your stack
4. AI explanations work (if configured)
5. Stack-specific optimizations are applied

---

## 🚨 Troubleshooting

### Browser Not Opening (Web)
This usually means the Playwright browsers aren't installed:
```bash
npx playwright install
```

### Appium Not Working (Mobile)
- **Connection Refused**: Make sure the Appium server is running (`appium`)
- **Driver not found**: Install the required driver (`appium driver install uiautomator2`)
- **ANDROID_HOME not set**: Ensure the ANDROID_HOME environment variable is configured correctly
- **App Crashes or Fails to Start**: This can be due to compatibility issues

**Recommended:** Using a physical device is often more stable than an emulator, as it avoids CPU architecture issues (x86_64 vs ARM).

### AI Not Working
1. **For Ollama**: Make sure Ollama is running and the model is downloaded
2. **For OpenAI**: Verify your API key is set as an environment variable
3. **Test the connection**:
   ```bash
   bestlocator ai-test
   ```

### Framework Detection Issues
1. **Stack not detected**: Specify explicitly with `--stack react`
2. **Wrong selectors**: Check your `defaultStack` in config file
3. **Custom patterns not working**: Verify `stackConfig` syntax in config

### Command Not Found
- Make sure you installed globally with `-g` flag
- Check that npm global bin directory is in your PATH
- On macOS/Linux, you may need `sudo npm install -g bestlocator`

---

## 🚀 Quick Start Examples

### Web Application Testing
```bash
# Initialize config for your project
bestlocator init

# Edit best-locator.config.js to set your defaultStack
# Then test with framework-aware generation
bestlocator pick-toggle https://your-app.com --ai --explain
```

### Mobile Application Testing
```bash
# Start Appium server
appium

# Use visual inspector for mobile apps
bestlocator mobile-inspector path/to/your-app.apk android
```

### Team Workflow Setup
```bash
# Create team config with shared settings
bestlocator init

# Share best-locator.config.js with team
# Everyone gets same framework-aware settings
bestlocator go staging --ai --stack react
```

---

**Next Steps:** Head over to **[Basic Usage](Basic-Usage)** to learn the essential commands!