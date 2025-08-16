# Development Guide

Welcome to the Best-Locator development guide! This page contains everything you need to know about contributing to the project.

## 🚀 Getting Started

### Prerequisites
- **Node.js**: v18 or higher
- **npm**: Latest version
- **Git**: For version control
- **Code Editor**: VS Code recommended
- **Appium**: For mobile development (optional)

### Setting Up the Development Environment

1. **Fork and Clone**
   ```bash
   # Fork the repository on GitHub first, then:
   git clone https://github.com/YOUR-USERNAME/best-locator.git
   cd best-locator
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Install Additional Tools**
   ```bash
   # For web testing
   npx playwright install
   
   # For mobile development (optional)
   npm install -g appium
   appium driver install uiautomator2
   appium driver install xcuitest
   ```

4. **Build the Project**
   ```bash
   npm run build
   ```

5. **Run in Development Mode**
   ```bash
   # Test web functionality
   node dist/index.js pick https://example.com --stack react
   
   # Test mobile functionality (requires Appium server)
   node dist/index.js mobile-inspector path/to/app.apk android
   ```

## 📁 Project Structure

Understanding the modern codebase architecture:

```
src/
├── app/                         # Infrastructure & Core Services
│   ├── BrowserManager.ts        # Browser automation management
│   ├── Logger.ts                # Logging utilities
│   └── ...
├── commands/                    # CLI Command Implementations
│   ├── pick.ts                  # Main selection command (web)
│   ├── pick-multiple.ts         # Multiple element selection (web)
│   ├── pick-toggle.ts           # Interactive toggle mode (web)
│   ├── pick-mobile.ts           # Mobile element selection (Appium)
│   ├── pick-mobile-multiple.ts  # Multiple mobile element selection
│   ├── mobile-inspector.ts      # Interactive mobile inspector
│   ├── validate.ts              # Selector validation
│   ├── go.ts                    # Open alias URL and pick
│   ├── ai-test.ts               # Quick test of AI integration
│   ├── init.ts                  # Generate config template
│   ├── config.ts                # Display current configuration
│   ├── hello.ts                 # Welcome command
│   └── ...
├── core/                        # The Application Brain
│   ├── ai/                      # AI-Specific Modules
│   │   ├── AIOrchestrator.ts       # AI coordination & retry logic
│   │   ├── prompts/                # Prompt templates
│   │   ├── providers/              # Provider integrations (e.g., Ollama)
│   │   └── ...
│   ├── generators/             # Selector Generator Logic
│   │   ├── base-generator.ts       # Base reusable logic
│   │   ├── selector-strategy.ts    # Stack strategy interface
│   │   ├── react-strategy.ts       # React-specific logic
│   │   ├── angular-strategy.ts     # Angular-specific logic
│   │   ├── vue-strategy.ts         # Vue-specific logic
│   │   ├── aspnet-strategy.ts      # ASP.NET-specific logic
│   │   └── ...
│   ├── SelectorGenerator.ts    # Main selector generation orchestrator
│   ├── FrameworkFormatter.ts   # Output formatting per framework
│   ├── AriaCalculator.ts       # Accessibility context enrichment
│   └── ...
├── injected-scripts/           # Browser-Side JavaScript
│   ├── element-picker.js       # Element selection UI
│   ├── dom-analyzer.js         # DOM analysis utilities
│   ├── toggle-mode.js          # Persistent toggle mode for web
│   └── ...
├── mobile-ui/                  # UI scripts for Appium visual picking
│   ├── picker-ui.js            # Visual picker overlay (mobile)
│   └── ...
├── types/                      # TypeScript Definitions
│   ├── interfaces.ts           # Core interfaces
│   ├── ai-types.ts             # AI-related types
│   ├── selector-types.ts       # Selector strategy types
│   └── ...
└── index.ts                    # CLI Entry Point
```

## 🧠 Architecture Overview

### Core Design Principles

1. **Separation of Concerns**: Each module has a single, well-defined responsibility
2. **Strategy Pattern**: Framework-aware selector generation strategies
3. **Provider Pattern**: Multiple AI providers (OpenAI, Ollama)
4. **Cross-Platform Design**: Unified interface for web and mobile
5. **Modular Architecture**: Easy to extend with new frameworks and strategies

### Key Components

#### SelectorGenerator
The main orchestrator that decides between framework-aware strategies:

```typescript
class SelectorGenerator {
  async generate(element: ElementInfo, stack?: string): Promise<Selector> {
    // 1. Detect or use provided framework stack
    // 2. Select appropriate strategy (React, Vue, Angular, etc.)
    // 3. Apply framework-specific optimizations
    // 4. Generate selector using strategy
    // 5. Validate result with framework patterns
  }
}
```

#### Stack Strategy System
Framework-specific selector generation strategies:

```typescript
interface ISelectorGeneratorStrategy {
  generateSelector(element: ElementInfo): Promise<Selector>;
  validateSelector(selector: string): boolean;
  getPriorityAttributes(): string[];
  getAvoidPatterns(): RegExp[];
}

