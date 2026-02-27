---
description: "Use when writing, reviewing, or refactoring C# code. Covers Microsoft .NET coding conventions, naming, layout, patterns, and common pitfalls."
applyTo: "**/*.cs"
---

# C# Development Practices (Microsoft Conventions)

## Naming Conventions

| Element | Style | Example |
|---------|-------|---------|
| Classes, structs, enums, methods, properties, events, namespaces | PascalCase | `UserService`, `GetItems()` |
| Interfaces | `I` + PascalCase | `IRepository`, `IDisposable` |
| Type parameters | `T` + PascalCase | `TResult`, `TKey` |
| Local variables, parameters | camelCase | `userId`, `itemCount` |
| Private/internal fields | `_camelCase` | `_logger`, `_connectionString` |
| Constants | PascalCase | `MaxRetryCount` |
| Async methods | Suffix with `Async` | `GetUserAsync()` |

- **No** Hungarian notation (`strName`, `iCount`)
- **No** underscores in public identifiers
- Use meaningful names — avoid abbreviations except well-known ones (`Id`, `Url`, `Http`)

## Layout & Formatting

```csharp
// Allman-style braces (each on its own line)
if (condition)
{
    DoSomething();
}

// One class per file, filename matches class name
// Organize: usings → namespace → class → fields → constructors → properties → methods
```

- Use `var` when the type is apparent from the right side: `var users = new List<User>();`
- Use explicit types when clarity matters: `IReadOnlyList<User> users = GetUsers();`
- Prefer expression-bodied members for single-line logic: `public string Name => _name;`

## Modern C# Features (Prefer These)

```csharp
// Pattern matching (over type checks + casts)
if (obj is string text && text.Length > 0) { }

// Switch expressions (over switch statements for value mapping)
var label = status switch
{
    Status.Active => "Active",
    Status.Inactive => "Inactive",
    _ => "Unknown"
};

// Null-conditional + null-coalescing
var name = user?.Profile?.DisplayName ?? "Anonymous";

// Collection expressions (C# 12+)
List<int> numbers = [1, 2, 3];

// Primary constructors (C# 12+)
public class UserService(ILogger<UserService> logger, IUserRepository repo);

// Raw string literals (C# 11+)
var json = """
    {
        "name": "value"
    }
    """;

// Records for immutable data
public record UserDto(string Name, string Email);
```

## Async/Await

- Always use `async`/`await` — never `.Result` or `.Wait()` (deadlock risk)
- Return `Task` / `Task<T>` / `ValueTask<T>`, not `void` (except event handlers)
- Use `CancellationToken` in all async APIs
- Prefer `await foreach` for async streams

```csharp
public async Task<User> GetUserAsync(int id, CancellationToken ct = default)
{
    return await _repository.FindAsync(id, ct);
}
```

## Dependency Injection

- Depend on abstractions (`IService`) not implementations
- Register services in `Program.cs` or extension methods
- Use constructor injection — avoid service locator pattern
- Prefer `IOptions<T>` for configuration

```csharp
// Registration
builder.Services.AddScoped<IUserService, UserService>();

// Injection
public class UserController(IUserService userService) : ControllerBase
{
}
```

## Error Handling

- Catch specific exceptions, never bare `catch { }`
- Use `when` filter for conditional catches: `catch (HttpRequestException ex) when (ex.StatusCode == 404)`
- Throw with `throw;` to preserve stack trace — never `throw ex;`
- Use guard clauses with `ArgumentNullException.ThrowIfNull(param)`

## LINQ

- Prefer method syntax for single operations: `items.Where(x => x.IsActive)`
- Prefer query syntax for complex joins/groupings
- Avoid multiple enumeration — materialize with `.ToList()` / `.ToArray()` when needed
- Use `Any()` over `Count() > 0`

## Common Pitfalls

| Don't | Do |
|-------|----|
| `string.Format("Hello {0}", name)` | `$"Hello {name}"` |
| `x == null` for nullable value types | `x is null` |
| `async void` methods | `async Task` methods |
| Mutable public fields | Properties with `{ get; set; }` |
| `new HttpClient()` per request | `IHttpClientFactory` |
| Empty catch blocks | Log + rethrow or handle specifically |
| `DateTime.Now` | `DateTime.UtcNow` or `TimeProvider` |
