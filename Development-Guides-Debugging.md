# Development Guides: Debugging

## Debugging Overview

Debugging Rails FactoryBot Jump involves multiple layers: VSCode extension debugging, TypeScript source debugging, and runtime behavior analysis. This guide covers comprehensive debugging strategies for effective development.

## VSCode Extension Debugging

### 1. Extension Development Host Debugging

**Launch Debug Session**:

```bash
# In the project directory
code .
# Press F5 or Run > Start Debugging
```

**Debug Configuration** (`.vscode/launch.json`):

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Extension",
      "type": "extensionHost",
      "request": "launch",
      "runtimeExecutable": "${execPath}",
      "args": ["--extensionDevelopmentPath=${workspaceFolder}"],
      "outFiles": ["${workspaceFolder}/out/**/*.js"],
      "preLaunchTask": "${workspaceFolder}/npm: compile"
    }
  ]
}
```

**Debug Workflow**:

1. Set breakpoints in TypeScript source files
2. Launch Extension Development Host (`F5`)
3. Open Ruby files in the development host to trigger extension
4. Use debugging controls (step in/out/over, inspect variables)

### 2. Breakpoint Strategies

**Strategic Breakpoint Placement**:

```typescript
// src/extension.ts - Extension activation
export function activate(context: vscode.ExtensionContext) {
  console.log('Extension activating...') // Debug log
  const provider = new FactoryLinkProvider()
  // Breakpoint here to debug activation
}

// src/providers/factoryLinkProvider.ts - Core functionality
provideDocumentLinks(document: vscode.TextDocument): vscode.DocumentLink[] {
  // Breakpoint here to debug link generation
  console.log('Providing links for:', document.uri.path)

  if (!this.isInitialized) {
    // Breakpoint to debug initialization issues
    await this.initializeFactoryFiles()
  }
}
```

**Conditional Breakpoints**:

```typescript
// Break only for specific files
// Condition: document.uri.path.includes('user_spec.rb')

// Break only when cache is empty
// Condition: this.factoryCache.size === 0

// Break for specific factory names
// Condition: factoryName === 'user'
```

## Console Debugging

### 1. Strategic Console Logging

**Extension Lifecycle Logging**:

```typescript
// src/extension.ts
export function activate(context: vscode.ExtensionContext) {
  console.log("🚀 Rails FactoryBot Jump: Extension activated");

  const provider = new FactoryLinkProvider();
  context.subscriptions.push(
    vscode.languages.registerDocumentLinkProvider(
      { scheme: "file", language: "ruby" },
      provider
    )
  );
  console.log("📝 Document link provider registered");

  // File watcher logging
  const watcher = vscode.workspace.createFileSystemWatcher(
    "**/factories/**/*.rb"
  );
  watcher.onDidChange(async (uri) => {
    console.log("📁 Factory file changed:", uri.path);
    await provider.initializeFactoryFiles();
  });
}
```

**Cache Management Logging**:

```typescript
// src/providers/factoryLinkProvider.ts
private async cacheFactoryDefinitions() {
  console.log('🔄 Building factory cache...')
  console.log('📊 Factory files found:', this.factoryFiles.length)

  for (const factoryFile of this.factoryFiles) {
    console.log('📖 Processing:', factoryFile.path)
    const document = await vscode.workspace.openTextDocument(factoryFile)
    const content = document.getText()

    const factoryMatches = content.matchAll(this.factoryPattern)
    for (const match of factoryMatches) {
      console.log('🏭 Found factory:', match[1], 'at line', lineNumber)
    }
  }

  console.log('✅ Factory cache built:', this.factoryCache.size, 'entries')
}
```

**Link Generation Logging**:

```typescript
provideDocumentLinks(document: vscode.TextDocument): vscode.DocumentLink[] {
  console.log('🔗 Generating links for:', document.uri.path)

  const text = document.getText()
  const factoryCallMatches = text.matchAll(this.factoryCallPattern)
  const links: vscode.DocumentLink[] = []

  for (const match of factoryCallMatches) {
    console.log('🎯 Found factory call:', match[0])
    const factoryName = match[2]?.replace(':', '')

    if (this.factoryCache.has(factoryName)) {
      console.log('✅ Cache hit for factory:', factoryName)
      links.push(this.createDocumentLink(match, factoryName))
    } else {
      console.log('❌ Cache miss for factory:', factoryName)
    }
  }

  console.log('📋 Generated', links.length, 'links')
  return links
}
```

### 2. VSCode Developer Tools

**Access Developer Tools**:

1. In Extension Development Host: `Help > Toggle Developer Tools`
2. Go to Console tab for logs
3. Use Network tab for file operations
4. Sources tab for source maps debugging

**Console Commands**:

```javascript
// In Developer Tools Console
// Inspect extension instance
vscode.extensions.getExtension("hir4ken.rails-factorybot-jump");

