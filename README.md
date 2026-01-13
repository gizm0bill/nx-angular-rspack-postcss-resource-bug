# Nx Angular Rspack - PostCSS Resource Bug Reproduction

## Bug Description

When using `@nx/angular-rspack` with SCSS imports that reference external assets (like flag-icon-css), the postcss-cli-resources plugin generates **absolute filesystem paths** in the CSS output instead of relative paths.

### Expected Behavior
CSS should contain relative URLs:
```css
.flag-icon-us{background-image:url(media/us.2d0a1dd6.svg)}
```

### Actual Behavior
CSS contains absolute filesystem paths:
```css
.flag-icon-us{background-image:url(/some/system/path/nx-angular-rspack-postcss-resource-bug/dist/bug-demo/browser/media/us.2d0a1dd6.svg)}
```

This breaks the application when deployed since the absolute paths don't exist in the deployed environment.

## Environment

- **Nx**: 22.3.3
- **@nx/angular**: 22.3.3
- **@nx/angular-rspack**: 22.3.3
- **Angular**: 20.3.10 (also reproduced with Angular 21)
- **flag-icon-css**: 4.1.7

## Root Cause

The issue is in `@nx/angular-rspack/dist/lib/utils/postcss-cli-resources.js`:

1. The `buildOptions.outputPath.media` is normalized to an **absolute path** by `normalizeOutputPath()` in `normalize-options.js`
2. This absolute path is passed to the `postcss-cli-resources` plugin via `resourcesOutputPath`
3. The plugin uses this absolute path directly as the output URL in CSS

```javascript
// In postcss-cli-resources.js, line ~106
if (resourcesOutputPath) {
    outputPath = path.posix.join(resourcesOutputPath, outputPath);
}
// ...
let outputUrl = outputPath.replace(/\\/g, '/');
// outputUrl is now an absolute path!
```

## Reproduction Steps

1. Clone this repository
2. Install dependencies:
   ```bash
   pnpm install
   ```
3. Build the project:
   ```bash
   npx nx build
   ```
4. Check the generated CSS:
   ```bash
   cat dist/bug-demo/browser/styles.*.css | grep "flag-icon-us"
   ```

You'll see absolute paths in the `background-image` URLs.

## Configuration

### rspack.config.ts
The key configuration that triggers the bug:

```typescript
{
  outputPath: {
    base: 'dist/bug-demo',
    media: 'media',  // This gets normalized to absolute path
  },
  stylePreprocessorOptions: {
    includePaths: ['node_modules'],
  },
}
```

### styles.scss
```scss
$include: 'us', 'dk', 'gb' !default;
@import 'flag-icon-css/sass/flag-icons.scss';
```

## Impact

This bug affects any Angular application using:
- `@nx/angular-rspack` as the bundler
- SCSS with imports that reference external assets
- Production builds that need to be deployed

The generated CSS will not work in deployed environments.

## Workaround

A patch to `@nx/angular-rspack/dist/lib/utils/postcss-cli-resources.js` is needed to make URLs relative:

```javascript
let emitPath = outputPath;
if (resourcesOutputPath) {
    // Use relative path for emit if resourcesOutputPath is absolute
    if (path.isAbsolute(resourcesOutputPath)) {
        emitPath = path.posix.join('media', outputPath);
    } else {
        emitPath = path.posix.join(resourcesOutputPath, outputPath);
    }
}
loader.addDependency(result);
if (emitFile) {
    loader.emitFile(emitPath, content, undefined, {
        sourceFilename: result,
    });
}
let outputUrl = emitPath.replace(/\\/g, '/');
```

## Additional Notes

- This issue persists across multiple Nx versions (tested with 22.0.2 and 22.3.3)
- The issue does NOT occur with `@angular-devkit/build-angular:browser` (Webpack)
- Similar assets handling works correctly in the standard Angular CLI builds
