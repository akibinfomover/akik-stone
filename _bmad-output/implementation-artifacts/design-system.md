# Design System Specification - AkikStoneMarket.com

**Version:** 1.0
**Date:** 2026-03-13
**Author:** Akibshaikh

## Design System Overview

AkikStoneMarket.com's design system is built on principles of trust, clarity, and cultural authenticity. The visual language combines modern web design standards with traditional gemstone aesthetics to create a professional yet welcoming experience that builds customer confidence.

## Core Design Principles

### 1. Trust & Credibility

- **Professional Presentation:** Clean, modern design that builds immediate trust
- **Authenticity Indicators:** Clear visual cues for genuine products and information
- **Transparency:** Open communication about sources, pricing, and processes

### 2. Clarity & Accessibility

- **Clear Hierarchy:** Logical information architecture for easy navigation
- **Readable Typography:** High contrast, legible fonts optimized for educational content
- **Intuitive Interactions:** Familiar UI patterns that require minimal learning

### 3. Cultural Authenticity

- **Traditional Elements:** Subtle nods to gemstone heritage and craftsmanship
- **Spiritual Sensitivity:** Respectful representation of spiritual and astrological content
- **Cultural Respect:** Design choices that honor the cultural significance of Akik stones

### 4. Educational Focus

- **Content-First Design:** Layouts that prioritize information delivery
- **Visual Learning:** Use of images, diagrams, and visual aids
- **Progressive Disclosure:** Information revealed in digestible chunks

## Color System

### Primary Palette

**Trust Blue**

- **Primary Blue:** #2563EB (Brand primary)
- **Light Blue:** #93C5FD (Accents, highlights)
- **Dark Blue:** #1E40AF (Headers, important text)

**Earth Tones**

- **Terracotta:** #D97706 (Call-to-actions, highlights)
- **Warm Beige:** #F5F5F4 (Backgrounds, subtle elements)
- **Deep Brown:** #3F2718 (Headings, emphasis)

**Gemstone Accents**

- **Agate Red:** #DC2626 (Important alerts, special offers)
- **Agate Green:** #16A34A (Success states, positive feedback)
- **Agate Blue:** #0EA5E9 (Information, links)

### Secondary Palette

**Neutrals**

- **Pure White:** #FFFFFF (Primary backgrounds)
- **Light Gray:** #F3F4F6 (Secondary backgrounds)
- **Medium Gray:** #9CA3AF (Secondary text, borders)
- **Dark Gray:** #374151 (Body text, icons)
- **Charcoal:** #111827 (Primary text, headings)

**Accessibility Colors**

- **High Contrast Black:** #000000 (For accessibility compliance)
- **High Contrast White:** #FFFFFF (For accessibility compliance)

### Color Usage Guidelines

**Primary Colors:**

- Use Trust Blue for primary actions, navigation, and brand elements
- Reserve Terracotta for call-to-action buttons and important highlights
- Use Earth Tones for backgrounds and subtle visual hierarchy

**Accent Colors:**

- Use Gemstone colors sparingly for specific states (success, error, info)
- Maintain sufficient contrast ratios for accessibility (WCAG 2.1 AA minimum)
- Ensure color combinations work for colorblind users

**Background Colors:**

- Primary backgrounds should be white or very light neutrals
- Use subtle textures or patterns only where they enhance the experience
- Maintain consistent contrast between text and backgrounds

## Typography System

### Font Family

**Primary Font: Inter**

- **Usage:** Body text, buttons, form labels, navigation
- **Weights:** 400 (Regular), 500 (Medium), 600 (Semi-bold), 700 (Bold)
- **Rationale:** Highly legible, modern, excellent web performance

**Secondary Font: Playfair Display**

- **Usage:** Headings, quotes, special emphasis
- **Weights:** 400 (Regular), 500 (Medium), 700 (Bold)
- **Rationale:** Elegant, traditional feel that complements gemstone theme

### Typography Scale

**Headings**

- **H1:** 48px / 56px (Playfair Display Bold)
- **H2:** 36px / 44px (Playfair Display Bold)
- **H3:** 28px / 36px (Playfair Display Bold)
- **H4:** 24px / 32px (Playfair Display Bold)
- **H5:** 20px / 28px (Playfair Display Bold)
- **H6:** 18px / 26px (Playfair Display Bold)

**Body Text**

- **Large:** 18px / 28px (Inter Regular)
- **Base:** 16px / 24px (Inter Regular)
- **Small:** 14px / 20px (Inter Regular)
- **Caption:** 12px / 18px (Inter Regular)

**Special Text**

