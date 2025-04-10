> 💬 **Copilot Chat Prompt**
> ```text
> Help me identify performance issues in my .NET MAUI layouts. Look for deeply nested layouts (e.g., nested StackLayouts), ScrollViews with many children, visual tree depth over 10, or pages with more than 50 elements. Suggest layout simplifications.
> ```

# Layout Performance Guide

Overly complex or deep layouts increase layout time and memory usage.

## 🔍 What to Look For
- Deep nesting of layout controls (e.g., multiple `StackLayout`/`Grid` containers nested more than 10 levels deep)
- `ScrollView` with many children rendered all at once (especially if used for long lists)
- Pages with more than 50 total UI elements visible
- Redundant layouts (e.g., a `StackLayout` with a single child inside a `Grid` with one row)

### 🔎 How to Inspect
- Use the **Live Visual Tree** and **Live Property Explorer** in Visual Studio to measure hierarchy depth and control counts
- Count children manually in XAML or break pages into smaller partial views/components if unclear

### 🔎 Example Problem Layout
**❌ Inefficient Layout:**
```xml
<StackLayout>
  <StackLayout>
    <StackLayout>
      <Grid>
        <StackLayout>
          <Label Text="Nested!" />
        </StackLayout>
      </Grid>
    </StackLayout>
  </StackLayout>
</StackLayout>
```

**✅ Better Layout Using Grid:**
```xml
<Grid>
  <Label Text="Nested!" />
</Grid>
```

## ✅ Fix Examples
- Replace nested layouts with a `Grid`
- Move non-visible elements out of the live tree
- Use `CollectionView` with virtualization instead of `ScrollView`


➡️ [Next: Catch Memory Leaks](./memory-leaks)


## 📚 Additional Resources
- [Layout performance tips - .NET MAUI Docs](https://learn.microsoft.com/dotnet/maui/user-interface/layouts/layout-performance)
- [CollectionView vs ListView](https://learn.microsoft.com/dotnet/maui/user-interface/collectionview/introduction)
- [Live Visual Tree in Visual Studio](https://learn.microsoft.com/visualstudio/xaml-tools/live-visual-tree?view=vs-2022)