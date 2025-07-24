# CI/CD

Continuous Integration and Continuous Deployment setup and best practices for Best-Locator.

## 🚀 Current CI/CD Status

Currently, Best-Locator uses a **manual release process** with basic automated testing. This page outlines the current setup and planned improvements for automated CI/CD pipelines.

## 🧪 Current Testing Pipeline

### Manual Testing Process
```bash
# Current testing workflow
npm install
npm run build
node scripts/test-package.js
```

The `test-package.js` script performs:
- ✅ Package import verification
- ✅ CLI command registration testing
- ✅ Build artifact validation
- ✅ Basic functionality testing

### Test Coverage
- **Unit Tests**: Basic package functionality
- **Integration Tests**: CLI command execution
- **Manual Tests**: Real-world usage scenarios
- **Compatibility Tests**: Multiple Node.js versions

## 🔧 Proposed CI/CD Architecture

### GitHub Actions Pipeline

#### Basic CI Pipeline
```yaml
# .github/workflows/ci.yml
name: Best-Locator CI
on: 
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build_and_test:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        node-version: [18.x, 20.x, 22.x]
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        
      - name: Setup Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Build project
        run: npm run build
        
      - name: Run tests
        run: node scripts/test-package.js
        
      - name: Install Playwright browsers
        run: npx playwright install
        
      - name: Run integration tests
        run: npm run test:integration
        
      - name: Lint code
        run: npm run lint
        
      - name: Type check
        run: npm run type-check
```

#### Multi-Platform Testing
```yaml
# .github/workflows/cross-platform.yml
name: Cross-Platform Testing
on: [push, pull_request]

jobs:
  test:
    runs-on: ${{ matrix.os }}
    
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node-version: [18.x, 20.x]
    
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      
      - name: Install dependencies
        run: npm ci
        
      - name: Build and test
        run: |
          npm run build
          node scripts/test-package.js
```

### Advanced Testing Pipeline

#### End-to-End Testing
```yaml
# .github/workflows/e2e.yml
name: End-to-End Testing
on: [push, pull_request]

jobs:
  e2e_tests:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20.x'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Build project
        run: npm run build
        
      - name: Install Playwright
        run: npx playwright install
        
      - name: Run E2E tests
        run: npm run test:e2e
        env:
          # Test with mock AI provider to avoid API costs
          BEST_LOCATOR_TEST_MODE: true
          
      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: e2e-test-results
          path: test-results/
```

#### Security Scanning
```yaml
# .github/workflows/security.yml
name: Security Audit
on: 
  push:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * 0'  # Weekly scan

jobs:
  security:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Run npm audit
        run: npm audit --audit-level high
        
      - name: Run CodeQL analysis
        uses: github/codeql-action/init@v3
        with:
          languages: javascript
          
      - name: Perform CodeQL analysis
        uses: github/codeql-action/analyze@v3
```

## 📦 Release Pipeline

### Automated Release Process

#### Version Management
```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          
      - uses: actions/setup-node@v4
        with:
          node-version: '20.x'
          registry-url: 'https://registry.npmjs.org'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Build project
        run: npm run build
        
      - name: Run full test suite
        run: npm run test:all
        
      - name: Generate changelog
        run: npm run changelog
        
      - name: Publish to npm
        run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
          
      - name: Create GitHub release
        uses: actions/create-release@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tag_name: ${{ github.ref }}
          release_name: Release ${{ github.ref }}
          body_path: CHANGELOG.md
          draft: false
          prerelease: false
```

#### Pre-release Pipeline
```yaml
# .github/workflows/prerelease.yml
name: Pre-release
on:
  push:
    branches: [ develop ]

jobs:
  prerelease:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20.x'
          registry-url: 'https://registry.npmjs.org'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Build project
        run: npm run build
        
      - name: Run tests
        run: npm run test:all
        
      - name: Publish beta version
        run: npm publish --tag beta
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

## 🔍 Quality Gates

### Code Quality Checks

#### ESLint Configuration
```javascript
// .eslintrc.js
module.exports = {
  extends: [
    '@typescript-eslint/recommended',
    'prettier'
  ],
  parser: '@typescript-eslint/parser',
  plugins: ['@typescript-eslint'],
  rules: {
    '@typescript-eslint/no-unused-vars': 'error',
    '@typescript-eslint/explicit-function-return-type': 'warn',
    'no-console': 'warn',
    'prefer-const': 'error'
  }
};
```

#### Prettier Configuration
```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false
}
```

#### TypeScript Configuration
```json
{
  "compilerOptions": {
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true
  }
}
```

### Test Coverage Requirements

#### Coverage Thresholds
```json
{
  "jest": {
    "coverageThreshold": {
      "global": {
        "branches": 80,
        "functions": 80,
        "lines": 80,
        "statements": 80
      }
    }
  }
}
```

## 🚨 Monitoring and Alerting

### Build Monitoring

#### Slack Integration
```yaml
# Add to workflow steps
- name: Notify Slack on failure
  if: failure()
  uses: 8398a7/action-slack@v3
  with:
    status: failure
    channel: '#dev-alerts'
    webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