- **Quote:** 20px / 32px (Playfair Display Italic)
- **Label:** 12px / 16px (Inter Bold)
- **Button:** 16px / 24px (Inter Bold)

### Typography Guidelines

**Hierarchy:**

- Maintain clear visual hierarchy through size, weight, and spacing
- Use Playfair Display for headings to create visual interest
- Reserve bold weights for emphasis and important information

**Readability:**

- Minimum font size of 16px for body text
- Line height of 1.5 times font size for optimal readability
- Maximum line length of 60-70 characters for long text

**Accessibility:**

- Ensure sufficient contrast between text and backgrounds
- Avoid using color alone to convey information
- Support text resizing up to 200% without loss of functionality

## Spacing System

### Base Unit

- **Base Unit:** 8px
- **Rationale:** Creates consistent, harmonious spacing throughout the interface

### Spacing Scale

- **XXS:** 4px (0.5rem) - Tight spacing for compact elements
- **XS:** 8px (1rem) - Default spacing between small elements
- **SM:** 16px (2rem) - Standard spacing between components
- **MD:** 24px (3rem) - Section spacing and larger gaps
- **LG:** 32px (4rem) - Major section breaks and generous spacing
- **XL:** 48px (6rem) - Large section spacing and hero areas
- **XXL:** 64px (8rem) - Maximum spacing for dramatic effect

### Spacing Guidelines

**Component Spacing:**

- Use XS spacing between form elements and labels
- Use SM spacing between major components
- Use MD spacing between sections
- Use LG spacing around hero sections and key content areas

**Content Spacing:**

- Maintain consistent padding within containers
- Use appropriate margins to create visual breathing room
- Ensure adequate spacing around interactive elements for touch targets

## Component Library

### 1. Buttons

**Primary Button**

```css
.primary-btn {
   background: linear-gradient(135deg, #2563eb 0%, #1e40af 100%);
   color: white;
   border: none;
   padding: 12px 24px;
   border-radius: 8px;
   font-weight: 600;
   font-size: 16px;
   cursor: pointer;
   transition: all 0.2s ease;
   box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
}

.primary-btn:hover {
   transform: translateY(-1px);
   box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
}

.primary-btn:active {
   transform: translateY(0);
   box-shadow: 0 2px 4px -1px rgba(0, 0, 0, 0.1);
}
```

**Secondary Button**

```css
.secondary-btn {
   background: white;
   color: #2563eb;
   border: 2px solid #2563eb;
   padding: 12px 24px;
   border-radius: 8px;
   font-weight: 600;
   font-size: 16px;
   cursor: pointer;
   transition: all 0.2s ease;
}

.secondary-btn:hover {
   background: #2563eb;
   color: white;
}
```

**WhatsApp Button**

```css
.whatsapp-btn {
   background: #25d366;
   color: white;
   border: none;
   padding: 12px 24px;
   border-radius: 8px;
   font-weight: 600;
   font-size: 16px;
   cursor: pointer;
   display: flex;
   align-items: center;
   gap: 8px;
   box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
}

.whatsapp-btn:hover {
   background: #128c7e;
   transform: translateY(-1px);
}
```

### 2. Cards

**Product Card**

```css
.product-card {
   background: white;
   border-radius: 12px;
   padding: 24px;
   box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
   border: 1px solid #e5e7eb;
   transition: all 0.3s ease;
}

.product-card:hover {
   transform: translateY(-2px);
   box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
}

.product-image {
   width: 100%;
   height: 200px;
   object-fit: cover;
   border-radius: 8px;
   margin-bottom: 16px;
}

.product-title {
   font-size: 20px;
   font-weight: 700;
   color: #111827;
   margin-bottom: 8px;
}

.product-price {
   font-size: 18px;
   font-weight: 600;
   color: #2563eb;
   margin-bottom: 16px;
}

.product-description {
   font-size: 14px;
   color: #6b7280;
   line-height: 1.6;
   margin-bottom: 16px;
}

.product-features {
   display: flex;
   flex-wrap: wrap;
   gap: 8px;
   margin-bottom: 16px;
}

.feature-badge {
   background: #f3f4f6;
   color: #374151;
   padding: 4px 8px;
   border-radius: 16px;
   font-size: 12px;
   font-weight: 500;
}
```

**Content Card**

```css
.content-card {
   background: white;
   border-radius: 12px;
   padding: 24px;
   border-left: 4px solid #2563eb;
   box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
}

.content-card h3 {
   margin-top: 0;
   margin-bottom: 12px;
   color: #111827;
}

.content-card p {
   color: #374151;
   line-height: 1.6;
}
```

### 3. Forms

