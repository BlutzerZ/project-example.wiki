# 🎨 UI/UX Standards - Bengkel Koding Web V2

## 🎯 Design Philosophy

Bengkel Koding Web V2 mengadopsi **clean, modern, dan accessible design** dengan fokus pada user experience yang intuitif untuk platform pembelajaran.

---

## 🎨 Design System

### Color Palette

#### Primary Colors

```css
/* Primary - Blue */
--primary-50: #eff6ff;
--primary-100: #dbeafe;
--primary-200: #bfdbfe;
--primary-300: #93c5fd;
--primary-400: #60a5fa;
--primary-500: #3b82f6; /* Main primary */
--primary-600: #2563eb;
--primary-700: #1d4ed8;
--primary-800: #1e40af;
--primary-900: #1e3a8a;
```

#### Neutral Colors

```css
/* Grayscale */
--gray-50: #f9fafb;
--gray-100: #f3f4f6;
--gray-200: #e5e7eb;
--gray-300: #d1d5db;
--gray-400: #9ca3af;
--gray-500: #6b7280;
--gray-600: #4b5563;
--gray-700: #374151;
--gray-800: #1f2937;
--gray-900: #111827;
```

#### Semantic Colors

```css
/* Success - Green */
--success: #10b981;
--success-light: #d1fae5;
--success-dark: #065f46;

/* Warning - Yellow */
--warning: #f59e0b;
--warning-light: #fef3c7;
--warning-dark: #92400e;

/* Error - Red */
--error: #ef4444;
--error-light: #fee2e2;
--error-dark: #991b1b;

/* Info - Blue */
--info: #3b82f6;
--info-light: #dbeafe;
--info-dark: #1e40af;
```

---

### Typography

#### Font Family

```typescript
// Using Poppins from Google Fonts
import { Poppins } from "next/font/google";

const poppins = Poppins({
  subsets: ["latin"],
  weight: ["100", "200", "300", "400", "500", "600", "700", "800", "900"],
});
```

#### Font Scale

| Element        | Size            | Weight | Line Height |
| -------------- | --------------- | ------ | ----------- |
| **H1**         | 48px (3rem)     | 700    | 1.2         |
| **H2**         | 36px (2.25rem)  | 600    | 1.3         |
| **H3**         | 28px (1.75rem)  | 600    | 1.4         |
| **H4**         | 24px (1.5rem)   | 600    | 1.4         |
| **H5**         | 20px (1.25rem)  | 600    | 1.5         |
| **H6**         | 18px (1.125rem) | 600    | 1.5         |
| **Body Large** | 18px (1.125rem) | 400    | 1.6         |
| **Body**       | 16px (1rem)     | 400    | 1.6         |
| **Body Small** | 14px (0.875rem) | 400    | 1.5         |
| **Caption**    | 12px (0.75rem)  | 400    | 1.4         |

#### Tailwind Typography Classes

```html
<!-- Headings -->
<h1 class="text-5xl font-bold">Heading 1</h1>
<h2 class="text-4xl font-semibold">Heading 2</h2>
<h3 class="text-3xl font-semibold">Heading 3</h3>

<!-- Body Text -->
<p class="text-base text-gray-700">Regular body text</p>
<p class="text-sm text-gray-600">Small text</p>
<p class="text-xs text-gray-500">Caption text</p>
```

---

### Spacing System

Based on 4px baseline grid:

| Token | Value | Usage                |
| ----- | ----- | -------------------- |
| `xs`  | 4px   | Minimal spacing      |
| `sm`  | 8px   | Tight spacing        |
| `md`  | 16px  | Default spacing      |
| `lg`  | 24px  | Comfortable spacing  |
| `xl`  | 32px  | Spacious sections    |
| `2xl` | 48px  | Large sections       |
| `3xl` | 64px  | Extra large sections |

```html
<!-- Padding examples -->
<div class="p-4">xs padding</div>
<div class="p-8">sm padding</div>
<div class="p-16">md padding</div>

<!-- Margin examples -->
<div class="mb-4">xs bottom margin</div>
<div class="mt-8">sm top margin</div>
<div class="mx-16">md horizontal margin</div>
```

---

### Border Radius

```css
/* Border radius scale */
--radius-sm: 0.25rem; /* 4px */
--radius-md: 0.5rem; /* 8px */
--radius-lg: 0.75rem; /* 12px */
--radius-xl: 1rem; /* 16px */
--radius-2xl: 1.5rem; /* 24px */
--radius-full: 9999px; /* Fully rounded */
```

---

### Shadows

```css
/* Elevation system */
--shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
--shadow: 0 1px 3px 0 rgb(0 0 0 / 0.1);
--shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
--shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
--shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.1);
--shadow-2xl: 0 25px 50px -12px rgb(0 0 0 / 0.25);
```

---

## 🧩 Component Library

### Buttons

#### Primary Button

```tsx
<button
  className="
  px-6 py-3
  bg-blue-600 hover:bg-blue-700 active:bg-blue-800
  text-white font-medium
  rounded-lg
  transition-colors duration-200
  disabled:bg-gray-300 disabled:cursor-not-allowed
  focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2
"
>
  Primary Button
</button>
```

