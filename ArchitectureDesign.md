# Architecture & Design

Deep dive into Best-Locator's technical architecture, design patterns, and implementation decisions for framework-aware, cross-platform selector generation.

## 🏗️ System Overview

Best-Locator follows a layered architecture with clear separation of concerns and framework-aware intelligence:

```
┌──────────────────────────────────────────────────────────────┐
│                      CLI Interface Layer                     │
│    (Entry Point, Argument Parsing, Help & Version Flags)     │
├──────────────────────────────────────────────────────────────┤
│                    Command Handlers Layer                    │
│      (pick, pick-toggle, pick-mobile, validate, etc.)        │
├──────────────────────────────────────────────────────────────┤
│                     Core Business Logic                      │
│  ┌────────────────────┐  ┌────────────────────┐  ┌───────────┐│
│  │ Selector Generator │  │     AI Engine      │  │ Formatter ││
│  └────────────────────┘  └────────────────────┘  └───────────┘│
│  ┌────────────────────┐                                      │
│  │ Stack Strategy Map │  ← react | vue | aspnet | etc.       │
│  └────────────────────┘                                      │
├──────────────────────────────────────────────────────────────┤
│                   Infrastructure Layer                       │
│  ┌────────────────────┐ ┌──────────────────┐ ┌──────────────┐│
│  │ Browser Manager    │ │ Logger           │ │ Config Loader││
│  └────────────────────┘ └──────────────────┘ └──────────────┘│
│  ┌────────────────────┐                                      │
│  │ Mobile Inspector   │  ← Appium Client Wrapper             │
│  └────────────────────┘                                      │
└──────────────────────────────────────────────────────────────┘
```

## 🧠 Core Architecture Patterns

### 1. Strategy Pattern (Framework-Aware)
The system uses strategy pattern for framework-specific selector generation:

```typescript
interface ISelectorGeneratorStrategy {
  generateSelector(element: ElementInfo): Promise<SelectorResult>;
  getPriorityAttributes(): string[];
  getAvoidPatterns(): RegExp[];
  validateSelector(selector: string): boolean;
}

class ReactStrategy implements ISelectorGeneratorStrategy {
  getPriorityAttributes(): string[] {
    return ['data-testid', 'role', 'aria-label', 'data-cy'];
  }
  
  getAvoidPatterns(): RegExp[] {
    return [/^css-/, /^emotion-/, /^sc-/]; // CSS-in-JS patterns
  }
  
  async generateSelector(element: ElementInfo): Promise<SelectorResult> {
    // React-specific selector generation logic
    // Prioritizes testing best practices for React
  }
}

class VueStrategy implements ISelectorGeneratorStrategy {
  getPriorityAttributes(): string[] {
    return ['data-testid', 'data-cy', 'v-test', 'ref'];
  }
  
  getAvoidPatterns(): RegExp[] {
    return [/^v-[a-f0-9]+/, /^data-v-/]; // Vue scoped styles
  }
  
  async generateSelector(element: ElementInfo): Promise<SelectorResult> {
    // Vue-specific selector generation logic
  }
}
```

### 2. Provider Pattern (Cross-Platform)
AI providers and platform managers implemented using provider pattern:

```typescript
interface AIProvider {
  generateStrategy(prompt: string, context: FrameworkContext): Promise<AIResponse>;
}

interface PlatformProvider {
  captureElement(coordinates: Coordinates): Promise<ElementInfo>;
  validateSelector(selector: string): Promise<boolean>;
}

class OpenAIProvider implements AIProvider { /* ... */ }
class OllamaProvider implements AIProvider { /* ... */ }
class AppiumProvider implements PlatformProvider { /* ... */ }
class PlaywrightProvider implements PlatformProvider { /* ... */ }
```

### 3. Command Pattern (Cross-Platform Commands)
CLI commands follow the command pattern with platform awareness:

```typescript
interface Command {
  execute(args: CommandArgs): Promise<void>;
}

class PickCommand implements Command {
  async execute(args: CommandArgs): Promise<void> {
    // Web-based element selection with framework awareness
  }
}

class PickMobileCommand implements Command {
  async execute(args: CommandArgs): Promise<void> {
    // Mobile-based element selection via Appium
  }
}

class MobileInspectorCommand implements Command {
  async execute(args: CommandArgs): Promise<void> {
    // Visual mobile inspector interface
  }
}
```

### 4. Factory Pattern (Strategy Selection)
Framework strategies are created using factory pattern:

