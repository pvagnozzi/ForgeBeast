# 🤖 Copilot Instructions - ForgeBeast Project

## 🎯 Project Overview

**Suite of Scaffolding Libraroes** built with **C# .NET 10**.

**Author**: Piergiorgio Vagnozzi | **License**: MIT | **Year**: 2025

### Core Architecture

- **Secure Storage**: Encrypted configuration per plugin (AES-256)
- **Localization**: Full i18n support via resource files

### Technology Stack

- **Backend**: C# .NET 10, Minimal APIs, MEF or custom plugin loader
- **Frontend**: Blazor (web), MAUI (desktop), System.CommandLine + Spectre.Console (CLI)
- **Scripting**: PowerShell Core 7+ (cross-platform)

---

## 📂 Project Structure

```
ForgeBeast/
├── src/
│   ├── shared/                                 # Global shared code
│   │   ├── ForgeBeast.Shared.Core/             # Core abstractions
│   │   ├── ForgeBeast.Shared.Plugin/           # Plugin SDK
│   │   ├── ForgeBeast.Shared.Storage/          # Secure storage interfaces
│   │   ├── ForgeBeast.Shared.Localization/     # i18n framework
│   │   └── ForgeBeast.Shared.Components/       # Reusable components
│   ├── backend/
│   │   ├── shared/
│   │   │   ├── ForgeBeast.Backend.PluginHost/  # Plugin hosting
│   │   │   └── ForgeBeast.Backend.SecureStore/ # Encrypted storage
│   │   └── ForgeBeast.Backend.Api/             # Minimal API
│   └── frontend/
│       ├── shared/
│       │   ├── ForgeBeast.UI.Components/       # UI components
│       │   └── ForgeBeast.UI.PluginHost/       # UI plugin hosting
│       ├── gui/
│       │   ├── ForgeBeast.GUI.Blazor/
│       │   └── ForgeBeast.GUI.MAUI/
│       └── cli/
│           └── ForgeBeast.CLI/                 # CLI app
└── test/                                       # Mirror source structure
    ├── {project}.Tests.Unit/                   # Unit tests (xUnit)
    ├── {project}.Tests.Integration/            # Integration tests
    └── {project}.Tests.E2E/                    # End-to-end tests
```

### Naming Conventions

- **Source**: `ForgeBeast.{Area}.{Component}`
- **Tests**: `ForgeBeast.{Area}.{Component}.Tests.{Type}`
- **Test Class**: `{ClassName}Tests`
- **Test Method**: `{MethodName}_{Scenario}_{ExpectedResult}`

---

## 💻 Code Standards

### File Headers

**C# Files (.cs)** - Use `#region __HEADER__`:

```csharp
#region __HEADER__
// ============================================================================
// Project: ForgeBeast
// File: ClassName.cs
// Description: Brief file purpose
// Author: Piergiorgio Vagnozzi
// Created: [Date]
//
// Copyright (c) 2025 Piergiorgio Vagnozzi. All rights reserved.
// Licensed under the MIT License.
// ============================================================================
#endregion __HEADER__
```

**PowerShell (.ps1)**:

```powershell
#region __HEADER__
# ============================================================================
# Project: ForgeBeast
# File: script-name.ps1
# Description: Script purpose
# Author: Piergiorgio Vagnozzi
# Created: [Date]
#
# Copyright (c) 2025 Piergiorgio Vagnozzi. All rights reserved.
# Licensed under the MIT License.
# ============================================================================
#endregion __HEADER__

#Requires -Version 7.0
```

### XML Documentation

Every code element MUST have XML documentation:

```csharp
/// <summary>
/// Processes data and returns result.
/// </summary>
/// <param name="input">Input data to process.</param>
/// <returns>Processed result.</returns>
/// <exception cref="ArgumentNullException">Thrown when input is null.</exception>
public async Task<Result> ProcessAsync(Data input)
{
    // Implementation
}
```

### Code Organization

```csharp
#region __HEADER__
// ... header ...
#endregion __HEADER__

#region Usings
using System;
using System.Threading.Tasks;
#endregion Usings

namespace ForgeBeast.Services;

#region Class Documentation
/// <summary>
/// Service description.
/// </summary>
#endregion Class Documentation

public class MyService
{
    #region Fields
    private readonly ILogger<MyService> _logger;
    #endregion Fields

    #region Constructors
    public MyService(ILogger<MyService> logger)
    {
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }
    #endregion Constructors

    #region Public Methods
    public async Task DoWorkAsync() { }
    #endregion Public Methods

    #region Private Methods
    private void ValidateInput() { }
    #endregion Private Methods
}
```

---

## 🔌 Plugin Development

### Plugin Interface

```csharp
public interface IPlugin
{
    string Id { get; }
    string Name { get; }
    string Description { get; }
    Version Version { get; }

    Task InitializeAsync(IPluginContext context);
    void RegisterCommands(ICommandRegistry registry);  // CLI
    void RegisterComponents(IComponentRegistry registry);  // GUI
}
```
### Secure Storage

```csharp
// Plugin settings - encrypted at rest
var storage = context.SecureStorage;
var settings = await storage.GetAsync<MyPluginSettings>();
await storage.SetAsync(settings);
```

---

## 🔒 Security & Best Practices

### Security Requirements

