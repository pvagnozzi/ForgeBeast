# 🤝 Contributing to ForgeBeast

Thank you for your interest in contributing to ForgeBeast! This document provides guidelines and instructions for contributing to the project.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Testing Requirements](#testing-requirements)
- [Documentation](#documentation)
- [Community](#community)

## 📜 Code of Conduct

This project adheres to the Contributor Covenant [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have:

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) or later
- [Python 3.11+](https://www.python.org/downloads/) (for Python plugins)
- [PowerShell 7+](https://github.com/PowerShell/PowerShell)
- [Git](https://git-scm.com/)
- [Visual Studio 2022](https://visualstudio.microsoft.com/) or [VS Code](https://code.visualstudio.com/) with C# DevKit

### Fork and Clone

1. **Fork the repository** on GitHub
2. **Clone your fork**:

```powershell
git clone https://github.com/YOUR_USERNAME/ForgeBeast.git
cd ForgeBeast
```

3. **Add upstream remote**:

```powershell
git remote add upstream https://github.com/pvagnozzi/ForgeBeast.git
```

4. **Create a feature branch**:

```powershell
git checkout -b feature/your-feature-name
```

### Build and Test

1. **Restore dependencies**:

```powershell
dotnet restore
```

2. **Build the solution**:

```powershell
dotnet build
```

3. **Run all tests**:

```powershell
dotnet test
```

4. **Verify code quality**:

```powershell
# Format code
dotnet format

# Run static analysis
dotnet build /p:RunAnalyzers=true /p:TreatWarningsAsErrors=true
```

## 🔄 Development Workflow

### Branch Strategy

We use a **Git Flow** branching model with protected branches:

- **`main`**: Production-ready code (protected, PR only)
- **`dev`**: Integration branch for features (protected, PR only)
- **`feature/*`**: New features
- **`bugfix/*`**: Bug fixes
- **`hotfix/*`**: Urgent production fixes
- **`release/*`**: Release preparation

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `build`: Build system changes
- `ci`: CI/CD changes
- `chore`: Maintenance tasks

**Examples:**

```
feat(plugin-sdk): add secure storage interface

Implement ISecureStorage interface for plugin settings encryption.
Includes AES-256 encryption and per-plugin isolation.

Closes #42
```

```
fix(cli): handle null reference in command parser

Add null checks before accessing command arguments.
Prevents NullReferenceException when parsing incomplete commands.

Fixes #128
```

### Keep Your Fork Updated

Regularly sync with upstream:

```powershell
git fetch upstream
git checkout dev
git merge upstream/dev
git push origin dev
```

## 🔀 Pull Request Process

### Before Submitting

1. **Ensure your code builds** without errors or warnings
2. **Run all tests** and ensure they pass
3. **Add new tests** for new functionality (minimum 80% coverage)
4. **Update documentation** if you've changed APIs or behavior
5. **Format your code** with `dotnet format`
6. **Run static analysis** and fix all issues
7. **Verify SonarCloud** quality gate would pass locally

### Submitting a PR

1. **Push your branch** to your fork:

```powershell
git push origin feature/your-feature-name
```

2. **Create a Pull Request** on GitHub from your fork to `upstream/dev`

3. **Fill out the PR template** completely:
   - **Description**: What does this PR do?
   - **Motivation**: Why is this change needed?
   - **Testing**: How was this tested?
   - **Screenshots**: If UI changes, include screenshots
   - **Breaking Changes**: List any breaking changes
   - **Related Issues**: Link related issues (e.g., "Closes #42")

4. **Wait for CI checks** to complete:
   - ✅ Build successful
   - ✅ All tests pass
   - ✅ Code coverage ≥ 80%
   - ✅ SonarCloud quality gate passed
   - ✅ No security vulnerabilities

5. **Address review feedback** promptly

6. **Squash commits** if requested before merge

### PR Review Process

- **Minimum 1 approval** required from a maintainer
- **All CI checks** must pass
- **All conversations** must be resolved
- **No merge conflicts** with target branch

### After Merge

- **Delete your feature branch** (both local and remote)
- **Sync your fork** with upstream
- **Celebrate!** 🎉

## 📝 Coding Standards

### General Principles

- **Follow SOLID principles**
- **Keep methods short** (max 20-30 lines)
- **Use meaningful names** (self-documenting code)
- **Write testable code**
- **Avoid premature optimization**
- **Document complex logic**

### C# Conventions

Follow [Microsoft C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) and the project's `.editorconfig`:

- **Naming**:
  - `PascalCase` for public members, classes, methods
  - `camelCase` for local variables, parameters
  - `_camelCase` for private fields
  - `IPascalCase` for interfaces
  - `Async` suffix for async methods

- **File Headers**: All files must include the standard header:

```csharp
#region __HEADER__
// ============================================================================
// Project: ForgeBeast
// File: ClassName.cs
// Description: Brief description
// Author: Your Name
// Created: Date
// Last Modified: Date
//
// Copyright (c) 2025 Piergiorgio Vagnozzi. All rights reserved.
// Licensed under the MIT License.
// ============================================================================
#endregion __HEADER__
```

- **XML Documentation**: All public APIs must have XML documentation:

```csharp
/// <summary>
/// Processes telemetry data from IoT devices.
/// </summary>
/// <param name="deviceId">The unique device identifier.</param>
/// <param name="data">The telemetry data payload.</param>
/// <returns>A task representing the asynchronous operation.</returns>
/// <exception cref="ArgumentNullException">Thrown when deviceId or data is null.</exception>
public async Task ProcessTelemetryAsync(string deviceId, TelemetryData data)
{
    // Implementation
}
```

- **Code Organization**: Use regions consistently:

```csharp
#region Fields
// Private fields
#endregion Fields

#region Constructors
// Constructors
#endregion Constructors

#region Public Methods
// Public methods
#endregion Public Methods

#region Private Methods
// Private methods
#endregion Private Methods
```

## 🧪 Testing Requirements

### Test Coverage

- **Minimum 80% code coverage** for all new code
- **All critical paths** must be tested
- **Edge cases and error scenarios** must be covered

### Test Types

Every project must have three types of tests:

1. **Unit Tests** (`*.Tests.Unit`)
   - Test isolated components
   - Mock external dependencies
   - Fast execution (< 100ms per test)
   - Location: `test/{area}/{project}.Tests.Unit/`

2. **Integration Tests** (`*.Tests.Integration`)
   - Test component interactions
   - Use real dependencies where appropriate
   - Medium execution time
   - Location: `test/{area}/{project}.Tests.Integration/`

3. **End-to-End Tests** (`*.Tests.E2E`)
   - Test complete workflows
   - Use real infrastructure
   - Slower execution
   - Location: `test/{area}/{project}.Tests.E2E/`

### Test Naming Convention

```csharp
[Fact]
public async Task MethodName_Scenario_ExpectedResult()
{
    // Arrange
    var service = new MyService();

    // Act
    var result = await service.ProcessAsync();

    // Assert
    Assert.NotNull(result);
}
```

### Running Tests Locally

```powershell
# All tests
dotnet test

# Unit tests only
dotnet test --filter "FullyQualifiedName~Tests.Unit"

# Integration tests
dotnet test --filter "FullyQualifiedName~Tests.Integration"

# E2E tests
dotnet test --filter "FullyQualifiedName~Tests.E2E"

# With coverage
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=opencover

# Generate HTML coverage report
reportgenerator -reports:**/coverage.opencover.xml -targetdir:TestResults/coverage
```

## 📚 Documentation

### Code Documentation

- **XML comments** for all public APIs
- **Inline comments** for complex logic (explain WHY, not WHAT)
- **README.md** in plugin directories
- **Architecture Decision Records (ADRs)** for significant decisions

### User Documentation

When adding new features:

1. Update relevant **README.md** sections
2. Add **examples** to documentation
3. Update **Wiki** if applicable
4. Add **tutorials** for complex features

## 👥 Community

### Getting Help

- **💬 Discussions**: [GitHub Discussions](https://github.com/piergiorgio-vagnozzi/ForgeBeast/discussions)
- **💡 Questions**: Use Q&A category in Discussions
- **🐛 Bugs**: [Report an issue](https://github.com/piergiorgio-vagnozzi/ForgeBeast/issues)

### Ways to Contribute

Not just code! You can contribute by:

- 🐛 **Reporting bugs** with detailed reproduction steps
- 💡 **Suggesting features** with clear use cases
- 📝 **Improving documentation** (typos, clarity, examples)
- 🧪 **Writing tests** to improve coverage
- 🔍 **Reviewing PRs** and providing feedback
- 🎨 **Improving UI/UX** with design suggestions
- 🌍 **Translating** to other languages
- 📖 **Creating tutorials** or blog posts
- 💬 **Helping others** in Discussions

### Recognition

Contributors will be recognized in:
- **README.md** acknowledgments section
- **Release notes** for significant contributions
- **Contributors** page on GitHub

## ❓ Questions?

If you have questions not covered here:

1. Check the [Wiki](https://github.com/pvagnozzi/ForgeBeast/wiki)
2. Search [existing issues](https://github.com/pvagnozzi/ForgeBeast/issues)
3. Ask in [Discussions](https://github.com/pvagnozzi/ForgeBeast/discussions)
4. Review the [project documentation](https://github.com/ppvagnozzi/ForgeBeast)

---

**Thank you for contributing to ForgeBeast! 🙏**

**Made with ❤️ by the ForgeBeast community**