```typescript
class StrategyFactory {
  createStrategy(stack: string): ISelectorGeneratorStrategy {
    switch (stack) {
      case 'react':
        return new ReactStrategy();
      case 'vue':
        return new VueStrategy();
      case 'angular':
        return new AngularStrategy();
      case 'aspnet':
        return new AspNetStrategy();
      case 'svelte':
        return new SvelteStrategy();
      case 'lit':
        return new LitStrategy();
      case 'vanilla':
        return new VanillaStrategy();
      case 'custom':
        return new CustomStrategy();
      default:
        return new DefaultStrategy();
    }
  }
}
```

## 🔄 Framework-Aware Selector Generation Flow

### Complete Processing Pipeline

```mermaid
graph TD
    A[CLI Command] --> B[Command Handler]
    B --> C{Is Web or Mobile?}
    C -->|Web| D[Browser Manager]
    C -->|Mobile| D2[Appium Inspector]
    D --> E[Injected Script]
    D2 --> E2[Appium DOM Snapshot]
    E --> F[Element Selection]
    E2 --> F
    F --> G[Element Info Extraction]
    G --> H[ARIA Calculator]
    H --> I[Stack Strategy Resolver]
    I --> J[Selected Strategy e.g. ReactStrategy]
    J --> K{Use AI?}
    K -->|Yes| L[AI Engine]
    L --> M[AI Orchestrator]
    M --> N[LLM Provider]
    N --> O[Response Validation]
    K -->|No| P[Rules Engine]
    
    O --> Q[Selector Result]
    P --> Q
    Q --> R[Framework Formatter]
    R --> S[Final Selector]
    S --> T[CLI Output]
```

### Key Decision Points

#### 1. Platform Detection Logic
```typescript
class PlatformDetector {
  detectPlatform(command: string, args: CommandArgs): Platform {
    if (command.includes('mobile')) {
      return Platform.Mobile;
    }
    return Platform.Web;
  }
}
```

#### 2. Framework Strategy Selection Logic
```typescript
class StackStrategyResolver {
  resolveStrategy(element: ElementInfo, userStack?: string): ISelectorGeneratorStrategy {
    // Priority hierarchy:
    // 1. User-specified stack (--stack react)
    // 2. Configuration file defaultStack
    // 3. Automatic framework detection
    // 4. Fallback to vanilla strategy
    
    const detectedStack = userStack || this.config.defaultStack || this.detectFramework(element);
    return this.strategyFactory.createStrategy(detectedStack);
  }
  
  private detectFramework(element: ElementInfo): string {
    // Auto-detection logic based on DOM patterns
    if (this.hasReactPatterns(element)) return 'react';
    if (this.hasVuePatterns(element)) return 'vue';
    if (this.hasAngularPatterns(element)) return 'angular';
    return 'vanilla';
  }
}
```

#### 3. Cross-Platform Context Enrichment
```typescript
class AriaCalculator {
  enrichContext(element: Element, platform: Platform): EnrichedContext {
    const baseContext = {
      accessibleRole: this.calculateRole(element),
      accessibleName: this.calculateName(element),
      semanticContext: this.analyzeSemanticStructure(element)
    };
    
    if (platform === Platform.Mobile) {
      return {
        ...baseContext,
        mobileContext: this.analyzeMobileContext(element)
      };
    }
    
    return baseContext;
  }
}
```

## 🤖 AI Engine Architecture

### Framework-Aware Hybrid AI Approach

The AI engine now includes framework context for optimal results:

#### 1. Framework-Enhanced Context
```typescript
interface FrameworkContext {
  stack: string;
  priorityAttributes: string[];
  avoidPatterns: RegExp[];
  bestPractices: string[];
  platform: Platform;
}

// Enhanced context sent to AI
const contextWithFramework = {
  element: enrichedElementInfo,
  framework: {
    stack: 'react',
    priorityAttributes: ['data-testid', 'role', 'aria-label'],
    avoidPatterns: [/^css-/, /^emotion-/],
    bestPractices: [
      'Prefer data-testid over CSS classes',
      'Use semantic roles when available',
      'Avoid styled-components generated classes'
    ]
  },
  platform: 'web'
};
```

#### 2. Framework-Aware Strategy Generation
```typescript
// AI Response Format with Framework Context
interface AIStrategy {
  strategy: "role" | "testid" | "text" | "attribute" | "hybrid";
  value: string;
  confidence: number;
  frameworkSpecific: boolean;
  explanation?: string;
  fallback?: AIStrategy;
}

// Example AI Response for React
{
  "strategy": "testid",
  "value": "submit-button",
  "confidence": 0.95,
  "frameworkSpecific": true,
  "explanation": "React component uses data-testid pattern for testing",
  "fallback": {
    "strategy": "role",
    "value": "button|Submit",
    "confidence": 0.8
  }
}
```

