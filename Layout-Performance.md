<!-- PAGE: layout-performance.md -->

# Layout Performance Guide

Overly complex or deep layouts increase layout time and memory usage.

## 🔍 What to Look For
- Deep nesting of layout controls (e.g., nested `StackLayout`s)
- ScrollViews with many direct children
- High visual tree depth (>10 levels)
- More than 50 elements on a page

## ✅ Fix Examples
- Replace nested layouts with a `Grid`
- Move non-visible elements out of the live tree
- Use `CollectionView` with virtualization instead of `ScrollView`

➡️ [[Next: Catch Memory Leaks](https://github.com/davidortinau/ControlGallery/wiki/memory-leaks.md)](./memory-leaks.md)