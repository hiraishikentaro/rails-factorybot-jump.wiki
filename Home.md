# Rails FactoryBot Jump

**🔗 Language Switcher**: [English](#rails-factorybot-jump) | [日本語](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Home)

## Technical Overview

Rails FactoryBot Jump is a VSCode extension that provides intelligent navigation from Rails test files to FactoryBot factory and trait definitions. The extension detects factory calls in test files and creates clickable links that jump directly to the corresponding factory or trait definition.

**Core Technology**: TypeScript-based VSCode extension with real-time file watching and intelligent caching.

## Key Features

- **Smart Detection**: Automatically detects FactoryBot factory calls (`create(:user)`, `build(:post)`, etc.)
- **Trait Support**: Navigate to specific traits within factory definitions
- **Real-time Updates**: Automatic cache refresh when factory files change
- **Configurable Paths**: Support for custom factory directory structures
- **Cross-platform**: Works on Windows, macOS, and Linux

## Quick Navigation

### 🚀 Getting Started

- [Development Setup](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Getting-Started-Development-Setup) - Set up development environment
- [Quick Start](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Getting-Started-Quick-Start) - Get running in 5 minutes
- [Architecture Overview](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Getting-Started-Architecture-Overview) - High-level system design
- [Core Concepts](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Getting-Started-Core-Concepts) - Essential concepts

### 🏗️ Architecture

- [Technology Stack](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Architecture-Technology-Stack) - Languages, frameworks, and tools
- [System Design](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Architecture-System-Design) - Overall architecture patterns
- [Module Structure](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Architecture-Module-Structure) - Code organization
- [Data Flow](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Architecture-Data-Flow) - How data moves through the system

### 🧪 Testing

- [Testing Strategy](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Testing-Testing-Strategy) - Overall testing approach
- [Unit Testing](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Testing-Unit-Testing) - Writing and running unit tests

### 📚 Development Guides

- [Local Development](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Development-Guides-Local-Development) - Running locally
- [Debugging](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Development-Guides-Debugging) - Debugging techniques
- [Code Styles](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Development-Guides-Code-Styles) - Coding conventions

### 🚀 Deployment

- [Build Process](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Deployment-Build-Process) - How to build the project
- [Configuration](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Deployment-Configuration) - Environment configuration

## Technical Documentation

### API References

- [VSCode Extension API](https://code.visualstudio.com/api) - Official VSCode extension documentation
- [FactoryBot Documentation](https://github.com/thoughtbot/factory_bot) - Official FactoryBot documentation

### Key Developer Resources

- **Repository**: [rails-factorybot-jump](https://github.com/hiraishikentaro/rails-factorybot-jump)
- **CI/CD**: [GitHub Actions](https://github.com/hiraishikentaro/rails-factorybot-jump/actions)
- **Package Registry**: [VSCode Marketplace](https://marketplace.visualstudio.com/items?itemName=hir4ken.rails-factorybot-jump)
- **Issues**: [GitHub Issues](https://github.com/hiraishikentaro/rails-factorybot-jump/issues)

## Current Version

**Version**: 1.3.0

**Languages**: TypeScript

**License**: MIT