**Form Container**

```css
.form-container {
   background: white;
   padding: 32px;
   border-radius: 12px;
   box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
   border: 1px solid #e5e7eb;
}

.form-group {
   margin-bottom: 20px;
}

.form-label {
   display: block;
   margin-bottom: 8px;
   font-weight: 600;
   color: #374151;
   font-size: 14px;
}

.form-input {
   width: 100%;
   padding: 12px 16px;
   border: 2px solid #e5e7eb;
   border-radius: 8px;
   font-size: 16px;
   font-family: inherit;
   transition:
      border-color 0.2s ease,
      box-shadow 0.2s ease;
   background: white;
}

.form-input:focus {
   outline: none;
   border-color: #2563eb;
   box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
}

.form-input.error {
   border-color: #dc2626;
   box-shadow: 0 0 0 3px rgba(220, 38, 38, 0.1);
}

.form-textarea {
   min-height: 120px;
   resize: vertical;
}

.form-select {
   background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 20 20'%3e%3cpath stroke='%236b7280' stroke-linecap='round' stroke-linejoin='round' stroke-width='1.5' d='m6 8 4 4 4-4'/%3e%3c/svg%3e");
   background-position: right 16px center;
   background-repeat: no-repeat;
   background-size: 20px 20px;
   padding-right: 40px;
}

.form-error {
   color: #dc2626;
   font-size: 12px;
   margin-top: 4px;
   display: none;
}

.form-error.show {
   display: block;
}
```

**Form Validation States**

```css
.input-valid {
   border-color: #16a34a;
   box-shadow: 0 0 0 3px rgba(22, 163, 74, 0.1);
}

.input-warning {
   border-color: #f59e0b;
   box-shadow: 0 0 0 3px rgba(245, 158, 11, 0.1);
}
```

### 4. Navigation

**Main Navigation**

```css
.main-nav {
   background: white;
   border-bottom: 1px solid #e5e7eb;
   position: sticky;
   top: 0;
   z-index: 50;
}

.nav-container {
   max-width: 1200px;
   margin: 0 auto;
   padding: 0 24px;
   display: flex;
   justify-content: space-between;
   align-items: center;
   height: 72px;
}

.logo {
   display: flex;
   align-items: center;
   gap: 12px;
   text-decoration: none;
}

.logo-text {
   font-size: 24px;
   font-weight: 800;
   color: #111827;
   letter-spacing: -0.025em;
}

.logo-subtext {
   font-size: 12px;
   color: #6b7280;
   font-weight: 500;
   margin-top: -4px;
}

.nav-links {
   display: flex;
   gap: 24px;
   align-items: center;
}

.nav-link {
   text-decoration: none;
   color: #6b7280;
   font-weight: 500;
   padding: 8px 12px;
   border-radius: 6px;
   transition: all 0.2s ease;
}

.nav-link:hover {
   color: #2563eb;
   background: #f3f4f6;
}

.nav-link.active {
   color: #2563eb;
   font-weight: 600;
}

.cta-buttons {
   display: flex;
   gap: 12px;
}
```

**Mobile Navigation**

```css
.mobile-menu-btn {
   display: none;
   background: none;
   border: none;
   cursor: pointer;
   padding: 8px;
}

.hamburger {
   width: 24px;
   height: 24px;
   display: flex;
   flex-direction: column;
   justify-content: space-around;
}

.hamburger span {
   display: block;
   width: 100%;
   height: 2px;
   background: #374151;
   transition: all 0.3s ease;
}

.mobile-menu {
   position: fixed;
   top: 72px;
   left: 0;
   right: 0;
   background: white;
   border-top: 1px solid #e5e7eb;
   padding: 16px 24px;
   display: none;
   flex-direction: column;
   gap: 16px;
   box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
}

@media (max-width: 768px) {
   .nav-links {
      display: none;
   }

   .mobile-menu-btn {
      display: block;
   }

   .mobile-menu.open {
      display: flex;
   }

   .hamburger.active span:nth-child(1) {
      transform: rotate(45deg) translate(5px, 5px);
   }

   .hamburger.active span:nth-child(2) {
      opacity: 0;
   }

   .hamburger.active span:nth-child(3) {
      transform: rotate(-45deg) translate(7px, -6px);
   }
}
```

### 5. Layout Components

**Container**

