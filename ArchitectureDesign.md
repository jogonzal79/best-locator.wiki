# Architecture & Design

Deep dive into Best-Locator's technical architecture, design patterns, and implementation decisions for framework-aware, cross-platform selector generation.

## 🏗️ System Overview

Best-Locator follows a layered architecture with clear separation of concerns and framework-aware intelligence:

```
┌────────────────────────────────────────────────────────────────────────────────────────────┐
│                                    CLI Interface Layer                                    │
│         (Entry Point, Command Router, Argument Parsing, Help & Version Flags)             │
├────────────────────────────────────────────────────────────────────────────────────────────┤
│                                  Command Handlers Layer                                   │
│    ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────────────┐ │
│    │   Web Commands  │ │ Mobile Commands │ │ Utility Commands│ │   Shared Processors     │ │
│    │ • pick          │ │ • pick-mobile   │ │ • config        │ │ • element-capture       │ │
│    │ • pick-multiple │ │ • pick-mobile-  │ │ • validate      │ │ • mobile-element-       │ │
│    │ • pick-toggle   │ │   multiple      │ │ • ai-test       │ │   capture               │ │
│    │ • go            │ │ • mobile-       │ │ • init          │ │ • selector-processor    │ │
│    │                 │ │   inspector     │ │ • hello         │ │                         │ │
│    └─────────────────┘ └─────────────────┘ └─────────────────┘ └─────────────────────────┘ │
├────────────────────────────────────────────────────────────────────────────────────────────┤
│                                   Core Business Logic                                     │
│  ┌─────────────────────┐ ┌─────────────────────┐ ┌────────────────────┐ ┌────────────────┐ │
│  │   Generator System  │ │     AI Engine       │ │  Strategy System   │ │ Formatter      │ │
│  │ • GeneratorFactory  │ │ • ai-engine.ts      │ │ • ReactStrategy    │ │ System         │ │
│  │ • PlaywrightGen     │ │ • ai-orchestrator   │ │ • AngularStrategy  │ │ • Web          │ │
│  │ • CypressGen        │ │ • OllamaProvider    │ │ • VueStrategy      │ │   Formatters   │ │
│  │ • SeleniumGen       │ │ • OpenAIProvider    │ │ • ASPNetStrategy   │ │ • Mobile       │ │
│  │ • TestCafeGen       │ │ • PromptTemplates   │ │ • AgnosticStrategy │ │   Formatters   │ │
│  │ • WebdriverIOGen    │ │ • Response          │ │ • StackDetector    │ │ • Multi-       │ │
│  │ • MobileGen         │ │   Validation        │ │ • StrategyResolver │ │   Language     │ │
│  └─────────────────────┘ └─────────────────────┘ └────────────────────┘ └────────────────┘ │
│  ┌─────────────────────┐                                                                   │
│  │ Enhancement System  │ ← Stability Validation, ARIA Enhancement, AI Enhancement         │
│  │ • StabilityValidator│                                                                   │
│  │ • ARIAEnhancer      │                                                                   │
│  │ • AIEnhancer        │                                                                   │
│  │ • FallbackStrategies│                                                                   │
│  └─────────────────────┘                                                                   │
├────────────────────────────────────────────────────────────────────────────────────────────┤
│                                 Infrastructure Layer                                       │
│  ┌─────────────────────┐ ┌─────────────────────┐ ┌─────────────────────┐ ┌──────────────┐ │
│  │   Browser Manager   │ │   Device Manager    │ │   Mobile Inspector  │ │ Config &     │ │
│  │ • Playwright        │ │ • Appium Client     │ │ • Web UI Server     │ │ Logging      │ │
│  │   Integration       │ │ • iOS/Android       │ │ • Element Overlay   │ │ • Config     │ │
│  │ • Script Injection  │ │   Capabilities      │ │ • Screenshot API    │ │   Manager    │ │
│  │ • Navigation        │ │ • Device Sessions   │ │ • Selection API     │ │ • Logger     │ │
│  │   Detection         │ │ • Element Capture   │ │ • Express Server    │ │ • Type       │ │
│  │                     │ │                     │ │                     │ │   System     │ │
│  └─────────────────────┘ └─────────────────────┘ └─────────────────────┘ └──────────────┘ │
│  ┌─────────────────────┐                                                                   │
│  │  Injected Scripts   │ ← Client-side JavaScript for Element Selection                   │
│  │ • single-picker.js  │                                                                   │
│  │ • multi-picker.js   │                                                                   │
│  │ • toggle-mode.js    │   (Advanced navigation, state persistence, performance)          │
│  └─────────────────────┘                                                                   │
├────────────────────────────────────────────────────────────────────────────────────────────┤
│                                   Processing Pipeline                                      │
│  ┌─────────────────────┐ ┌─────────────────────┐ ┌─────────────────────┐ ┌──────────────┐ │
│  │  Element Analysis   │ │   Selector Gen      │ │   Enhancement       │ │   Output     │ │
│  │ • ARIA Calculation  │ │ • Strategy          │ │ • Validation        │ │   Processing │ │
│  │ • Stack Detection   │ │   Resolution        │ │ • AI Enhancement    │ │ • Terminal   │ │
│  │ • Context Gathering │ │ • AI or Traditional │ │ • Stability Check   │ │   Display    │ │
│  │ • Shadow DOM        │ │   Rules Engine      │ │ • Fallback          │ │ • Clipboard  │ │
│  │ • iframe Support    │ │ • Priority Attrs    │ │   Strategies        │ │   Copy       │ │
│  │                     │ │ • Framework Optim   │ │                     │ │ • Confidence │ │
│  └─────────────────────┘ └─────────────────────┘ └─────────────────────┘ └──────────────┘ │
├────────────────────────────────────────────────────────────────────────────────────────────┤
│                                   Data Flow & Types                                       │
│  ┌─────────────────────┐ ┌─────────────────────┐ ┌─────────────────────┐ ┌──────────────┐ │
│  │   Element Info      │ │   Selector Result   │ │   Page Context      │ │   Config     │ │
│  │ • TagName, ID       │ │ • Selector String   │ │ • URL, Title        │ │   Types      │ │
│  │ • Classes, Attrs    │ │ • Confidence Score  │ │ • Stack Detection   │ │ • Framework  │ │
│  │ • Text Content      │ │ • Strategy Type     │ │ • Mobile Platform   │ │   Settings   │ │
│  │ • ARIA Properties   │ │ • AI Enhanced       │ │ • Device Info       │ │ • AI Config  │ │
│  │ • Mobile Bounds     │ │ • Reasoning         │ │                     │ │ • Timeouts   │ │
│  └─────────────────────┘ └─────────────────────┘ └─────────────────────┘ └──────────────┘ │
└────────────────────────────────────────────────────────────────────────────────────────────┘

                                         Data Flow:
   ElementInfo → Strategy Resolution → Selector Generation → Enhancement → Formatting → Output
                                   ↓                    ↑
                               AI Engine ←→ Enhancement System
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
    %% Entry Point
    A[CLI Entry Point<br/>index.ts] --> B[Command Router]
    
    %% Command Layer
    B --> C{Command Type}
    C -->|Web Single| D1[pick.ts]
    C -->|Web Multiple| D2[pick-multiple.ts]
    C -->|Web Toggle| D3[pick-toggle.ts]
    C -->|Mobile Single| D4[pick-mobile.ts]
    C -->|Mobile Multiple| D5[pick-mobile-multiple.ts]
    C -->|Mobile Inspector| D6[mobile-inspector.ts]
    C -->|Utility| D7[config.ts / validate.ts / ai-test.ts]
    
    %% Configuration System
    D1 --> E[Config Manager<br/>config-manager.ts]
    D2 --> E
    D3 --> E
    D4 --> E
    D5 --> E
    D6 --> E
    D7 --> E
    
    %% Platform Detection
    E --> F{Platform Type}
    
    %% Web Path
    F -->|Web| G[Browser Manager<br/>browser-manager.ts]
    G --> H[Playwright Browser Launch]
    H --> I{Capture Mode}
    I -->|Single| J1[single-picker.js]
    I -->|Multiple| J2[multi-picker.js]
    I -->|Toggle| J3[toggle-mode.js]
    
    %% Mobile Path
    F -->|Mobile| K[Device Manager<br/>device-manager.ts]
    K --> L[Appium Connection]
    L --> M[Mobile Inspector UI<br/>mobile-ui/]
    M --> N[Mobile Element Selection]
    
    %% Element Processing
    J1 --> O[Element Capture<br/>element-capture.ts]
    J2 --> O
    J3 --> O
    N --> O2[Mobile Element Capture<br/>mobile-element-capture.ts]
    
    %% Enhanced Element Info
    O --> P[Element Info Extraction]
    O2 --> P2[Mobile Element Info Extraction]
    P --> Q[ARIA Calculator<br/>aria-calculator.ts]
    P2 --> Q2[Mobile ARIA Processing]
    
    %% Stack Detection & Strategy Resolution
    Q --> R[Stack Detector<br/>stack-detector.ts]
    Q2 --> R2[Mobile Platform Detection]
    R --> S[Strategy Resolver<br/>SelectorStrategyResolver.ts]
    R2 --> S2[Mobile Strategy]
    
    %% Strategy Selection
    S --> T{Selected Strategy}
    T -->|React| U1[ReactSelectorStrategy.ts]
    T -->|Angular| U2[AngularSelectorStrategy.ts]
    T -->|Vue| U3[VueSelectorStrategy.ts]
    T -->|ASP.NET| U4[ASPNetSelectorStrategy.ts]
    T -->|Generic| U5[AgnosticSelectorStrategy.ts]
    T -->|Auto-Detect| U6[Multiple Strategies]
    
    %% Generator System
    U1 --> V[Generator Factory<br/>factory.ts]
    U2 --> V
    U3 --> V
    U4 --> V
    U5 --> V
    U6 --> V
    S2 --> V2[Mobile Generator<br/>mobile-selector-generator.ts]
    
    %% Framework-Specific Generators
    V --> W{Framework Type}
    W -->|Playwright| X1[PlaywrightGenerator.ts]
    W -->|Cypress| X2[CypressGenerator.ts]
    W -->|Selenium| X3[SeleniumGenerator.ts]
    W -->|TestCafe| X4[TestCafeGenerator.ts]
    W -->|WebdriverIO| X5[WebdriverIOGenerator.ts]
    W -->|Legacy| X6[SelectorGenerator.ts]
    
    %% AI Enhancement Decision
    X1 --> Y{AI Enabled?}
    X2 --> Y
    X3 --> Y
    X4 --> Y
    X5 --> Y
    X6 --> Y
    V2 --> Y2{AI Enabled?}
    
    %% AI Path
    Y -->|Yes| Z[AI Engine<br/>ai-engine.ts]
    Y2 -->|Yes| Z
    Z --> AA[AI Orchestrator<br/>ai-orchestrator.ts]
    AA --> BB[Provider Factory<br/>ai-provider-factory.ts]
    BB --> CC{AI Provider}
    CC -->|Local| DD[Ollama Provider<br/>ollama-provider.ts]
    CC -->|Cloud| EE[OpenAI Provider<br/>openai-provider.ts]
    DD --> FF[AI Response]
    EE --> FF
    FF --> GG[Response Validation & Normalization]
    
    %% Traditional Path
    Y -->|No| HH[Traditional Rules Engine]
    Y2 -->|No| HH2[Mobile Rules Engine]
    HH --> II[Priority Attributes Check]
    HH2 --> II2[Mobile Priority Check]
    II --> JJ[ARIA Strategy]
    II2 --> JJ2[Mobile Accessibility Check]
    JJ --> KK[Semantic Attributes]
    JJ2 --> KK2[Mobile Semantic Check]
    KK --> LL[Stable CSS/ID]
    KK2 --> LL2[Mobile Resource ID]
    LL --> MM[Text Content]
    LL2 --> MM2[Mobile Text/Content-Desc]
    MM --> NN[Fallback Strategy]
    MM2 --> NN2[Mobile Fallback]
    
    %% Selector Result Convergence
    GG --> OO[Selector Result<br/>SelectorResult]
    NN --> OO
    NN2 --> OO2[Mobile Selector Result]
    
    %% Enhancement System
    OO --> PP[Enhancement Pipeline]
    OO2 --> PP2[Mobile Enhancement]
    PP --> QQ[Stability Validator<br/>StabilityValidator.ts]
    PP2 --> QQ2[Mobile Stability Check]
    QQ --> RR[ARIA Enhancer<br/>ARIAEnhancer.ts]
    QQ2 --> RR2[Mobile ARIA Enhancement]
    RR --> SS[AI Enhancer<br/>AIEnhancer.ts]
    RR2 --> SS2[Mobile AI Enhancement]
    
    %% Framework Formatting
    SS --> TT[Framework Formatter<br/>framework-formatter.ts]
    SS2 --> TT2[Mobile Framework Formatter]
    TT --> UU{Target Framework}
    TT2 --> UU2{Mobile Platform}
    
    %% Web Framework Formatters
    UU -->|Playwright| VV1[playwright-formatter.ts]
    UU -->|Cypress| VV2[cypress-formatter.ts]
    UU -->|Selenium| VV3[selenium-formatter.ts]
    UU -->|TestCafe| VV4[testcafe-formatter.ts]
    UU -->|WebdriverIO| VV5[webdriverio-formatter.ts]
    
    %% Mobile Platform Formatters
    UU2 -->|iOS/Android| WW1[appium-formatter.ts]
    
    %% Language Output
    VV1 --> XX[Language Adaptation]
    VV2 --> XX
    VV3 --> XX
    VV4 --> XX
    VV5 --> XX
    WW1 --> XX2[Mobile Language Adaptation]
    
    XX --> YY{Output Language}
    XX2 --> YY2{Mobile Output Language}
    YY -->|TypeScript| ZZ1[TypeScript Code]
    YY -->|JavaScript| ZZ2[JavaScript Code]
    YY -->|Python| ZZ3[Python Code]
    YY -->|Java| ZZ4[Java Code]
    YY -->|C#| ZZ5[C# Code]
    
    YY2 -->|TypeScript| AAA1[Mobile TypeScript]
    YY2 -->|JavaScript| AAA2[Mobile JavaScript]
    YY2 -->|Python| AAA3[Mobile Python]
    YY2 -->|Java| AAA4[Mobile Java]
    YY2 -->|C#| AAA5[Mobile C#]
    
    %% Final Output Processing
    ZZ1 --> BBB[Selector Processor<br/>selector-processor.ts]
    ZZ2 --> BBB
    ZZ3 --> BBB
    ZZ4 --> BBB
    ZZ5 --> BBB
    AAA1 --> BBB2[Mobile Selector Processor]
    AAA2 --> BBB2
    AAA3 --> BBB2
    AAA4 --> BBB2
    AAA5 --> BBB2
    
    %% Output & Utilities
    BBB --> CCC[Terminal Output<br/>logger.ts]
    BBB2 --> CCC
    BBB --> DDD[Clipboard Copy]
    BBB2 --> DDD
    BBB --> EEE[Confidence Display]
    BBB2 --> EEE
    BBB --> FFF[AI Explanation<br/>if --explain]
    BBB2 --> FFF
    
    %% Error Handling & Validation
    CCC --> GGG[Validation System<br/>selector-validator.ts]
    GGG --> HHH[Performance Monitoring]
    HHH --> III[Final CLI Output]

    %% Styling
    classDef entryPoint fill:#e1f5fe,stroke:#01579b,stroke-width:2px,color:#000
    classDef command fill:#f3e5f5,stroke:#4a148c,stroke-width:2px,color:#000
    classDef config fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000
    classDef platform fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px,color:#000
    classDef script fill:#fce4ec,stroke:#880e4f,stroke-width:2px,color:#000
    classDef strategy fill:#f1f8e9,stroke:#33691e,stroke-width:2px,color:#000
    classDef ai fill:#e3f2fd,stroke:#0d47a1,stroke-width:2px,color:#000
    classDef formatter fill:#fef7ff,stroke:#4a148c,stroke-width:2px,color:#000
    classDef output fill:#e0f2f1,stroke:#00695c,stroke-width:2px,color:#000
    
    class A entryPoint
    class D1,D2,D3,D4,D5,D6,D7 command
    class E config
    class G,K platform
    class J1,J2,J3 script
    class U1,U2,U3,U4,U5,U6 strategy
    class Z,AA,BB,CC,DD,EE ai
    class VV1,VV2,VV3,VV4,VV5,WW1 formatter
    class CCC,DDD,EEE,FFF,III output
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