#### 3. Cross-Platform AI Orchestration
```typescript
class AIOrchestrator {
  async generateWithFrameworkContext(
    context: ElementContext, 
    framework: FrameworkContext,
    platform: Platform
  ): Promise<AIStrategy> {
    
    const prompt = this.buildFrameworkAwarePrompt(context, framework, platform);
    
    let attempts = 0;
    const maxAttempts = 3;
    
    while (attempts < maxAttempts) {
      try {
        const response = await this.provider.generate(prompt);
        const validated = this.validateWithFramework(response, framework);
        return validated;
      } catch (error) {
        attempts++;
        framework = this.enhanceFrameworkContext(framework, error);
      }
    }
    
    throw new FrameworkAwareError('AI generation failed', framework.stack);
  }
}
```

### Cross-Platform AI Providers

#### Enhanced OpenAI Implementation
```typescript
class OpenAIProvider implements AIProvider {
  async generateStrategy(prompt: string, context: FrameworkContext): Promise<AIResponse> {
    const systemPrompt = this.buildSystemPrompt(context);
    
    const response = await this.client.chat.completions.create({
      model: "gpt-4o",
      messages: [
        { role: "system", content: systemPrompt },
        { role: "user", content: prompt }
      ],
      temperature: 0.1,
      response_format: { type: "json_object" }
    });
    
    return this.parseFrameworkAwareResponse(response, context);
  }
  
  private buildSystemPrompt(context: FrameworkContext): string {
    return `You are an expert in ${context.stack} testing best practices.
    
    Framework-specific guidelines:
    ${context.bestPractices.join('\n')}
    
    Prioritize these attributes: ${context.priorityAttributes.join(', ')}
    Avoid these patterns: ${context.avoidPatterns.map(p => p.source).join(', ')}
    
    Platform: ${context.platform}`;
  }
}
```

## 📱 Mobile Inspector Architecture

### Visual Mobile Testing System

```typescript
class MobileInspector {
  private appiumClient: AppiumClient;
  private webServer: WebServer;
  private screenshotManager: ScreenshotManager;
  
  async startInspector(appPath: string, platform: string): Promise<void> {
    // 1. Initialize Appium session
    this.appiumClient = await this.createAppiumSession(appPath, platform);
    
    // 2. Start web UI server
    this.webServer = await this.startWebServer(8100);
    
    // 3. Begin screenshot streaming
    this.screenshotManager = new ScreenshotManager(this.appiumClient);
    
    // 4. Handle user interactions
    this.setupInteractionHandlers();
  }
  
  private async handleElementClick(coordinates: Coordinates): Promise<SelectorResult> {
    // 1. Get element at coordinates via Appium
    const element = await this.appiumClient.getElementAtCoordinates(coordinates);
    
    // 2. Extract mobile-specific element info
    const elementInfo = await this.extractMobileElementInfo(element);
    
    // 3. Generate mobile-optimized selector
    const selector = await this.generateMobileSelector(elementInfo);
    
    return selector;
  }
}
```

### Mobile-Specific Strategy Patterns

```typescript
class MobileStrategy {
  generateSelector(element: MobileElementInfo, platform: 'android' | 'ios'): Promise<string> {
    if (platform === 'android') {
      return this.generateAndroidSelector(element);
    } else {
      return this.generateIOSSelector(element);
    }
  }
  
  private generateAndroidSelector(element: MobileElementInfo): string {
    // Android-specific selectors (accessibility-id, resource-id, etc.)
    if (element.resourceId) {
      return `driver.findElement(By.id("${element.resourceId}"))`;
    }
    if (element.contentDesc) {
      return `driver.findElement(By.accessibilityId("${element.contentDesc}"))`;
    }
    // Fallback patterns...
  }
  
  private generateIOSSelector(element: MobileElementInfo): string {
    // iOS-specific selectors (accessibility-id, class chain, etc.)
    if (element.accessibilityId) {
      return `driver.findElement(By.accessibilityId("${element.accessibilityId}"))`;
    }
    if (element.name) {
      return `driver.findElement(By.name("${element.name}"))`;
    }
    // Fallback patterns...
  }
}
```

## 🎯 Framework Formatting Architecture

### Framework-Aware Output Generation

The `FrameworkFormatter` now includes framework-specific optimizations:

