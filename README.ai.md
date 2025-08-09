# Neutrino CSS Framework

A minimal, semantic-first CSS framework heavily inspired by Pico CSS, designed to provide clean, accessible styling with minimal class usage.

## Project Philosophy

Neutrino CSS follows a **semantic-first approach** where HTML elements are styled by default, reducing the need for utility classes. The framework emphasizes:

- **Semantic HTML**: Elements look great without additional classes
- **CSS Variables**: Extensive use of custom properties with `--nv-` prefix for easy customization
- **Minimal Footprint**: Lightweight and focused on essential styling
- **Developer Experience**: Built with SCSS for maintainable and organized code

## Features

- 🎯 **Semantic Core**: Beautiful default styling for HTML elements
- 🎨 **CSS Variables**: Comprehensive theming system with `--nv-` prefix
- 📱 **Responsive**: Mobile-first responsive design
- 🔧 **Customizable**: Easy theming through CSS custom properties
- ⚡ **Lightweight**: Minimal CSS output for fast loading
- 🛠️ **SCSS Powered**: Organized and maintainable source code

## File Structure

```
neutrino.ai/
├── scss/                          # Source SCSS files
│   ├── neutrino.scss             # Main entry point - imports all modules
│   ├── _variables.scss           # Core structural variables (spacing, fonts, sizes)
│   ├── _theme.scss               # Theme variables (colors, borders, shadows)
│   ├── core/                     # Core semantic styling modules
│   │   ├── _layout.scss          # Layout utilities (.container, etc.)
│   │   ├── _typography.scss      # Typography and text styling
│   │   ├── _tables.scss          # Table styling
│   │   └── _forms.scss           # Form elements styling
│   └── components/               # Optional component classes (empty)
├── demo/                         # Demo and testing
│   ├── index.html               # Framework demonstration page
│   └── css/                     # Compiled CSS output
│       ├── neutrino.css         # Compiled framework CSS
│       └── neutrino.css.map     # Source map for debugging
└── Caddyfile                    # Local development server config
```

## Architecture Overview

### Core Structure

**`scss/neutrino.scss`** - Main entry point that imports all framework modules in the correct order:
1. Variables (structural foundation)
2. Theme (visual styling)
3. Core modules (semantic element styling)

**`scss/_variables.scss`** - Defines structural CSS custom properties:
- Container widths and spacing
- Font stacks (primary, secondary, code)
- Base typography settings (size, weight, line-height)
- Uses `--nv-` prefix for all custom properties

**`scss/_theme.scss`** - Reserved for visual theming variables:
- Colors, borders, and box shadows
- Currently minimal, ready for expansion

### Core Modules

**`scss/core/_layout.scss`** - Layout utilities:
- `.container` class for responsive content width
- Uses CSS variables for consistent spacing

**`scss/core/_typography.scss`** - Typography styling (placeholder)
**`scss/core/_tables.scss`** - Table styling (placeholder)  
**`scss/core/_forms.scss`** - Form element styling (placeholder)

### Development Setup

The framework includes a development environment:
- **Demo page** (`demo/index.html`) showcasing framework capabilities
- **Caddy server** configuration for local development
- **Source maps** for SCSS debugging

## CSS Variable System

Neutrino CSS uses a comprehensive CSS variable system with the `--nv-` prefix:

### Current Variables

```css
/* Layout & Spacing */
--nv-container-width: 1200px;
--nv-spacing: 1rem;

/* Typography */
--nv-font-primary: system-ui, -apple-system, "Segoe UI", ...;
--nv-font-secondary: system-ui, -apple-system, "Segoe UI", ...;
--nv-font-code: "Menlo", "Consolas", "Roboto Mono", ...;
--nv-font-size: 18px;
--nv-font-weight: 400;
--nv-line-height: 1.5;

/* Emoji Support */
--nv-emoji-fonts: "Apple Color Emoji", "Segoe UI Emoji", ...;
```

## Development Status

**Current Implementation:**
- ✅ Project structure and build system
- ✅ CSS variable foundation
- ✅ Basic container layout utility
- ✅ Font system with emoji support
- ✅ Demo page framework

**Planned Development:**
- 🔄 Typography semantic styling
- 🔄 Form element styling  
- 🔄 Table styling
- 🔄 Color theme system
- 🔄 Component classes (minimal set)

## Usage

### Basic HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <link rel="stylesheet" href="path/to/neutrino.css">
</head>
<body>
    <div class="container">
        <h1>Your content looks great by default</h1>
        <p>Semantic HTML elements are styled automatically.</p>
    </div>
</body>
</html>
```

### Customization

Override CSS variables to customize the framework:

```css
:root {
    --nv-font-size: 16px;
    --nv-container-width: 1000px;
    --nv-spacing: 0.875rem;
}
```

## Inspiration

Neutrino CSS draws inspiration from [Pico CSS](https://picocss.com/), adopting its semantic-first philosophy while implementing a custom variable system and modular SCSS architecture.

---

*This documentation was generated by AI analysis of the current project structure and implementation.*
