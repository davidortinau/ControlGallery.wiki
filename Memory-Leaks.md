<!-- PAGE: memory-leaks.md -->

# Memory Leak Detection and Prevention

Memory leaks in .NET MAUI apps often come from lingering references in events, static caches, or undisposed objects.

## 🔍 What to Look For
- Event handlers that are never unsubscribed
- Objects that implement `IDisposable` but are never disposed
- Static lists or dictionaries that grow over time

## 🛠 Common Fixes
- Unsubscribe from events in `Dispose()` or `OnDisappearing`
- Use `using` statements for `Stream`, `HttpClient`, etc.
- Clear static collections or use `WeakReference` patterns

## 📦 Tools
Use `dotnet-gcdump` or Visual Studio’s Diagnostic Tools to inspect memory growth.

➡️ [Next: Optimize Image Usage](./image-asset-optimization.md)