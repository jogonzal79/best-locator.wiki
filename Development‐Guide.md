# Development Guide

Welcome to the Best-Locator development guide! This page contains everything you need to know about contributing to the project.

## 🚀 Getting Started

### Prerequisites
- **Node.js**: v18 or higher
- **npm**: Latest version
- **Git**: For version control
- **Code Editor**: VS Code recommended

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

3. **Build the Project**
   ```bash
   npm run build
   ```

4. **Run in Development Mode**
   ```bash
   # Test your changes
   node dist/index.js pick https://example.com
   ```

## 📁 Project Structure

Understanding the codebase architecture:

```
src/
├── app/                 # Infrastructure & Core Services
│   ├── BrowserManager.ts    # Browser automation management
│   ├── Logger.ts           # Logging utilities
│   └── ...
├── commands/            # CLI Command Implementations
│   ├── pick.ts             # Main selection command
│   ├── pick-multiple.ts    # Multiple element selection
│   ├── pick-toggle.ts      # Interactive toggle mode
│   ├── validate.ts         # Selector validation
│   └── hello.ts            # Welcome command
├── core/                # The Application Brain
│   ├── ai/                 # AI-Specific Modules
│   │   ├── AIOrchestrator.ts   # AI coordination & retry logic
│   │   ├── providers/          # AI provider implementations
│   │   └── prompts/            # AI prompt templates
│   ├── SelectorGenerator.ts    # Main selector generation logic
│   ├── FrameworkFormatter.ts   # Output formatting for frameworks
│   ├── AriaCalculator.ts      # Accessibility context enrichment
│   └── ...
├── injected-scripts/    # Browser-Side JavaScript
│   ├── element-picker.js   # Element selection UI
│   ├── dom-analyzer.js     # DOM analysis utilities
│   └── ...
├── types/              # TypeScript Definitions
│   ├── interfaces.ts       # Core interfaces
│   ├── ai-types.ts        # AI-related types
│   └── ...
└── index.ts            # CLI Entry Point
```

## 🧠 Architecture Overview

### Core Design Principles

1. **Separation of Concerns**: Each module has a single, well-defined responsibility
2. **Strategy Pattern**: AI vs Rules-based generation strategies
3. **Provider Pattern**: Multiple AI providers (OpenAI, Ollama)
4. **Dependency Injection**: Loose coupling between components

### Key Components

#### SelectorGenerator
The main orchestrator that decides between rule-based and AI-powered generation:

```typescript
class SelectorGenerator {
  async generate(element: ElementInfo): Promise<Selector> {
    // 1. Analyze element stability
    // 2. Choose generation strategy
    // 3. Generate selector
    // 4. Validate result
  }
}
```

#### AIOrchestrator
Handles AI interactions with retry logic and validation:

```typescript
class AIOrchestrator {
  async generateStrategy(context: ElementContext): Promise<AIStrategy> {
    // 1. Send enriched context to AI
    // 2. Validate AI response with Zod
    // 3. Retry with repair prompts if needed
    // 4. Return validated strategy
  }
}
```

#### AriaCalculator
Enriches element context with accessibility information:

```typescript
class AriaCalculator {
  calculateAccessibleInfo(element: Element): AccessibleInfo {
    // 1. Calculate accessible role
    // 2. Determine accessible name
    // 3. Find semantic relationships
    // 4. Return enriched context
  }
}
```

## 🛠️ Development Workflow

### Code Conventions

- **TypeScript**: Strict mode enabled
- **ESM Modules**: All imports must include `.js` extension
- **Formatting**: Use Prettier for consistent code style
- **Linting**: ESLint configuration provided