class ReactStrategy implements ISelectorGeneratorStrategy {
  // React-specific optimizations
  // Prioritizes data-testid, roles, React patterns
}
```

#### AIOrchestrator
Enhanced AI interactions with framework context:

```typescript
class AIOrchestrator {
  async generateStrategy(context: ElementContext, stack?: string): Promise<AIStrategy> {
    // 1. Include framework context in AI prompt
    // 2. Send enriched context to AI with stack information
    // 3. Validate AI response with framework-aware validation
    // 4. Apply stack-specific post-processing
    // 5. Return validated strategy
  }
}
```

#### Mobile Inspector
Visual mobile testing interface:

```typescript
class MobileInspector {
  async startInspector(appPath: string, platform: string): Promise<void> {
    // 1. Start Appium session
    // 2. Launch web UI at localhost:8100
    // 3. Capture and serve device screenshots
    // 4. Handle user interactions on screenshots
    // 5. Generate mobile-optimized selectors
  }
}
```

## 🛠️ Development Workflow

### Code Conventions

- **TypeScript**: Strict mode enabled with comprehensive typing
- **ESM Modules**: All imports must include `.js` extension
- **Formatting**: Use Prettier for consistent code style
- **Linting**: ESLint configuration with Best-Locator specific rules
- **Framework Patterns**: Follow strategy pattern for new stack support

### Git Workflow

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/add-svelte-support
   # or
   git checkout -b feature/mobile-inspector-improvements
   ```

2. **Make Your Changes**
   - Write code following architecture patterns
   - Add tests for new functionality
   - Update documentation
   - Test with multiple frameworks/platforms

3. **Test Your Changes**
   ```bash
   npm run build
   
   # Test web functionality with different stacks
   node dist/index.js pick https://react-app.com --stack react
   node dist/index.js pick https://vue-app.com --stack vue
   
   # Test mobile functionality (if applicable)
   appium &
   node dist/index.js mobile-inspector app.apk android
   ```

4. **Commit and Push**
   ```bash
   git add .
   git commit -m "feat: add Svelte framework support"
   git push origin feature/add-svelte-support
   ```

5. **Create Pull Request**
   - Open PR against `main` branch
   - Describe your changes and framework impact
   - Include testing across web/mobile platforms
   - Link any related issues

### Testing Strategy

#### Unit Tests
```bash
# Run basic package tests
node scripts/test-package.js

# Test framework-specific functionality
node scripts/test-stack-strategies.js
```

#### Framework Testing
Test with various technology stacks:

```bash
# Test React applications
node dist/index.js pick https://react-demo.com --stack react --ai

# Test Angular applications  
node dist/index.js pick https://angular-demo.com --stack angular --ai

# Test Vue applications
node dist/index.js pick https://vue-demo.com --stack vue --ai

# Test ASP.NET applications
node dist/index.js pick https://aspnet-demo.com --stack aspnet --ai
```

#### Cross-Platform Testing
```bash
# Test web frameworks
node dist/index.js pick-toggle https://demo-app.com --stack react

# Test mobile platforms (requires Appium)
node dist/index.js mobile-inspector sample-app.apk android
node dist/index.js mobile-inspector sample-app.app ios
```

#### AI Provider Testing
```bash
# Test with OpenAI
OPENAI_API_KEY=your-key node dist/index.js pick https://example.com --ai --stack react

# Test with Ollama (ensure ollama serve is running)
node dist/index.js pick https://example.com --ai --stack vue
```

## 🧪 Adding New Features

### Adding a New Framework Stack

1. **Create Strategy Implementation**
   ```typescript
   // src/core/generators/svelte-strategy.ts
   export class SvelteStrategy implements ISelectorGeneratorStrategy {
     getPriorityAttributes(): string[] {
       return ['data-testid', 'data-cy', 'bind:this'];
     }
     
     getAvoidPatterns(): RegExp[] {
       return [/^svelte-[a-f0-9]+/, /^s-/]; // Svelte scoped styles
     }
     
     async generateSelector(element: ElementInfo): Promise<Selector> {
       // Svelte-specific selector generation logic
     }
   }
   ```

2. **Register Strategy**
   ```typescript
   // src/core/SelectorGenerator.ts
   private getStrategy(stack: string): ISelectorGeneratorStrategy {
     switch (stack) {
       case 'svelte':
         return new SvelteStrategy();
       // ... other cases
     }
   }
   ```

3. **Update Configuration Schema**
   ```typescript
   // src/types/interfaces.ts
   type SupportedStack = 'react' | 'vue' | 'angular' | 'svelte' | /* ... */;
   ```

### Adding a New Command

1. **Create Command File**
   ```typescript
   // src/commands/my-command.ts
   export async function myCommand(args: CommandArgs): Promise<void> {
     // Implementation with framework awareness
   }
   ```