#### Secondary Button

```tsx
<button
  className="
  px-6 py-3
  bg-white hover:bg-gray-50 active:bg-gray-100
  text-gray-900 font-medium
  border border-gray-300
  rounded-lg
  transition-colors duration-200
  focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2
"
>
  Secondary Button
</button>
```

#### Button Sizes

| Size       | Padding       | Font Size   |
| ---------- | ------------- | ----------- |
| **Small**  | `px-3 py-1.5` | `text-sm`   |
| **Medium** | `px-4 py-2`   | `text-base` |
| **Large**  | `px-6 py-3`   | `text-lg`   |

---

### Input Fields

#### Text Input

```tsx
<div className="space-y-2">
  <label className="block text-sm font-medium text-gray-700">
    Email Address
  </label>
  <input
    type="email"
    className="
      w-full px-4 py-2
      border border-gray-300 rounded-lg
      focus:ring-2 focus:ring-blue-500 focus:border-transparent
      placeholder:text-gray-400
      disabled:bg-gray-100 disabled:cursor-not-allowed
      transition-shadow duration-200
    "
    placeholder="your@email.com"
  />
  <p className="text-xs text-gray-500">Helper text goes here</p>
</div>
```

#### Input States

```tsx
{
  /* Default */
}
<input className="border border-gray-300" />;

{
  /* Focus */
}
<input className="border border-blue-500 ring-2 ring-blue-500" />;

{
  /* Error */
}
<input className="border border-red-500 ring-2 ring-red-500" />;

{
  /* Success */
}
<input className="border border-green-500 ring-2 ring-green-500" />;

{
  /* Disabled */
}
<input className="bg-gray-100 cursor-not-allowed" disabled />;
```

---

### Cards

#### Basic Card

```tsx
<div
  className="
  bg-white
  border border-gray-200
  rounded-lg
  shadow-sm
  p-6
  hover:shadow-md
  transition-shadow duration-200
"
>
  <h3 className="text-lg font-semibold text-gray-900 mb-2">Card Title</h3>
  <p className="text-gray-600">Card content goes here</p>
</div>
```

#### Interactive Card

```tsx
<div
  className="
  bg-white
  border border-gray-200
  rounded-lg
  shadow-sm
  p-6
  cursor-pointer
  hover:shadow-lg hover:border-blue-300
  transform hover:-translate-y-1
  transition-all duration-200
"
>
  {/* Card content */}
</div>
```

---

### Badges

```tsx
{/* Status badges */}
<span className="px-3 py-1 text-xs font-medium rounded-full bg-green-100 text-green-800">
  Active
</span>

<span className="px-3 py-1 text-xs font-medium rounded-full bg-yellow-100 text-yellow-800">
  Pending
</span>

<span className="px-3 py-1 text-xs font-medium rounded-full bg-red-100 text-red-800">
  Inactive
</span>

<span className="px-3 py-1 text-xs font-medium rounded-full bg-blue-100 text-blue-800">
  New
</span>
```

---

### Alerts

#### Success Alert

```tsx
<div
  className="
  flex items-start gap-3
  p-4
  bg-green-50 border border-green-200
  rounded-lg
"
>
  <svg className="w-5 h-5 text-green-600" /* ... */ />
  <div>
    <h4 className="text-sm font-medium text-green-900">Success!</h4>
    <p className="text-sm text-green-700">
      Your action was completed successfully.
    </p>
  </div>
</div>
```

#### Error Alert

```tsx
<div
  className="
  flex items-start gap-3
  p-4
  bg-red-50 border border-red-200
  rounded-lg
"
>
  <svg className="w-5 h-5 text-red-600" /* ... */ />
  <div>
    <h4 className="text-sm font-medium text-red-900">Error!</h4>
    <p className="text-sm text-red-700">
      Something went wrong. Please try again.
    </p>
  </div>
</div>
```

---

### Loading States

#### Spinner

```tsx
<div className="flex items-center justify-center">
  <div
    className="
    w-8 h-8
    border-4 border-gray-200 border-t-blue-600
    rounded-full
    animate-spin
  "
  ></div>
</div>
```

#### Skeleton

```tsx
<div className="space-y-4 animate-pulse">
  <div className="h-4 bg-gray-200 rounded w-3/4"></div>
  <div className="h-4 bg-gray-200 rounded w-full"></div>
  <div className="h-4 bg-gray-200 rounded w-5/6"></div>
</div>
```

---

## 📱 Responsive Design

### Breakpoints

```typescript
// Tailwind breakpoints
const breakpoints = {
  sm: "640px", // Mobile landscape
  md: "768px", // Tablet
  lg: "1024px", // Desktop
  xl: "1280px", // Large desktop
  "2xl": "1536px", // Extra large
};
```

### Responsive Patterns