```css
.container {
   max-width: 1200px;
   margin: 0 auto;
   padding: 0 24px;
}

.container-fluid {
   width: 100%;
   padding: 0 24px;
}

.grid {
   display: grid;
   gap: 24px;
}

.grid-2 {
   grid-template-columns: repeat(2, 1fr);
}

.grid-3 {
   grid-template-columns: repeat(3, 1fr);
}

.grid-4 {
   grid-template-columns: repeat(4, 1fr);
}

@media (max-width: 768px) {
   .grid-2,
   .grid-3,
   .grid-4 {
      grid-template-columns: 1fr;
   }
}
```

**Hero Section**

```css
.hero {
   background: linear-gradient(135deg, #f3f4f6 0%, #e5e7eb 100%);
   padding: 64px 0;
   text-align: center;
}

.hero-content {
   max-width: 800px;
   margin: 0 auto;
   padding: 0 24px;
}

.hero-title {
   font-size: 48px;
   font-weight: 800;
   color: #111827;
   margin-bottom: 16px;
   line-height: 1.2;
}

.hero-subtitle {
   font-size: 18px;
   color: #6b7280;
   margin-bottom: 32px;
   line-height: 1.6;
}

.hero-cta {
   display: flex;
   gap: 16px;
   justify-content: center;
   align-items: center;
   flex-wrap: wrap;
}

@media (max-width: 768px) {
   .hero-title {
      font-size: 32px;
   }

   .hero-cta {
      flex-direction: column;
      align-items: center;
   }
}
```

## Iconography

### Icon System

**Primary Icons (Font Awesome/Custom SVG)**

- **WhatsApp:** WhatsApp logo for contact integration
- **Email:** Envelope icon for email contact
- **Phone:** Phone icon for phone contact
- **Location:** Map pin for location information
- **Certification:** Badge/checkmark for authenticity indicators
- **Education:** Book/graduation cap for educational content

**Interactive Icons**

- **Arrow:** Right arrow for navigation and links
- **Plus:** Plus icon for expandable content
- **Minus:** Minus icon for collapsible content
- **Search:** Magnifying glass for search functionality
- **Filter:** Filter icon for content filtering

**Status Icons**

- **Success:** Checkmark for successful actions
- **Error:** Exclamation mark for errors
- **Warning:** Warning triangle for warnings
- **Info:** Information circle for additional information

### Icon Usage Guidelines

**Size Consistency:**

- Use 24px for standard icons
- Use 16px for small icons (form labels, small buttons)
- Use 32px for large icons (hero sections, feature highlights)

**Color Usage:**

- Primary icons: #374151 (dark gray)
- Interactive icons: #2563EB (brand blue)
- Status icons: Use appropriate color (green for success, red for error, etc.)
- Disabled icons: #9CA3AF (medium gray)

## Imagery Guidelines

### Product Photography

**Quality Standards:**

- High-resolution images (minimum 1200px width)
- Professional lighting with minimal shadows
- Multiple angles for each product
- Close-up shots to show stone details and patterns
- Lifestyle images showing stones in use

**Background Requirements:**

- Clean, neutral backgrounds (white or light gray)
- Consistent lighting across all product images
- No distracting elements or text overlays
- Professional photography quality

**Image Specifications:**

- Format: WebP with JPEG fallback
- Compression: Optimized for web delivery
- Alt text: Descriptive alt text for accessibility
- Metadata: Include product information in image metadata

### Educational Content Images

**Infographic Style:**

- Clean, modern design with brand colors
- Clear typography and iconography
- Consistent visual style across all educational content
- Mobile-responsive design

**Illustrations:**

- Simple, elegant line art for spiritual and astrological content
- Cultural sensitivity in representation
- Consistent style and color palette
- Accessibility considerations for color usage

## Animation & Interaction

### Micro-Interactions

**Button States:**

```css
.btn-transition {
   transition: all 0.2s ease;
}

.btn-hover {
   transform: translateY(-1px);
   box-shadow: 0 6px 12px -2px rgba(0, 0, 0, 0.15);
}

.btn-active {
   transform: translateY(0);
   box-shadow: 0 2px 4px -1px rgba(0, 0, 0, 0.1);
}
```

**Card Hover Effects:**

```css
.card-hover {
   transition: all 0.3s ease;
}

.card-hover:hover {
   transform: translateY(-2px);
   box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
}
```

**Form Interactions:**

```css
.input-transition {
   transition: all 0.2s ease;
}

.input-focus {
   border-color: #2563eb;
   box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
}

.input-error {
   border-color: #dc2626;
   box-shadow: 0 0 0 3px rgba(220, 38, 38, 0.1);
}
```

### Loading States

**Skeleton Loading:**

```css
.skeleton {
   background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
   background-size: 200% 100%;
   animation: skeleton-loading 1.5s infinite;
}

@keyframes skeleton-loading {
   0% {
      background-position: 200% 0;
   }
   100% {
      background-position: -200% 0;
   }
}
```