2. **Register in CLI**
   ```typescript
   // src/index.ts
   program
     .command('my-command')
     .description('My amazing command')
     .option('--stack <framework>', 'Technology stack')
     .action(myCommand);
   ```

### Adding Mobile Platform Support

1. **Extend Mobile Inspector**
   ```typescript
   // src/commands/mobile-inspector.ts
   async function handleNewPlatform(appPath: string, platform: string) {
     // Platform-specific Appium capabilities
     // Custom screenshot handling
     // Platform-specific selector generation
   }
   ```

2. **Add Platform-Specific Logic**
   ```typescript
   // src/mobile-ui/platform-handlers/
   export class NewPlatformHandler {
     async captureScreenshot(): Promise<Buffer> { /* ... */ }
     async getElementAtCoordinates(x: number, y: number): Promise<Element> { /* ... */ }
   }
   ```

### Adding a New AI Provider

1. **Implement Provider Interface**
   ```typescript
   // src/core/ai/providers/MyProvider.ts
   export class MyProvider implements AIProvider {
     async generateStrategy(prompt: string, context: FrameworkContext): Promise<AIResponse> {
       // Include framework context in AI interactions
     }
   }
   ```

## 🔍 Debugging Tips

### Enable Debug Logging
```bash
DEBUG=best-locator:* node dist/index.js pick https://example.com --stack react
```

### Common Debug Scenarios

1. **Framework Detection Issues**: Check strategy selection logic
2. **AI Not Working**: Verify API keys and provider status
3. **Mobile Issues**: Check Appium server and device connections
4. **Selector Quality**: Test with framework-specific test apps
5. **Toggle Mode Issues**: Debug injected scripts and browser state

### Development Tools

- **VS Code Extensions**: TypeScript, ESLint, Prettier
- **Browser DevTools**: For debugging injected scripts and toggle mode
- **Playwright Inspector**: For browser automation debugging
- **Appium Inspector**: For mobile element inspection
- **Framework DevTools**: React/Vue/Angular DevTools for context

### Framework-Specific Debugging

```bash
# Debug React strategy
DEBUG=best-locator:react node dist/index.js pick https://react-app.com --stack react

# Debug mobile inspector
DEBUG=best-locator:mobile node dist/index.js mobile-inspector app.apk android

# Debug AI with framework context
DEBUG=best-locator:ai node dist/index.js pick https://app.com --stack vue --ai --explain
```

## 📚 Code Style Guide

### TypeScript Best Practices

```typescript
// ✅ Good: Framework-aware interfaces
interface ElementInfo {
  tagName: string;
  attributes: Record<string, string>;
  textContent: string;
  framework?: string; // Framework context
}

// ✅ Good: Strategy pattern implementation
class ReactStrategy implements ISelectorGeneratorStrategy {
  async generateSelector(element: ElementInfo): Promise<string> {
    // React-specific logic with proper typing
  }
}

// ✅ Good: Cross-platform error handling
try {
  const result = await this.strategySelector.generateSelector(element);
  return result;
} catch (error) {
  logger.error(`Strategy failed for ${element.framework}`, error);
  throw new FrameworkError('Selector generation failed', element.framework);
}
```

### Architecture Patterns

- **Strategy Pattern**: For framework-specific logic
- **Factory Pattern**: For creating appropriate strategies
- **Observer Pattern**: For mobile inspector UI updates
- **Command Pattern**: For CLI command implementations

## 🚦 Release Process

### Version Bumping
```bash
# Patch release (bug fixes, minor framework improvements)
npm version patch

# Minor release (new framework support, new commands)
npm version minor

# Major release (breaking changes, architecture changes)
npm version major
```

### Testing Before Release
```bash
# Comprehensive testing across platforms
npm run test:web
npm run test:mobile
npm run test:frameworks
npm run test:ai-providers
```

### Publishing
```bash
npm run build
npm run test:package
npm publish
```

## 🤝 Contributing Guidelines

### Before You Start
- Check existing issues and discussions
- Discuss major changes (new framework support, architecture changes)
- Follow the strategy pattern for framework extensions
- Test across multiple platforms when applicable

### Pull Request Checklist
- [ ] Code builds successfully
- [ ] Framework-specific tests pass
- [ ] Cross-platform functionality tested
- [ ] Documentation updated (including new framework support)
- [ ] Changes tested with AI providers
- [ ] Mobile functionality tested (if applicable)
- [ ] Commit messages are clear and descriptive

### Framework Contribution Guidelines
When adding new framework support:
- [ ] Implement complete ISelectorGeneratorStrategy
- [ ] Add framework-specific attribute priorities
- [ ] Define CSS patterns to avoid
- [ ] Include framework detection logic
- [ ] Add configuration examples
- [ ] Update documentation with framework details

### Code Review Process
1. Maintainer reviews code and architecture fit
2. Framework-specific functionality verification
3. Cross-platform impact assessment
4. AI integration testing
5. Final approval and merge

---

**Ready to contribute?** Check out the **[Testing Guide](Testing-Guide)** for comprehensive testing strategies across frameworks and platforms!