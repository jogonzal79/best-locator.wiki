# Architecture & Design

Deep dive into Best-Locator's technical architecture, design patterns, and implementation decisions.

## 🏗️ System Overview

Best-Locator follows a layered architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                     CLI Interface Layer                     │
├─────────────────────────────────────────────────────────────┤
│                   Command Handlers Layer                    │
├─────────────────────────────────────────────────────────────┤
│                   Core Business Logic                       │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │ Selector        │  │ AI Engine       │  │ Framework       │ │
│  │ Generator       │  │                 │  │ Formatter       │ │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘ │
├─────────────────────────────────────────────────────────────┤
│                  Infrastructure Layer                       │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │ Browser         │  │ Logger          │  │ Config          │ │
│  │ Manager         │  │                 │  │ Manager         │ │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 🧠 Core Architecture Patterns

### 1. Strategy Pattern
The system uses strategy pattern for selector generation:

```typescript
interface SelectorStrategy {
  generate(element: ElementInfo): Promise<SelectorResult>;
}

class RulesBasedStrategy implements SelectorStrategy {
  async generate(element: ElementInfo): Promise<SelectorResult> {
    // Deterministic rule-based generation
  }
}

class AIBasedStrategy implements SelectorStrategy {
  async generate(element: ElementInfo): Promise<SelectorResult> {
    // AI-powered semantic generation
  }
}
```

### 2. Provider Pattern
AI providers are implemented using the provider pattern:

```typescript
interface AIProvider {
  generateStrategy(prompt: string): Promise<AIResponse>;
}

class OpenAIProvider implements AIProvider { /* ... */ }
class OllamaProvider implements AIProvider { /* ... */ }
```

### 3. Command Pattern
CLI commands follow the command pattern:

```typescript
interface Command {
  execute(args: CommandArgs): Promise<void>;
}

class PickCommand implements Command { /* ... */ }
class ValidateCommand implements Command { /* ... */ }
```

## 🔄 Selector Generation Flow

### Complete Processing Pipeline

```mermaid
graph TD
    A[CLI Command] --> B[Command Handler]
    B --> C[Browser Manager]
    C --> D[Injected Script]
    D --> E[Element Selection]
    E --> F[Element Info Extraction]
    F --> G[ARIA Calculator]
    G --> H[Strategy Decision]
    H --> I{Use AI?}
    I -->|Yes| J[AI Engine]
    I -->|No| K[Rules Engine]
    J --> L[AI Orchestrator]
    L --> M[LLM Provider]
    M --> N[Response Validation]
    N --> O[Strategy Output]
    K --> O
    O --> P[Framework Formatter]
    P --> Q[Final Selector]
    Q --> R[CLI Output]
```

### Key Decision Points

#### 1. Strategy Selection Logic
```typescript
class SelectorGenerator {
  private chooseStrategy(element: ElementInfo): SelectorStrategy {
    // Priority hierarchy:
    // 1. Has stable test attributes? → Rules
    // 2. Has clear semantic role? → Rules  
    // 3. Complex element structure? → AI
    // 4. Fallback → Rules with AI enhancement
  }
}
```

#### 2. Context Enrichment Process
```typescript
class AriaCalculator {
  enrichContext(element: Element): EnrichedContext {
    return {
      accessibleRole: this.calculateRole(element),
      accessibleName: this.calculateName(element),
      semanticContext: this.analyzeSemanticStructure(element),
      domPath: this.calculateStablePath(element)
    };
  }
}
```

## 🤖 AI Engine Architecture

### Hybrid AI Approach

The AI engine combines multiple techniques for optimal results:

#### 1. Context Enrichment First
Instead of sending raw DOM data to the AI, we pre-process elements:

```typescript
// ❌ Poor approach: Raw DOM to AI
const rawHtml = element.outerHTML;
const prompt = `Generate selector for: ${rawHtml}`;

// ✅ Best-Locator approach: Enriched context
const enrichedContext = {
  role: "button",
  accessibleName: "Login",
  semanticPurpose: "authentication",
  domContext: "navigation section"
};
```

#### 2. Strategy-First Generation
AI returns structured strategies, not final code:

```typescript
// AI Response Format
interface AIStrategy {
  strategy: "role" | "text" | "attribute" | "hybrid";
  value: string;
  confidence: number;
  fallback?: AIStrategy;
}

// Example AI Response
{
  "strategy": "role",
  "value": "button|Login",
  "confidence": 0.95,
  "fallback": {
    "strategy": "text",
    "value": "Login",
    "confidence": 0.8
  }
}
```

#### 3. Orchestrated Retry Logic
```typescript
class AIOrchestrator {
  async generateWithRetries(context: ElementContext): Promise<AIStrategy> {
    let attempts = 0;
    const maxAttempts = 3;
    
    while (attempts < maxAttempts) {
      try {
        const response = await this.provider.generate(context);
        const validated = this.validateResponse(response);
        return validated;
      } catch (error) {
        attempts++;
        context = this.enhanceContextForRetry(context, error);
      }
    }
    
    throw new Error('AI generation failed after retries');
  }
}
```

### AI Provider Abstraction

#### Provider Interface
```typescript
interface AIProvider {
  name: string;
  generateStrategy(prompt: string, context: ElementContext): Promise<AIResponse>;
  validateConnection(): Promise<boolean>;
}
```

#### OpenAI Implementation
```typescript
class OpenAIProvider implements AIProvider {
  private async callOpenAI(prompt: string): Promise<AIResponse> {
    const response = await this.client.chat.completions.create({
      model: "gpt-4o",
      messages: [
        { role: "system", content: SYSTEM_PROMPT },
        { role: "user", content: prompt }
      ],
      temperature: 0.1, // Low temperature for consistent results
      response_format: { type: "json_object" }
    });
    
    return this.parseResponse(response);
  }
}
```