// Get workspace configuration
vscode.workspace.getConfiguration("rails-factorybot-jump");

// List open documents
vscode.workspace.textDocuments.map((d) => d.uri.path);
```

## Debugging Specific Components

### 1. Factory Detection Issues

**Regex Testing**:

```typescript
// Test regex patterns in isolation
const testFactory = "user = create(:user, :admin)";
const factoryCallPattern =
  /(?:create|build)\s*(?:\(\s*)?((:[a-zA-Z0-9_]+)(?:\s*,\s*(:[a-zA-Z0-9_]+))*)/g;

console.log("Testing factory detection:");
const matches = Array.from(testFactory.matchAll(factoryCallPattern));
matches.forEach((match, index) => {
  console.log(`Match ${index}:`, match);
  console.log("Full match:", match[0]);
  console.log("Factory group:", match[1]);
  console.log("Factory name:", match[2]);
});
```

**Pattern Debugging Helper**:

```typescript
class PatternDebugger {
  static testFactoryCall(text: string) {
    const patterns = [
      /create\s*\(\s*:([a-zA-Z0-9_]+)/g,
      /create\s+:([a-zA-Z0-9_]+)/g,
      /build\s*\(\s*:([a-zA-Z0-9_]+)/g,
      // Add more patterns to test
    ];

    patterns.forEach((pattern, index) => {
      console.log(`Pattern ${index}:`, pattern.source);
      const matches = Array.from(text.matchAll(pattern));
      console.log("Matches:", matches.length);
      matches.forEach((match) => console.log(" -", match[0]));
    });
  }
}

// Usage
PatternDebugger.testFactoryCall("user = create(:user)");
```

### 2. Cache Issues

**Cache State Inspection**:

```typescript
class CacheDebugger {
  static inspectCache(provider: FactoryLinkProvider) {
    console.log("=== Cache Debug Info ===");

    const factoryCache = provider.getFactoryCache();
    console.log("Factory cache size:", factoryCache.size);
    console.log("Factory entries:");
    factoryCache.forEach((definition, name) => {
      console.log(
        ` - ${name}: ${definition.uri.path}:${definition.lineNumber}`
      );
    });

    const traitCache = provider.getTraitCache();
    console.log("Trait cache size:", traitCache.size);
    console.log("Trait entries:");
    traitCache.forEach((definition, key) => {
      console.log(` - ${key}: ${definition.uri.path}:${definition.lineNumber}`);
    });
  }

  static validateCacheConsistency(provider: FactoryLinkProvider) {
    const factoryCache = provider.getFactoryCache();
    const traitCache = provider.getTraitCache();

    // Check for orphaned traits
    traitCache.forEach((definition, key) => {
      const [factoryName] = key.split(":");
      if (!factoryCache.has(factoryName)) {
        console.warn("🚨 Orphaned trait found:", key);
      }
    });

    // Check for duplicate factories
    const uriGroups = new Map();
    factoryCache.forEach((definition, name) => {
      const key = `${definition.uri.path}:${definition.lineNumber}`;
      if (!uriGroups.has(key)) {
        uriGroups.set(key, []);
      }
      uriGroups.get(key).push(name);
    });

    uriGroups.forEach((names, location) => {
      if (names.length > 1) {
        console.warn("🚨 Duplicate factories at", location, ":", names);
      }
    });
  }
}
```

### 3. File System Issues

**File Operation Debugging**:

```typescript
class FileSystemDebugger {
  static async debugFactoryFileDiscovery() {
    console.log("=== Factory File Discovery Debug ===");

    const config = vscode.workspace.getConfiguration("rails-factorybot-jump");
    const factoryPaths = config.get<string[]>("factoryPaths", [
      "spec/factories/**/*.rb",
    ]);

    console.log("Configured paths:", factoryPaths);

    for (const pattern of factoryPaths) {
      console.log(`Searching pattern: ${pattern}`);
      try {
        const files = await vscode.workspace.findFiles(pattern);
        console.log(`Found ${files.length} files:`);
        files.forEach((file) => console.log(` - ${file.path}`));
      } catch (error) {
        console.error("Error finding files:", error);
      }
    }
  }

  static async debugFileContent(uri: vscode.Uri) {
    console.log("=== File Content Debug ===");
    console.log("File:", uri.path);

    try {
      const document = await vscode.workspace.openTextDocument(uri);
      const content = document.getText();

      console.log("File size:", content.length, "characters");
      console.log("Line count:", document.lineCount);
      console.log("First 500 characters:");
      console.log(content.substring(0, 500));

      // Test pattern matching
      const factoryPattern = /factory\s+:([a-zA-Z0-9_]+)\b/g;
      const matches = Array.from(content.matchAll(factoryPattern));
      console.log("Factory matches found:", matches.length);
      matches.forEach((match) => {
        const lineNumber =
          content.substring(0, match.index).split("\n").length - 1;
        console.log(` - ${match[1]} at line ${lineNumber}`);
      });
    } catch (error) {
      console.error("Error reading file:", error);
    }
  }
}
```

## Performance Debugging

### 1. Timing Analysis

**Performance Measurement**:

```typescript
class PerformanceDebugger {
  private static timers = new Map<string, number>()

  static startTimer(name: string) {
    this.timers.set(name, Date.now())
    console.log(`⏱️ Timer started: ${name}`)
  }

  static endTimer(name: string) {
    const startTime = this.timers.get(name)
    if (startTime) {
      const duration = Date.now() - startTime
      console.log(`⏱️ Timer ${name}: ${duration}ms`)
      this.timers.delete(name)
      return duration
    }
    console.warn(`Timer ${name} not found`)
    return 0
  }

  static async measureAsync<T>(name: string, fn: () => Promise<T>): Promise<T> {
    this.startTimer(name)
    try {
      const result = await fn()
      this.endTimer(name)
      return result
    } catch (error) {
      this.endTimer(name)
      throw error
    }
  }
}

// Usage in provider
async initializeFactoryFiles() {
  await PerformanceDebugger.measureAsync('factoryInitialization', async () => {
    await PerformanceDebugger.measureAsync('fileDiscovery', () =>
      this.discoverFactoryFiles()
    )
    await PerformanceDebugger.measureAsync('cacheBuilding', () =>
      this.buildCaches()
    )
  })
}
```

### 2. Memory Usage Analysis

**Memory Monitoring**:

```typescript
class MemoryDebugger {
  static logMemoryUsage(label: string) {
    if (typeof process !== "undefined" && process.memoryUsage) {
      const usage = process.memoryUsage();
      console.log(`🧠 Memory ${label}:`, {
        rss: Math.round(usage.rss / 1024 / 1024) + "MB",
        heapTotal: Math.round(usage.heapTotal / 1024 / 1024) + "MB",
        heapUsed: Math.round(usage.heapUsed / 1024 / 1024) + "MB",
        external: Math.round(usage.external / 1024 / 1024) + "MB",
      });
    }
  }

  static measureCacheSize(provider: FactoryLinkProvider) {
    const factoryCache = provider.getFactoryCache();
    const traitCache = provider.getTraitCache();

    // Estimate memory usage
    let factorySize = 0;
    factoryCache.forEach((definition, name) => {
      factorySize += name.length * 2; // String chars are 2 bytes
      factorySize += definition.uri.path.length * 2;
      factorySize += 8; // lineNumber (number)
    });

    let traitSize = 0;
    traitCache.forEach((definition, key) => {
      traitSize += key.length * 2;
      traitSize += definition.uri.path.length * 2;
      traitSize += definition.factory.length * 2;
      traitSize += 8; // lineNumber
    });

    console.log("📊 Cache memory estimate:", {
      factories: Math.round(factorySize / 1024) + "KB",
      traits: Math.round(traitSize / 1024) + "KB",
      total: Math.round((factorySize + traitSize) / 1024) + "KB",
    });
  }
}
```

## Error Debugging

### 1. Error Tracking

**Comprehensive Error Logging**:

```typescript
class ErrorDebugger {
  static logError(context: string, error: any, additionalInfo?: any) {
    console.error(`❌ Error in ${context}:`)
    console.error('Message:', error.message)
    console.error('Stack:', error.stack)

    if (additionalInfo) {
      console.error('Additional info:', additionalInfo)
    }

    // Log error to extension output channel if available
    if (typeof vscode !== 'undefined') {
      const outputChannel = vscode.window.createOutputChannel('Rails FactoryBot Jump')
      outputChannel.appendLine(`Error in ${context}: ${error.message}`)
      outputChannel.appendLine(error.stack)
    }
  }

  static wrapAsync<T>(context: string, fn: () => Promise<T>): Promise<T> {
    return fn().catch(error => {
      this.logError(context, error)
      throw error
    })
  }

  static wrapSync<T>(context: string, fn: () => T): T {
    try {
      return fn()
    } catch (error) {
      this.logError(context, error)
      throw error
    }
  }
}

// Usage
async initializeFactoryFiles() {
  return ErrorDebugger.wrapAsync('factory initialization', async () => {
    // Implementation
  })
}
```

### 2. Graceful Error Recovery

**Error Recovery Strategies**:

```typescript
class ErrorRecovery {
  static async safeFileOperation<T>(
    operation: () => Promise<T>,
    fallback: T,
    context: string
  ): Promise<T> {
    try {
      return await operation();
    } catch (error) {
      console.warn(`⚠️ ${context} failed, using fallback:`, error.message);
      return fallback;
    }
  }

  static async retryOperation<T>(
    operation: () => Promise<T>,
    maxAttempts: number = 3,
    delay: number = 1000
  ): Promise<T> {
    for (let attempt = 1; attempt <= maxAttempts; attempt++) {
      try {
        return await operation();
      } catch (error) {
        console.warn(
          `Attempt ${attempt}/${maxAttempts} failed:`,
          error.message
        );

        if (attempt === maxAttempts) {
          throw error;
        }

        if (delay > 0) {
          await new Promise((resolve) => setTimeout(resolve, delay));
        }
      }
    }

    throw new Error("All retry attempts failed");
  }
}
```

## Testing Debug Support

### 1. Test-Specific Debugging

**Debug Test Execution**:

```typescript
// In test files
suite("Debug Test Suite", () => {
  let debugMode = process.env.DEBUG_TESTS === "true";

  test("debug factory detection", () => {
    if (debugMode) {
      console.log("🔍 Debug mode: Testing factory detection");
    }

    const provider = new FactoryLinkProvider();
    const mockDocument = createMockDocument("user = create(:user)");

    if (debugMode) {
      console.log("Document content:", mockDocument.getText());
    }

    const links = provider.provideDocumentLinks(mockDocument);

    if (debugMode) {
      console.log("Generated links:", links.length);
      links.forEach((link) => console.log(" -", link.target?.toString()));
    }

    assert.strictEqual(links.length, 1);
  });
});
```

**Run Tests in Debug Mode**:

```bash
# Enable debug logging for tests
DEBUG_TESTS=true npm test

# Run specific test with debugging
DEBUG_TESTS=true npm test -- --grep "factory detection"
```

## Common Debugging Scenarios

### 1. Extension Not Activating

**Debug Checklist**:

```typescript
// Check activation events
console.log(
  "Activation events:",
  vscode.extensions.getExtension("hir4ken.rails-factorybot-jump")?.packageJSON
    .activationEvents
);

// Check if Ruby file triggers activation
vscode.workspace.onDidOpenTextDocument((doc) => {
  console.log("Document opened:", doc.languageId, doc.uri.path);
});
```

### 2. Links Not Appearing

**Debug Steps**:

```typescript
// Check provider registration
console.log('Provider registered for languages:',
  vscode.languages.getDocumentLinkProviders().length)

// Check document language
provideDocumentLinks(document: vscode.TextDocument) {
  console.log('Document language:', document.languageId)
  console.log('Document scheme:', document.uri.scheme)
  // ... rest of implementation
}
```

### 3. Factory Files Not Found

**Debug File Discovery**:

```typescript
// Test configuration
const config = vscode.workspace.getConfiguration("rails-factorybot-jump");
console.log("Factory paths config:", config.get("factoryPaths"));

// Test file patterns
for (const pattern of factoryPaths) {
  console.log(`Testing pattern: ${pattern}`);
  const files = await vscode.workspace.findFiles(pattern);
  console.log(`Found: ${files.length} files`);
}
```

This comprehensive debugging guide provides the tools and techniques needed to effectively troubleshoot and resolve issues during Rails FactoryBot Jump development.