```typescript
class FrameworkFormatter {
  format(
    strategy: AIStrategy, 
    framework: Framework, 
    language: Language,
    stack?: string
  ): FormattedResult {
    
    const baseCode = this.generateBaseCode(strategy, framework);
    const optimizedCode = this.applyFrameworkOptimizations(baseCode, stack);
    const languageCode = this.convertToLanguage(optimizedCode, language);
    
    return {
      code: languageCode,
      imports: this.generateImports(framework, language),
      explanation: this.generateExplanation(strategy, stack)
    };
  }
  
  private applyFrameworkOptimizations(code: string, stack?: string): string {
    switch (stack) {
      case 'react':
        return this.optimizeForReact(code);
      case 'vue':
        return this.optimizeForVue(code);
      case 'angular':
        return this.optimizeForAngular(code);
      default:
        return code;
    }
  }
  
  private optimizeForReact(code: string): string {
    // React-specific optimizations
    // - Prefer getByTestId for data-testid
    // - Add React Testing Library patterns
    // - Include best practice comments
    return code.replace(/locator\('\[data-testid="([^"]+)"\]'\)/, 
                       'getByTestId("$1")');
  }
}
```

### Cross-Platform Framework Support

```typescript
interface PlatformFrameworkMatrix {
  [platform: string]: {
    [framework: string]: {
      [language: string]: TemplateGenerator;
    };
  };
}

// Web Platform Support
const webSupport = {
  playwright: {
    typescript: new PlaywrightTSGenerator(),
    javascript: new PlaywrightJSGenerator(),
    python: new PlaywrightPyGenerator(),
    java: new PlaywrightJavaGenerator(),
    csharp: new PlaywrightCSharpGenerator()
  },
  selenium: {
    typescript: new SeleniumTSGenerator(),
    // ... other languages
  }
};

// Mobile Platform Support  
const mobileSupport = {
  appium: {
    typescript: new AppiumTSGenerator(),
    javascript: new AppiumJSGenerator(),
    python: new AppiumPyGenerator(),
    java: new AppiumJavaGenerator(),
    csharp: new AppiumCSharpGenerator()
  }
};
```

## 🏛️ Data Flow Architecture

### Framework-Aware Element Information Pipeline

```typescript
// 1. Platform-specific extraction
interface RawElementInfo {
  tagName: string;
  attributes: Record<string, string>;
  textContent: string;
  platform: 'web' | 'mobile';
  boundingRect?: DOMRect;
  mobileAttributes?: MobileAttributes;
}

// 2. Framework-enhanced enrichment
interface FrameworkEnrichedElementInfo extends RawElementInfo {
  framework: string;
  frameworkPatterns: string[];
  priorityAttributes: string[];
  avoidPatterns: RegExp[];
  accessibleRole: string;
  accessibleName: string;
  stabilityScore: number;
}

// 3. Strategy generation with framework context
interface FrameworkAwareSelectorStrategy {
  type: StrategyType;
  selector: string;
  confidence: number;
  framework: string;
  frameworkSpecific: boolean;
  explanation: string;
  metadata: FrameworkMetadata;
}

// 4. Platform and framework optimized output
interface CrossPlatformFormattedSelector {
  platform: Platform;
  framework: Framework;
  language: Language;
  code: string;
  imports?: string[];
  bestPractices?: string[];
  frameworkNotes?: string;
}
```

### State Management

#### Cross-Platform Session State
```typescript
interface UnifiedSessionState {
  sessionId: string;
  platform: Platform;
  framework?: string;
  selectedElements: ElementInfo[];
  currentStrategy: SelectorStrategy;
  userPreferences: UserPreferences;
  mobileSession?: AppiumSession;
  webSession?: BrowserSession;
}

class SessionManager {
  private sessions: Map<string, UnifiedSessionState> = new Map();
  
  async createSession(platform: Platform, config: SessionConfig): Promise<string> {
    const sessionId = this.generateSessionId();
    const session: UnifiedSessionState = {
      sessionId,
      platform,
      framework: config.stack,
      selectedElements: [],
      currentStrategy: this.getDefaultStrategy(platform),
      userPreferences: config.preferences
    };
    
    if (platform === Platform.Mobile) {
      session.mobileSession = await this.createMobileSession(config);
    } else {
      session.webSession = await this.createWebSession(config);
    }
    
    this.sessions.set(sessionId, session);
    return sessionId;
  }
}
```

## 🔧 Configuration Architecture

### Framework-Aware Hierarchical Configuration