#### Ollama Implementation
```typescript
class OllamaProvider implements AIProvider {
  private async callOllama(prompt: string): Promise<AIResponse> {
    const response = await fetch('http://localhost:11434/api/generate', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'llama3.1',
        prompt: prompt,
        format: 'json',
        stream: false
      })
    });
    
    return this.parseResponse(response);
  }
}
```

## 🎯 Framework Formatting Architecture

### Deterministic Output Generation

The `FrameworkFormatter` is 100% deterministic and separate from AI uncertainty:

```typescript
class FrameworkFormatter {
  format(strategy: AIStrategy, framework: Framework): string {
    switch (framework) {
      case 'playwright':
        return this.formatPlaywright(strategy);
      case 'selenium':
        return this.formatSelenium(strategy);
      case 'cypress':
        return this.formatCypress(strategy);
    }
  }
  
  private formatPlaywright(strategy: AIStrategy): string {
    switch (strategy.strategy) {
      case 'role':
        const [role, name] = strategy.value.split('|');
        return `page.getByRole('${role}', { name: '${name}' })`;
      case 'text':
        return `page.getByText('${strategy.value}')`;
      case 'attribute':
        return `page.locator('[${strategy.value}]')`;
    }
  }
}
```

### Framework-Specific Optimizations

#### Playwright Optimizations
- Prioritizes built-in locators (`getByRole`, `getByText`)
- Uses modern selector strategies
- Leverages accessibility features

#### Selenium Optimizations  
- Uses WebDriver-compatible syntax
- Emphasizes XPath when beneficial
- Includes explicit wait suggestions

#### Cypress Optimizations
- Uses Cypress-specific commands
- Includes data-cy attribute preferences
- Optimizes for Cypress retry logic

## 🏛️ Data Flow Architecture

### Element Information Pipeline

```typescript
// 1. Browser-side extraction
interface RawElementInfo {
  tagName: string;
  attributes: Record<string, string>;
  textContent: string;
  boundingRect: DOMRect;
}

// 2. Server-side enrichment
interface EnrichedElementInfo extends RawElementInfo {
  accessibleRole: string;
  accessibleName: string;
  semanticContext: SemanticContext;
  stabilityScore: number;
}

// 3. Strategy generation
interface SelectorStrategy {
  type: StrategyType;
  selector: string;
  confidence: number;
  metadata: StrategyMetadata;
}

// 4. Framework output
interface FormattedSelector {
  framework: Framework;
  code: string;
  language: Language;
  imports?: string[];
}
```

### State Management

#### Browser State
```typescript
class BrowserManager {
  private browsers: Map<string, Browser> = new Map();
  private contexts: Map<string, BrowserContext> = new Map();
  
  async getOrCreateContext(sessionId: string): Promise<BrowserContext> {
    // Manages browser lifecycle and context isolation
  }
}
```

#### Session State
```typescript
interface SessionState {
  sessionId: string;
  selectedElements: ElementInfo[];
  currentStrategy: SelectorStrategy;
  userPreferences: UserPreferences;
}
```

## 🔧 Configuration Architecture

### Hierarchical Configuration

Configuration follows a hierarchy:
1. Command-line arguments (highest priority)
2. Environment variables
3. Configuration file
4. Default values (lowest priority)

```typescript
class ConfigManager {
  resolve(): Configuration {
    return {
      ...this.defaults,
      ...this.loadFromFile(),
      ...this.loadFromEnvironment(),
      ...this.loadFromArgs()
    };
  }
}
```

### Extension Points

#### Custom AI Providers
```typescript
interface CustomAIProvider extends AIProvider {
  configure(config: ProviderConfig): void;
  healthCheck(): Promise<ProviderHealth>;
}
```

#### Custom Formatters
```typescript
interface CustomFormatter {
  name: string;
  format(strategy: AIStrategy): string;
  supports(framework: string): boolean;
}
```

## 🛡️ Error Handling Architecture

### Layered Error Handling

```typescript
// 1. Infrastructure errors
class BrowserError extends Error { /* ... */ }
class NetworkError extends Error { /* ... */ }

// 2. Business logic errors  
class SelectorGenerationError extends Error { /* ... */ }
class ValidationError extends Error { /* ... */ }

// 3. User-facing errors
class UserFriendlyError extends Error {
  constructor(
    message: string,
    public readonly suggestion: string,
    public readonly code: string
  ) { /* ... */ }
}
```

### Recovery Strategies

```typescript
class ErrorRecoveryManager {
  async handleError(error: Error, context: OperationContext): Promise<RecoveryResult> {
    // 1. Classify error type
    // 2. Determine recovery strategy
    // 3. Execute recovery with fallbacks
    // 4. Log for debugging
  }
}
```

## 📊 Performance Architecture

### Optimization Strategies

#### Lazy Loading
- AI providers loaded on demand
- Framework formatters instantiated when needed
- Browser contexts created per session

#### Caching
- Element analysis results cached per session
- AI responses cached for identical contexts
- Browser automation artifacts reused

#### Resource Management
```typescript
class ResourceManager {
  private readonly pools = {
    browsers: new BrowserPool(),
    aiConnections: new ConnectionPool(),
    workers: new WorkerPool()
  };
  
  async cleanup(): Promise<void> {
    // Graceful resource cleanup
  }
}
```

---

**Want to learn about security considerations?** Check out the **Security** page next!