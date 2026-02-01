## Tailwind CSS - Quick Notes

### **Directives (v4)**
Custom at-rules for Tailwind functionality:

- `@import "tailwindcss"` - Import Tailwind
- `@theme { --color-brand: #3B82F6; }` - Define design tokens in CSS
- `@source "../components/"` - Specify source files to scan
- `@utility tab-4 { tab-size: 4; }` - Create custom utilities
- `@variant dark { }` - Apply variants to custom CSS
- `@custom-variant` - Define new variants
- `@apply rounded-b-lg shadow-md;` - Inline utilities in custom CSS
- `@reference` - Import stylesheet without duplicating CSS (for component styles)

**Key Change**: v4 moves configuration from JavaScript to CSS using directives.

---

### **How Tailwind Works Under the Hood**

**1. Content Scanning**
- Scans files at build time using regex to find class names
- Automatic detection (excludes `.gitignore`, binaries, dependencies)
- Dynamic classes don't work: `text-${color}-600` ❌ → use full strings ✅

**2. JIT Compilation**
- Generates utilities on-demand as needed
- Faster builds, smaller files
- Supports arbitrary values: `w-[347px]`

**3. Build Pipeline**
1. **Scan** → Find class names with regex
2. **Match** → Match against utility definitions
3. **Generate** → Create CSS for matched utilities + variants
4. **Optimize** → Purge unused, minify
5. **Output** → Final CSS file

**4. CSS Purging**
- Removes unused styles in production
- Final bundle typically <10KB

**5. Layer Architecture**
```css
@layer theme, base, components, utilities;
```
- Controls specificity without `!important`

---

### **Variables in Tailwind**

**Theme Variables (v4)**
```css
@theme {
  --color-brand: #3B82F6;           /* generates: bg-brand, text-brand */
  --font-display: "Satoshi";        /* generates: font-display */
  --spacing-huge: 128rem;           /* generates: p-huge, m-huge */
  --breakpoint-3xl: 120rem;         /* generates: 3xl: variant */
}
```

**Namespaces**:
- `--color-*` → color utilities
- `--font-*` → font utilities
- `--spacing-*` → spacing utilities
- `--breakpoint-*` → responsive variants
- `--radius-*` → border-radius utilities

**Using Variables**:
```css
/* In custom CSS */
.component { color: var(--color-brand); }

/* In arbitrary values */
<div class="text-(color:--my-var)">
<div class="w-[calc(var(--spacing-4)*2)]">
```

**Theme Variables Do Two Things**:
1. Generate utility classes
2. Create runtime CSS custom properties

**Multiple Themes**:
```css
@theme { --color-primary: red; }
.dark { --color-primary: blue; }  /* bg-primary adapts */
```

**Theme vs Regular CSS Variables**:
- **Theme**: Must use namespaces, generate utilities, top-level only
- **Regular**: Any name, no utilities, can be nested

---

### **Key Concepts**

✅ Utility-first framework  
✅ Build-time compilation (not runtime CSS)  
✅ JIT generates only what you use  
✅ Regex-based class detection  
✅ v4 = CSS-native configuration  
✅ Variables are both compile-time (utilities) + runtime (CSS vars)