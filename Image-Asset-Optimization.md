<!-- PAGE: image-asset-optimization.md -->

# Image Asset Optimization

Improper image usage can lead to high memory usage and laggy UI.

## 🔍 What to Look For
- Images that are larger than their display size
- Bitmaps not cached and loaded repeatedly
- Use of bitmap formats for icons instead of SVGs

## ✅ Fix Examples
- Provide downsampled images matched to display size
- Enable caching on `UriImageSource`
- Use SVGs or vector images for icons/logos

➡️ [Next: Optimize Startup Performance](./startup-performance.md)