**Progress Indicators:**

```css
.progress-bar {
   height: 4px;
   background: #e5e7eb;
   border-radius: 2px;
   overflow: hidden;
}

.progress-fill {
   height: 100%;
   background: linear-gradient(90deg, #2563eb, #1e40af);
   width: 0%;
   transition: width 0.3s ease;
}
```

## Responsive Design

### Breakpoint System

**Mobile First Approach:**

- **Base:** Mobile (up to 640px)
- **Small:** Tablet (641px - 768px)
- **Medium:** Small desktop (769px - 1024px)
- **Large:** Desktop (1025px - 1200px)
- **Extra Large:** Large desktop (1201px and above)

### Responsive Utilities

**Grid System:**

```css
.responsive-grid {
   display: grid;
   gap: 24px;
}

@media (min-width: 768px) {
   .responsive-grid {
      grid-template-columns: repeat(2, 1fr);
   }
}

@media (min-width: 1024px) {
   .responsive-grid {
      grid-template-columns: repeat(3, 1fr);
   }
}

@media (min-width: 1200px) {
   .responsive-grid {
      grid-template-columns: repeat(4, 1fr);
   }
}
```

**Typography Scaling:**

```css
.responsive-text {
   font-size: clamp(16px, 2.5vw, 24px);
   line-height: 1.4;
}
```

**Image Optimization:**

```css
.responsive-image {
   max-width: 100%;
   height: auto;
   object-fit: cover;
}
```

## Accessibility Standards

### WCAG 2.1 AA Compliance

**Color Contrast:**

- Minimum 4.5:1 contrast ratio for normal text
- Minimum 3:1 contrast ratio for large text (18pt+ or 14pt+ bold)
- Minimum 3:1 contrast ratio for UI components and graphics

**Keyboard Navigation:**

- All interactive elements must be keyboard accessible
- Logical tab order through the interface
- Visible focus indicators for all interactive elements
- Skip links for long pages

**Screen Reader Support:**

- Semantic HTML structure with proper heading hierarchy
- ARIA labels for complex interactive elements
- Alt text for all meaningful images
- Form labels and error messages properly associated

**Cognitive Accessibility:**

- Clear, simple language for all content
- Consistent navigation and interaction patterns
- Error prevention and clear error messages
- Help text and instructions for complex tasks

### Accessibility Implementation

**Focus Management:**

```css
.focus-visible {
   outline: 3px solid #2563eb;
   outline-offset: 2px;
}

.sr-only {
   position: absolute;
   width: 1px;
   height: 1px;
   padding: 0;
   margin: -1px;
   overflow: hidden;
   clip: rect(0, 0, 0, 0);
   white-space: nowrap;
   border: 0;
}
```

**High Contrast Mode:**

```css
@media (prefers-contrast: high) {
   .btn-primary {
      background: #000;
      color: #fff;
      border: 2px solid #fff;
   }

   .card {
      border: 2px solid #000;
   }
}
```

**Reduced Motion:**

```css
@media (prefers-reduced-motion: reduce) {
   * {
      animation-duration: 0.01ms !important;
      animation-iteration-count: 1 !important;
      transition-duration: 0.01ms !important;
   }
}
```

## Implementation Guidelines

### CSS Architecture

**BEM Methodology:**

```css
/* Block */
.product-card {
}

/* Element */
.product-card__image {
}
.product-card__title {
}
.product-card__price {
}

/* Modifier */
.product-card--featured {
}
.product-card__price--discounted {
}
```

**CSS-in-JS (Styled Components):**

```javascript
const ProductCard = styled.div`
   background: white;
   border-radius: 12px;
   padding: 24px;
   box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
   border: 1px solid #e5e7eb;
   transition: all 0.3s ease;

   &:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
   }
`;
```

### Component Documentation

**Storybook Integration:**

- Document all components with interactive examples
- Include usage guidelines and best practices
- Provide accessibility notes for each component
- Show responsive behavior and state variations

**Design Token Management:**

- Use CSS custom properties for design tokens
- Centralize color, spacing, and typography values
- Enable theme switching capabilities
- Maintain consistency across the application

## Conclusion

This design system provides a comprehensive foundation for AkikStoneMarket.com, ensuring consistency, accessibility, and brand integrity across all user interactions. The system is designed to be flexible and scalable, allowing for future growth while maintaining the core principles of trust, clarity, and cultural authenticity.

Regular updates and refinements should be made based on user feedback, accessibility testing, and evolving design standards to ensure the system continues to meet the needs of all users.