```typescript
interface FrameworkAwareConfiguration {
  // Core settings
  defaultFramework: Framework;
  defaultLanguage: Language;
  defaultStack: string;
  
  // Framework-specific configurations
  stackConfig: {
    [stack: string]: {
      priorityAttributes: string[];
      avoidPatterns: RegExp[];
      customRules?: CustomRule[];
    };
  };
  
  // Platform-specific settings
  web: {
    browser: string;
    headless: boolean;
  };
  
  mobile: {
    appium: AppiumConfig;
    platforms: {
      android: AndroidConfig;
      ios: IOSConfig;
    };
  };
  
  // AI configuration with framework context
  ai: {
    enabled: boolean;
    provider: string;
    includeFrameworkContext: boolean;
    providers: {
      openai: OpenAIConfig;
      ollama: OllamaConfig;
    };
  };
}

class ConfigManager {
  resolve(): FrameworkAwareConfiguration {
    const base = this.loadBaseConfig();
    const frameeworkOverrides = this.loadFrameworkConfig(base.defaultStack);
    const platformOverrides = this.loadPlatformConfig();
    
    return this.mergeConfigurations(base, frameeworkOverrides, platformOverrides);
  }
}
```

## 🛡️ Error Handling Architecture

### Cross-Platform Framework-Aware Error Handling

```typescript
// 1. Platform-specific errors
class WebBrowserError extends Error { /* ... */ }
class MobileAppiumError extends Error { /* ... */ }
class NetworkError extends Error { /* ... */ }

// 2. Framework-specific errors
class FrameworkDetectionError extends Error {
  constructor(message: string, public readonly detectedFrameworks: string[]) {
    super(message);
  }
}

class FrameworkStrategyError extends Error {
  constructor(message: string, public readonly framework: string) {
    super(message);
  }
}

// 3. Cross-platform user-facing errors
class CrossPlatformError extends Error {
  constructor(
    message: string,
    public readonly platform: Platform,
    public readonly framework?: string,
    public readonly suggestion?: string,
    public readonly code?: string
  ) {
    super(message);
  }
}
```

### Framework-Aware Recovery Strategies

```typescript
class ErrorRecoveryManager {
  async handleFrameworkError(
    error: FrameworkStrategyError, 
    context: OperationContext
  ): Promise<RecoveryResult> {
    
    // 1. Try fallback framework detection
    if (error instanceof FrameworkDetectionError) {
      return this.tryFallbackDetection(context);
    }
    
    // 2. Fallback to vanilla strategy
    if (error instanceof FrameworkStrategyError) {
      return this.fallbackToVanillaStrategy(context);
    }
    
    // 3. Cross-platform fallbacks
    return this.tryCrossPlatformFallback(context);
  }
}
```

## 📊 Performance Architecture

### Cross-Platform Optimization Strategies

#### Framework-Aware Lazy Loading
```typescript
class FrameworkStrategyLoader {
  private strategies: Map<string, ISelectorGeneratorStrategy> = new Map();
  
  async getStrategy(framework: string): Promise<ISelectorGeneratorStrategy> {
    if (!this.strategies.has(framework)) {
      const strategy = await this.loadStrategy(framework);
      this.strategies.set(framework, strategy);
    }
    return this.strategies.get(framework)!;
  }
  
  private async loadStrategy(framework: string): Promise<ISelectorGeneratorStrategy> {
    // Dynamic imports for framework strategies
    switch (framework) {
      case 'react':
        const { ReactStrategy } = await import('./strategies/react-strategy.js');
        return new ReactStrategy();
      // ... other frameworks
    }
  }
}
```

#### Cross-Platform Resource Management
```typescript
class CrossPlatformResourceManager {
  private readonly pools = {
    webBrowsers: new BrowserPool(),
    mobileConnections: new AppiumPool(),
    aiConnections: new ConnectionPool(),
    strategyInstances: new StrategyPool()
  };
  
  async cleanup(): Promise<void> {
    await Promise.all([
      this.pools.webBrowsers.cleanup(),
      this.pools.mobileConnections.cleanup(),
      this.pools.aiConnections.cleanup(),
      this.pools.strategyInstances.cleanup()
    ]);
  }
}
```

#### Framework-Aware Caching
```typescript
interface CacheKey {
  elementHash: string;
  framework: string;
  platform: Platform;
  aiEnabled: boolean;
}

class FrameworkAwareCache {
  private cache: Map<string, SelectorResult> = new Map();
  
  get(key: CacheKey): SelectorResult | undefined {
    const cacheKeyString = this.serializeCacheKey(key);
    return this.cache.get(cacheKeyString);
  }
  
  set(key: CacheKey, result: SelectorResult): void {
    const cacheKeyString = this.serializeCacheKey(key);
    this.cache.set(cacheKeyString, result);
  }
}
```

---

**Want to learn about security considerations?** Check out the **[Security](Security)** page to understand how Best-Locator handles API keys, data privacy, and cross-platform security!