- ✅ Always validate input (`ArgumentNullException`, `ArgumentException`)
- ✅ Use parameterized queries (prevent SQL injection)
- ✅ Use HTTPS for external communications
- ✅ Sanitize outputs (prevent XSS)
- ✅ Use .NET cryptography APIs (never roll your own)
- ✅ Never expose internal details in errors
- ✅ Plugin isolation (no cross-plugin data access)
- ✅ Validate plugin permissions before execution

### .NET Best Practices

- ✅ Use `async/await` for I/O operations
- ✅ Implement `IDisposable` for unmanaged resources
- ✅ Use dependency injection
- ✅ Follow SOLID principles
- ✅ Enable nullable reference types (`#nullable enable`)
- ✅ Use `CancellationToken` for cancellable operations
- ✅ Naming: PascalCase (public), camelCase (private)
- ✅ Use record types for immutable data
- ✅ Implement comprehensive logging (`ILogger`)

### Code Quality

- ✅ No magic numbers (use named constants)
- ✅ Single Responsibility Principle
- ✅ Keep methods short (max 20-30 lines)
- ✅ Use meaningful, self-documenting names
- ✅ Avoid deep nesting (max 3-4 levels)
- ✅ Handle all edge cases
- ✅ Write testable code

---

## 🧪 Testing Standards

### Test Framework

- **Framework**: xUnit
- **Mocking**: Moq or NSubstitute
- **Assertions**: FluentAssertions
- **Coverage**: Coverlet (minimum 80%)
- **Integration**: WebApplicationFactory
- **E2E**: Testcontainers

### Test Organization

**Unit Tests** - Mock all dependencies:

```csharp
public class ServiceTests
{
    private readonly Mock<IRepository> _mockRepo;
    private readonly Service _sut;  // System Under Test

    public ServiceTests()
    {
        _mockRepo = new Mock<IRepository>();
        _sut = new Service(_mockRepo.Object);
    }

    [Fact]
    public async Task Process_WithValidInput_ReturnsSuccess()
    {
        // Arrange
        var input = new Data { Id = "test" };
        _mockRepo.Setup(r => r.SaveAsync(input)).ReturnsAsync(true);

        // Act
        var result = await _sut.ProcessAsync(input);

        // Assert
        result.Should().BeTrue();
        _mockRepo.Verify(r => r.SaveAsync(input), Times.Once);
    }
}
```

### Test Execution

```powershell
# Unit tests
dotnet test --filter "FullyQualifiedName~Tests.Unit"

# Integration tests
dotnet test --filter "FullyQualifiedName~Tests.Integration"

# E2E tests
dotnet test --filter "FullyQualifiedName~Tests.E2E"

# With coverage
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=opencover
```

---

## 🤖 PowerShell Scripts

### Script Standards

1. **PowerShell Core 7+** - Cross-platform compatibility
2. **Idempotency** - Safe to run multiple times
3. **Documentation** - Full comment-based help
4. **User Experience** - Emojis (✅❌ℹ️⚠️), colors, progress
5. **Error Handling** - `$ErrorActionPreference = 'Stop'`, try-catch
6. **Security** - No hardcoded secrets, validate input

### Script Template

```powershell
#region __HEADER__
# ============================================================================
# Project: ForgeBeast
# File: script-name.ps1
# Description: What this script does
# Author: Piergiorgio Vagnozzi
# Created: [Date]
#
# Copyright (c) 2025 Piergiorgio Vagnozzi. All rights reserved.
# Licensed under the MIT License.
# ============================================================================
#endregion __HEADER__

#Requires -Version 7.0

<#
.SYNOPSIS
    Brief description

.DESCRIPTION
    Detailed description

.PARAMETER Name
    Parameter description

.EXAMPLE
    .\script-name.ps1 -Name "value"
#>

[CmdletBinding(SupportsShouldProcess)]
param(
    [Parameter(Mandatory)]
    [string]$Name
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

function Write-Info { param([string]$M) Write-Host "ℹ️  $M" -ForegroundColor Cyan }
function Write-Success { param([string]$M) Write-Host "✅ $M" -ForegroundColor Green }

try {
    Write-Info "Starting operation..."

    if ($PSCmdlet.ShouldProcess("Target", "Operation")) {
        # Do work
        Write-Success "Completed"
    }

    exit 0
}
catch {
    Write-Host "❌ Failed: $_" -ForegroundColor Red
    exit 1
}
```

---

## 🔄 Code Review Checklist

### General

- [ ] Documentation in English
- [ ] XML documentation complete
- [ ] File header present with MIT license
- [ ] Author: Piergiorgio Vagnozzi
- [ ] Copyright year: 2025
- [ ] Security best practices followed
- [ ] No hardcoded secrets

### C# Specific

- [ ] Async methods end with `Async`
- [ ] Proper exception handling
- [ ] `CancellationToken` for cancellable operations
- [ ] `IDisposable` where needed
- [ ] Unit tests included
- [ ] Logging implemented

### Architecture

- [ ] SOLID principles
- [ ] Dependency injection
- [ ] Plugin architecture guidelines
- [ ] Dual interface (CLI + GUI)

---

## 🚀 Getting Started

1. Read this guide
2. Follow standards and best practices
3. Write comprehensive documentation
4. Test thoroughly
5. Submit for review

**Remember**: Quality over quantity. Write maintainable, secure, well-documented code.

**License**: MIT | **Author**: Piergiorgio Vagnozzi © 2025