### Git Workflow

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/amazing-new-feature
   ```

2. **Make Your Changes**
   - Write code
   - Add tests
   - Update documentation

3. **Test Your Changes**
   ```bash
   npm run build
   node scripts/test-package.js
   ```

4. **Commit and Push**
   ```bash
   git add .
   git commit -m "feat: add amazing new feature"
   git push origin feature/amazing-new-feature
   ```

5. **Create Pull Request**
   - Open PR against `main` branch
   - Describe your changes clearly
   - Link any related issues

### Testing Strategy

#### Unit Tests
```bash
# Run basic package tests
node scripts/test-package.js
```

#### Manual Testing
Test with various websites and frameworks:

```bash
# Test different frameworks
node dist/index.js pick https://playwright.dev --framework playwright
node dist/index.js pick https://selenium.dev --framework selenium
node dist/index.js pick https://cypress.io --framework cypress

# Test AI providers
OPENAI_API_KEY=your-key node dist/index.js pick https://example.com
# (with Ollama running) node dist/index.js pick https://example.com
```

#### Integration Testing
- Test on various website types (React, Angular, Vue)
- Verify selector quality and stability
- Check framework output formatting

## 🧪 Adding New Features

### Adding a New Command

1. **Create Command File**
   ```typescript
   // src/commands/my-command.ts
   export async function myCommand(args: CommandArgs): Promise<void> {
     // Implementation
   }
   ```

2. **Register in CLI**
   ```typescript
   // src/index.ts
   program
     .command('my-command')
     .description('My amazing command')
     .action(myCommand);
   ```

### Adding a New AI Provider

1. **Implement Provider Interface**
   ```typescript
   // src/core/ai/providers/MyProvider.ts
   export class MyProvider implements AIProvider {
     async generateStrategy(prompt: string): Promise<AIResponse> {
       // Implementation
     }
   }
   ```

2. **Register Provider**
   ```typescript
   // Add to provider factory
   ```

### Adding a New Framework

1. **Extend FrameworkFormatter**
   ```typescript
   // src/core/FrameworkFormatter.ts
   formatForMyFramework(strategy: AIStrategy): string {
     // Implementation
   }
   ```

## 🔍 Debugging Tips

### Enable Debug Logging
```bash
DEBUG=best-locator:* node dist/index.js pick https://example.com
```

### Common Debug Scenarios

1. **AI Not Working**: Check API keys and provider status
2. **Selector Issues**: Test with simple, well-structured websites
3. **Browser Issues**: Verify Playwright installation
4. **Build Issues**: Clear `dist/` and rebuild

### Development Tools

- **VS Code Extensions**: TypeScript, ESLint, Prettier
- **Browser DevTools**: For debugging injected scripts
- **Playwright Inspector**: For browser automation debugging

## 📚 Code Style Guide

### TypeScript Best Practices

```typescript
// ✅ Good: Clear interfaces
interface ElementInfo {
  tagName: string;
  attributes: Record<string, string>;
  textContent: string;
}

// ✅ Good: Explicit return types
async function generateSelector(element: ElementInfo): Promise<string> {
  // Implementation
}

// ✅ Good: Error handling
try {
  const result = await riskyOperation();
  return result;
} catch (error) {
  logger.error('Operation failed', error);
  throw new Error('Detailed error message');
}
```

### File Organization

- **One class per file**
- **Descriptive file names**
- **Group related functionality**
- **Export from index files**

## 🚦 Release Process

### Version Bumping
```bash
# Patch release (bug fixes)
npm version patch

# Minor release (new features)
npm version minor

# Major release (breaking changes)
npm version major
```

### Publishing
```bash
npm run build
npm publish
```

## 🤝 Contributing Guidelines

### Before You Start
- Check existing issues and discussions
- Discuss major changes before implementing
- Follow the existing code style
- Write tests for new features

### Pull Request Checklist
- [ ] Code builds successfully
- [ ] Tests pass
- [ ] Documentation updated
- [ ] Changes tested manually
- [ ] Commit messages are clear

### Code Review Process
1. Maintainer reviews code
2. Feedback addressed
3. Final approval
4. Merge to main

---

**Ready to contribute?** Check out the **Testing Guide** for comprehensive testing strategies!