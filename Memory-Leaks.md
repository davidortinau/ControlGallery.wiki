> 💬 **Copilot Chat Prompt**
> ```text
> Help me identify potential memory leaks in my .NET MAUI app. Look for undisposed IDisposable objects, event handlers that aren't unsubscribed, and static collections that grow over time. Suggest how to fix or refactor them.
> ```

Memory leaks in .NET MAUI apps often come from lingering references in events, static caches, or undisposed objects.

## 🔍 What to Look For
- Event handlers that are never unsubscribed
- Objects that implement `IDisposable` but are never disposed
- Static lists or dictionaries that grow over time

## 🛠 Common Fixes
- Always unsubscribe from events in `Dispose()` or `OnDisappearing()`:
  ```csharp
  protected override void OnDisappearing()
  {
      base.OnDisappearing();
      myButton.Clicked -= OnClicked;
  }
  ```
- Use `using` blocks to ensure `IDisposable` objects are released properly:
  ```csharp
  using var stream = await file.OpenReadAsync();
  ```
- Avoid unbounded static lists or dictionaries that retain references:
  ```csharp
  static List<MyViewModel> cache = new(); // ❌ This list grows without limit
  ```
  Replace with weak references or clear the cache when no longer needed:
  ```csharp
  cache.Clear();
  ```

## 📦 Tools
Use `dotnet-gcdump` or Visual Studio’s Diagnostic Tools to inspect memory growth.

## 📚 Additional Resources
- [Memory leaks in .NET MAUI - GitHub Wiki](https://github.com/dotnet/maui/wiki/Memory-Leaks)
- [dotnet-gcdump usage - Microsoft Docs](https://learn.microsoft.com/dotnet/diagnostics/dotnet-gcdump)
- [IDisposable and finalizers](https://learn.microsoft.com/dotnet/standard/garbage-collection/implementing-dispose)

➡️ [Next: Optimize Image Usage](./image-asset-optimization)