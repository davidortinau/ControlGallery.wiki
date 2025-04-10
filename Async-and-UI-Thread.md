<!-- PAGE: async-and-ui-thread.md -->

# Validate Async Code and UI Thread Usage

Misuse of async/await is one of the most common causes of UI hangs in .NET MAUI apps.

## 🔍 What to Look For
- Use of `.Result`, `.Wait()`, or `.GetAwaiter().GetResult()`
- `async void` methods not attached to UI events
- Long-running synchronous methods or loops triggered from the UI thread

## ✅ Fix Examples
**❌ Bad:**
```csharp
var result = service.GetDataAsync().Result; // blocks UI thread
```
**✅ Good:**
```csharp
var result = await service.GetDataAsync();
```

## 🛠 Suggested Review Steps
1. Search your project for blocking calls: `.Result`, `.Wait(`
2. Convert them to `await` patterns wherever possible
3. Identify heavy work running on the UI thread and move to `Task.Run`

➡️ [[Next: Audit Layout Complexity](https://github.com/davidortinau/ControlGallery/wiki/layout-performance.md)](./layout-performance.md)

---