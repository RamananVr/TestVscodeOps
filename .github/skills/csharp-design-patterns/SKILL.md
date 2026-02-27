---
name: csharp-design-patterns
description: 'Use when designing, refactoring, or reviewing C# architecture. Applies SOLID and KISS principles to select the simplest correct design pattern. Prevents over-engineering, unnecessary abstractions, and speculative generality.'
argument-hint: 'Describe the design problem or code to refactor'
---

# C# Design Patterns — KISS + SOLID

## Core Philosophy

**Write the least code that correctly solves the problem.** Every abstraction must justify its existence with a concrete, present-day requirement. If a simpler approach works, use it.

## When to Use

- Designing new services, repositories, or domain models
- Refactoring tangled or over-engineered code
- Reviewing architecture decisions
- Choosing between patterns for a specific problem

## Decision Procedure

### Step 1: Identify the Problem

Before picking a pattern, name the exact problem:
- What changes frequently? (→ isolate it)
- What has multiple variants? (→ polymorphism)
- What has complex creation logic? (→ factory)
- What requires coordination? (→ mediator/orchestrator)
- Is there even a problem? (→ skip the pattern)

**If you can't name the problem, don't apply a pattern.**

### Step 2: Apply SOLID — Only Where It Hurts

| Principle | Apply When | Skip When |
|-----------|-----------|-----------|
| **S** — Single Responsibility | A class changes for multiple unrelated reasons | The class is small and cohesive already |
| **O** — Open/Closed | You're adding a 3rd+ variant of behavior | There's only one variant and no sign of more |
| **L** — Liskov Substitution | Subtypes break parent contracts | You aren't using inheritance |
| **I** — Interface Segregation | Implementers must stub methods they don't use | The interface is small (≤5 members) |
| **D** — Dependency Inversion | You need to swap or mock a dependency | The dependency is stable and internal |

### Step 3: Pick the Simplest Pattern That Fits

Ordered from simplest to most complex — **stop at the first one that solves the problem.**

#### Creational

| Pattern | Use When | KISS Check |
|---------|----------|------------|
| **Constructor** | Object needs a few params | Default choice. No factory needed. |
| **Static Factory Method** | Construction has naming/logic variants | `User.CreateGuest()` > `new User(null, null, true)` |
| **Factory** | Object creation depends on runtime config/type | Only if `new` + `if/switch` is getting messy |
| **Builder** | Many optional params, complex assembly | Only if constructor has 5+ params or multi-step init |

**Skip:** Abstract Factory (unless you genuinely have families of related objects). Singleton (use DI `AddSingleton` instead).

#### Structural

| Pattern | Use When | KISS Check |
|---------|----------|------------|
| **Composition** | Combine behaviors without inheritance | Default over inheritance |
| **Decorator** | Add behavior without modifying existing class | Only if you can't just add a method |
| **Adapter** | Bridge two incompatible interfaces | External/legacy code you can't change |

**Skip:** Facade (a well-named service class is already a facade). Proxy (use middleware or DI interceptors).

#### Behavioral

| Pattern | Use When | KISS Check |
|---------|----------|------------|
| **Strategy** | Swap algorithms at runtime | `Func<T>` or interface — don't over-abstract |
| **Template Method** | Shared workflow with varying steps | Only if inheritance makes sense here |
| **Observer** | Decouple event producers from consumers | Use `event` or `IObservable<T>` — not a custom implementation |
| **Mediator** | Reduce coupling between many components | `MediatR` for CQRS; otherwise, direct calls are fine |
| **Chain of Responsibility** | Sequential processing with optional handling | Middleware pipelines (ASP.NET already does this) |

**Skip:** Visitor (almost never needed — use pattern matching). State (use enums + switch expressions unless state logic is genuinely complex).

### Step 4: Validate Against KISS

Before writing code, answer these:

- [ ] Can I solve this without a pattern? → Do that instead
- [ ] Am I adding this for a future requirement? → Remove it
- [ ] Does this add a layer that just delegates? → Collapse it
- [ ] Would a new developer understand this in 5 minutes? → If not, simplify

## Anti-Patterns to Reject

| Smell | Problem | Fix |
|-------|---------|-----|
| Interface with one implementation | Needless abstraction | Use the class directly; extract interface when a 2nd impl appears |
| `IXxxService` + `XxxService` everywhere | Cargo-cult DI | Only abstract what you test/swap |
| Repository over EF Core | Double abstraction | Use `DbContext` directly unless you need to swap ORMs |
| `GenericRepository<T>` | Hides query intent | Write specific methods: `GetActiveUsers()` |
| Layers that just pass through | No value added | Collapse or merge |
| `XxxManager`, `XxxHelper`, `XxxUtils` | No clear responsibility | Name by what it does: `PriceCalculator`, `EmailSender` |

## Quick Reference: Pattern in Code

```csharp
// STRATEGY via Func<T> — no interface needed for simple cases
public class PriceCalculator(Func<Order, decimal> discountStrategy)
{
    public decimal Calculate(Order order)
        => order.Subtotal - discountStrategy(order);
}

// FACTORY METHOD — when construction has meaning
public static class Notification
{
    public static Notification ForEmail(string to, string body) => new(Channel.Email, to, body);
    public static Notification ForSms(string phone, string body) => new(Channel.Sms, phone, body);
}

// DECORATOR — genuine cross-cutting concern
public class CachedProductService(IProductService inner, IMemoryCache cache) : IProductService
{
    public async Task<Product?> GetByIdAsync(int id, CancellationToken ct)
        => await cache.GetOrCreateAsync($"product:{id}",
            _ => inner.GetByIdAsync(id, ct));
}

// BUILDER — only when construction is genuinely complex
var report = new ReportBuilder()
    .WithTitle("Q4 Sales")
    .AddSection(salesData)
    .AddSection(projections)
    .WithFormat(OutputFormat.Pdf)
    .Build();
```

## Rules for Code Generation

1. **No speculative interfaces** — extract when the 2nd consumer appears
2. **No empty layers** — every class must transform, decide, or produce
3. **No `XxxBase` classes** — use composition unless shared state is required
4. **Prefer `sealed`** — unseal only when inheritance is designed and tested
5. **Prefer records** — for data that doesn't need behavior
6. **Prefer lambdas/delegates** — over single-method interfaces for strategies
7. **Use built-in DI** — `AddScoped/Singleton/Transient` over custom factories
8. **Use middleware** — for cross-cutting concerns, not decorators wrapping decorators
