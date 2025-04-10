> 💬 **Copilot Chat Prompt**
> ```text
> I’ve collected trace and memory data from my .NET MAUI app. Help me interpret the results and suggest fixes for common issues like blocking async calls, layout inefficiencies, memory leaks, and startup delays.
> ```

## 🧠 Frequent Problems and Their Fixes

Below are common symptoms and how to address them, with specific examples.

| Symptom | Cause | Fix |
|--------|-------|-----|
| UI hangs on button tap | `.Result` or `.Wait()` blocking async work | Use `await` and make calling methods async |
| Scrolling is janky | Too many views rendered in a list | Use `CollectionView` with virtualization |
| Memory grows over time | Event or delegate keeps objects alive | Unsubscribe events on page disappear or dispose |
| Startup takes >3s | Synchronous work in app init | Defer non-critical work or use lazy services |

For detailed remediation, revisit earlier guides or use the [Quick Checklist](./quick-checklist) again.

## 📚 Additional Resources
- [Performance best practices in .NET MAUI - GitHub Wiki](https://github.com/dotnet/maui/wiki/Performance-Best-Practices)
- [.NET MAUI Issues labeled 'performance'](https://github.com/dotnet/maui/issues?q=is%3Aissue+label%3Aperformance)
- [.NET Fundamentals Performance Guide](https://learn.microsoft.com/dotnet/standard/performance/)

----

🏁 You're done! Or loop back to re-check another area.