#### Email Notifications
```yaml
# Add to workflow
- name: Send email on release
  if: success()
  uses: dawidd6/action-send-mail@v3
  with:
    server_address: smtp.gmail.com
    server_port: 465
    username: ${{ secrets.EMAIL_USERNAME }}
    password: ${{ secrets.EMAIL_PASSWORD }}
    subject: "Best-Locator Release ${{ github.ref }}"
    body: "New version of Best-Locator has been released!"
    to: maintainers@bestlocator.dev
```

### Performance Monitoring

#### Bundle Size Analysis
```yaml
- name: Analyze bundle size
  run: |
    npm run build
    npx bundlesize
    
- name: Comment bundle size
  uses: andresz1/size-limit-action@v1
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
```

## 🔧 Development Workflow Integration

### Pre-commit Hooks

#### Husky Configuration
```json
{
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged",
      "pre-push": "npm run test:quick",
      "commit-msg": "commitlint -E HUSKY_GIT_PARAMS"
    }
  }
}
```

#### Lint-staged Configuration
```json
{
  "lint-staged": {
    "*.{ts,js}": [
      "eslint --fix",
      "prettier --write",
      "git add"
    ],
    "*.md": [
      "prettier --write",
      "git add"
    ]
  }
}
```

### Commit Message Standards

#### Conventional Commits
```bash
# Format: type(scope): description
feat(ai): add support for new AI provider
fix(cli): resolve argument parsing issue
docs(wiki): update installation guide
test(e2e): add comprehensive selector tests
refactor(core): improve error handling
```

#### Commitlint Configuration
```javascript
// commitlint.config.js
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [2, 'always', [
      'feat', 'fix', 'docs', 'test', 'refactor', 
      'perf', 'build', 'ci', 'chore'
    ]]
  }
};
```

## 📊 Deployment Strategies

### NPM Publishing

#### Automated Publishing
```json
{
  "scripts": {
    "prepublishOnly": "npm run build && npm run test:all",
    "postpublish": "git push && git push --tags"
  }
}
```

#### Registry Configuration
```bash
# .npmrc
registry=https://registry.npmjs.org/
//registry.npmjs.org/:_authToken=${NPM_TOKEN}
```

### Docker Integration

#### Dockerfile for Testing
```dockerfile
FROM node:20-alpine

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

# Install Playwright browsers
RUN npx playwright install

CMD ["npm", "test"]
```

#### Docker Compose for Development
```yaml
# docker-compose.yml
version: '3.8'
services:
  best-locator:
    build: .
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
    ports:
      - "3000:3000"
```

## 📈 Metrics and Analytics

### Build Analytics

```yaml
- name: Track build metrics
  run: |
    echo "Build time: $(date)" >> build-metrics.log
    echo "Build size: $(du -sh dist/)" >> build-metrics.log
    echo "Test count: $(npm test -- --reporter=json | jq '.stats.tests')" >> build-metrics.log
```

### Performance Benchmarks

```yaml
- name: Run performance benchmarks
  run: |
    npm run benchmark
    npm run benchmark:compare-to-main
```

## 🔄 Future CI/CD Enhancements

### Planned Improvements

#### Advanced Testing
- **Visual Regression Testing** - Screenshot comparison for UI changes
- **Performance Testing** - Automated performance benchmarks
- **Load Testing** - Stress testing for AI provider integration
- **Cross-browser Testing** - BrowserStack integration

#### Enhanced Automation
- **Automatic Dependency Updates** - Dependabot configuration
- **Semantic Release** - Automated version bumping and changelog generation
- **Feature Branch Deployment** - Preview deployments for PRs
- **Rollback Automation** - Automatic rollback on critical failures

#### Enterprise Features
- **Private Registry Support** - Internal npm registry publishing
- **Compliance Scanning** - License and security compliance checks
- **Audit Logging** - Comprehensive deployment audit trails
- **Multi-environment Deployment** - Staging and production pipelines

---

**Want to learn basic usage?** Check out the **Basic-Usage** page for essential commands and exam