```tsx
{
  /* Stack on mobile, grid on desktop */
}
<div
  className="
  grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4
  gap-4
"
>
  {/* Items */}
</div>;

{
  /* Hide on mobile */
}
<div className="hidden md:block">Desktop only content</div>;

{
  /* Show only on mobile */
}
<div className="block md:hidden">Mobile only content</div>;

{
  /* Responsive text */
}
<h1 className="text-2xl md:text-3xl lg:text-4xl">Responsive Heading</h1>;

{
  /* Responsive padding */
}
<div className="p-4 md:p-6 lg:p-8">Responsive padding</div>;
```

---

## ♿ Accessibility Standards

### ARIA Labels

```tsx
{/* Button with aria-label */}
<button aria-label="Close modal">
  <svg>×</svg>
</button>

{/* Input with aria-describedby */}
<input
  aria-describedby="email-helper"
  type="email"
/>
<p id="email-helper">We'll never share your email</p>

{/* Loading state */}
<div role="status" aria-live="polite">
  Loading...
</div>
```

### Keyboard Navigation

```tsx
{
  /* Keyboard accessible card */
}
<div
  tabIndex={0}
  role="button"
  onKeyPress={(e) => {
    if (e.key === "Enter" || e.key === " ") {
      handleClick();
    }
  }}
  className="focus:outline-none focus:ring-2 focus:ring-blue-500"
>
  Interactive element
</div>;
```

### Focus States

```css
/* Always provide visible focus indicators */
.focus-visible:focus {
  outline: 2px solid blue;
  outline-offset: 2px;
}
```

---

## 🎭 Animations & Transitions

### Transition Timing

```css
/* Duration */
--transition-fast: 150ms;
--transition-base: 200ms;
--transition-slow: 300ms;

/* Easing */
--ease-in: cubic-bezier(0.4, 0, 1, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
```

### Common Animations

```tsx
{
  /* Fade in */
}
<div className="animate-fade-in">Fading content</div>;

{
  /* Slide in */
}
<div className="animate-slide-in-right">Sliding content</div>;

{
  /* Hover grow */
}
<button className="hover:scale-105 transition-transform duration-200">
  Hover me
</button>;

{
  /* Smooth color change */
}
<div className="bg-blue-500 hover:bg-blue-600 transition-colors duration-200">
  Color transition
</div>;
```

---

## 📐 Layout Patterns

### Container

```tsx
<div className="container mx-auto px-4 max-w-7xl">{/* Content */}</div>
```

### Two Column Layout

```tsx
<div className="grid grid-cols-1 lg:grid-cols-12 gap-6">
  {/* Sidebar */}
  <aside className="lg:col-span-3">Sidebar content</aside>

  {/* Main content */}
  <main className="lg:col-span-9">Main content</main>
</div>
```

### Dashboard Layout

```tsx
<div className="flex h-screen">
  {/* Sidebar */}
  <aside className="w-64 bg-gray-900 text-white">Navigation</aside>

  {/* Main area */}
  <div className="flex-1 flex flex-col">
    {/* Header */}
    <header className="h-16 bg-white border-b">Header</header>

    {/* Content */}
    <main className="flex-1 overflow-y-auto p-6">Content</main>
  </div>
</div>
```

---

## 🎯 UX Principles

### 1. **Consistency**

- Use consistent spacing, colors, and typography
- Maintain predictable interaction patterns
- Reuse components across the application

### 2. **Feedback**

- Provide immediate feedback for user actions
- Show loading states during async operations
- Display clear success/error messages

### 3. **Error Prevention**

- Use validation to prevent errors
- Provide helpful error messages
- Offer undo/cancel options when appropriate

### 4. **Progressive Disclosure**

- Show only essential information initially
- Reveal additional details on demand
- Use expandable sections for complex content

### 5. **Mobile First**

- Design for mobile devices first
- Scale up for larger screens
- Touch-friendly tap targets (min 44x44px)

---

## 📊 Performance Guidelines

### Image Optimization

```tsx
import Image from "next/image";

{
  /* Always use Next.js Image component */
}
<Image
  src="/img/course.jpg"
  alt="Course thumbnail"
  width={400}
  height={300}
  loading="lazy"
  className="rounded-lg"
/>;
```

### CSS Optimization

- Use Tailwind's purge to remove unused CSS
- Minimize custom CSS
- Leverage Tailwind's JIT mode

### Animation Performance

- Prefer `transform` and `opacity` for animations
- Use `will-change` sparingly
- Avoid animating `width`, `height`, `top`, `left`

---

## ✅ Design Checklist

- [ ] Colors follow design system
- [ ] Typography is consistent
- [ ] Spacing uses 4px baseline grid
- [ ] Components are reusable
- [ ] Responsive across all breakpoints
- [ ] Accessible (ARIA, keyboard navigation)
- [ ] Loading states implemented
- [ ] Error states handled
- [ ] Animations are performant
- [ ] Images are optimized
- [ ] Touch targets are adequate (mobile)

---

[← Back: Coding Standards](development-guide-Django-HTMX-Coding-Standards.md) | [Next: User Story Map →](project-planning-User-Story-Map.md)
