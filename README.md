# StoryCast Microsite

![StoryCast Logo](assets/images/mindfulness-thumb.jpg)

**Accessible audio and video storytelling for everyone.**

StoryCast is a fully accessible microsite showcasing audio and video storytelling with a strong emphasis on semantic HTML5, WCAG 2.1 AA compliance, and modern CSS techniques.

---

## 📋 Project Overview

This 3-page microsite demonstrates:
- **Semantic HTML5** structure with proper landmarks
- **Sass architecture** using BEM methodology and design tokens
- **Responsive design** with CSS Grid, Flexbox, and Container Queries
- **WCAG 2.1 AA accessibility** including transcripts, captions, and ARIA support
- **No frameworks** - Built with vanilla HTML, Sass/CSS, and JavaScript

---

## 🌟 Features

### Accessibility First
- ✅ **Full transcripts** for all audio content
- ✅ **WebVTT captions** for all video content
- ✅ **Keyboard navigation** support with clear focus indicators
- ✅ **Screen reader** compatible with semantic HTML and ARIA landmarks
- ✅ **WCAG 2.1 AA** color contrast ratios (4.5:1 minimum)
- ✅ **Skip links** for easy navigation
- ✅ **Responsive** design that works at 200% zoom

### Modern CSS
- 🎨 **Design tokens** for colors, typography, and spacing
- 📱 **Mobile-first** responsive design
- 🎯 **Container queries** for component-level responsiveness
- 🎭 **BEM naming** convention for maintainable CSS
- ⚡ **Sass partials** organized by function

### Semantic HTML
- 🏗️ **Proper landmarks**: `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`
- 📰 **Logical heading hierarchy** (single H1 per page)
- 🎬 **Media elements** with `<figure>`, `<figcaption>`, `<track>`
- 🔗 **Breadcrumb navigation** for context

---

## 📁 Project Structure

```
StoryCast/
├── index.html                 # Home page
├── about.html                 # About/Access page
├── story/
│   ├── story1.html           # Mindfulness audio story
│   ├── story2.html           # Pottery video story (template)
│   └── story3.html           # Grandma's Recipe audio story (template)
├── sass/
│   ├── main.scss             # Main Sass file
│   ├── tokens/               # Design tokens
│   │   ├── _colors.scss
│   │   ├── _typography.scss
│   │   ├── _spacing.scss
│   │   └── _breakpoints.scss
│   ├── base/                 # Base styles
│   │   ├── _reset.scss
│   │   └── _typography.scss
│   ├── layout/               # Layout components
│   │   ├── _grid.scss
│   │   ├── _header.scss
│   │   └── _footer.scss
│   ├── components/           # Reusable components
│   │   ├── _navigation.scss
│   │   ├── _buttons.scss
│   │   ├── _media-card.scss  # ⭐ Container query component
│   │   └── _player.scss
│   └── pages/                # Page-specific styles
│       ├── _home.scss
│       ├── _story.scss
│       └── _about.scss
├── css/
│   └── main.css              # Compiled CSS
├── assets/
│   ├── audio/                # Audio files
│   ├── video/                # Video files
│   ├── transcripts/          # VTT captions & text transcripts
│   └── images/               # Images and thumbnails
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- **Sass compiler** (for development)
- Modern web browser (Chrome, Firefox, Safari, Edge)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd "StoryCast - Sammertive"
   ```

2. **Compile Sass** (for development)
   ```bash
   sass sass/main.scss css/main.css --watch
   ```

3. **Open in browser**
   - Simply open `index.html` in your web browser
   - Or use a local server:
     ```bash
     # Python 3
     python -m http.server 8000
     
     # Then visit http://localhost:8000
     ```

### Production Build

To compile Sass for production (minified):
```bash
sass sass/main.scss css/main.css --style compressed --no-source-map
```

---

## ♿ Accessibility Checklist

### Semantic HTML
- [x] Proper document structure with `<html>`, `<head>`, `<body>`
- [x] Language attribute set (`lang="en"`)
- [x] Semantic landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`, `<aside>`)
- [x] Logical heading hierarchy (H1-H6)
- [x] Lists use `<ul>`, `<ol>`, `<li>` appropriately
- [x] Links and buttons have descriptive text

### Media Accessibility
- [x] All images have descriptive `alt` attributes
- [x] Decorative images use empty alt (`alt=""`)
- [x] Audio elements have full transcripts
- [x] Video elements include captions via `<track>`
- [x] Media players are keyboard accessible

### Keyboard Navigation
- [x] All interactive elements are keyboard accessible
- [x] Tab order is logical and follows visual flow
- [x] Skip links allow bypassing repeated content
- [x] Focus indicators are visible (3px outline with 2px offset)
- [x] No keyboard traps

### Visual Design
- [x] Color contrast meets WCAG AA (4.5:1 for normal text, 3:1 for large text)
- [x] Text is resizable up to 200% without loss of functionality
- [x] Content reflows at smaller viewport sizes
- [x] Focus indicators have sufficient contrast (3:1 minimum)

### ARIA & Semantics
- [x] ARIA landmarks used where semantic HTML is insufficient
- [x] ARIA labels provided for navigation regions
- [x] `aria-current` used for current page in navigation
- [x] `aria-labelledby` connects sections to headings
- [x] `visually-hidden` class for screen-reader-only content

### Testing
- [x] Tested with keyboard only (no mouse)
- [ ] Tested with NVDA screen reader (Windows)
- [ ] Tested with VoiceOver screen reader (Mac)
- [x] Validated HTML with W3C Validator
- [x] Validated CSS with W3C CSS Validator
- [ ] Tested with WAVE accessibility tool
- [ ] Tested with axe DevTools

---

## 🎨 Design System

### Colors
- **Primary**: `#667eea` (Purple)
- **Primary Dark**: `#764ba2`
- **Accent**: `#f093fb` (Pink)
- **Text Primary**: `#1a202c` (Nearly Black) - 16.6:1 contrast
- **Text Secondary**: `#4a5568` - 9.5:1 contrast

### Typography
- **Font**: Inter (Google Fonts)
- **Modular Scale**: 1.25 (Major Third)
- **Base Size**: 16px
- **Line Height**: 1.6 (body text), 1.2 (headings)

### Spacing
- **Base Unit**: 4px (0.25rem)
- **Grid**: 8px for consistent spacing

### Breakpoints
- **Small**: 640px
- **Medium**: 768px
- **Large**: 1024px
- **XLarge**: 1280px

---

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **Sass/CSS** - Styling with design tokens
- **CSS Grid** - Layout system
- **Flexbox** - Component layouts
- **Container Queries** - Component-responsive design
- **WebVTT** - Video/audio captions
- **BEM** - CSS naming methodology

---

## 📚 Pages

### 1. Home Page (`index.html`)
- Hero section with call-to-action
- Featured stories grid (auto-fit responsive grid)
- About preview with accessibility callout

### 2. Story Detail Page (`story/story1.html`)
- Breadcrumb navigation
- Story header with metadata
- Audio player with WebVTT track support
- Full transcript with timestamps
- Related stories

### 3. About Page (`about.html`)
- Mission statement
- Accessibility features grid
- WCAG compliance information
- Technical details and browser compatibility

---

## 📝 Key Features Explained

### Container Queries (Media Card Component)
The `.media-card` component uses CSS container queries to adapt its layout based on the container width, not the viewport. This allows the same component to be responsive in different contexts.

```scss
// Switches from vertical to horizontal layout at 500px container width
@container media-card (min-width: 500px) {
  flex-direction: row;
}
```

### Skip Links
Invisible links that appear on keyboard focus, allowing users to skip to main content:
```html
<a href="#main-content" class="skip-link">Skip to main content</a>
```

### WebVTT Captions
Video and audio use the `<track>` element for synchronized captions:
```html
<track kind="captions" src="captions.vtt" srclang="en" label="English" default>
```

---

## 🧪 Testing Instructions

### Manual Testing
1. **Keyboard Navigation**
   - Tab through all interactive elements
   - Verify focus indicators are visible
   - Use skip link (Tab on page load)
   - Navigate with arrow keys in media players

2. **Responsive Design**
   - Test at 320px, 768px, 1024px, 1440px
   - Zoom to 200% and verify no horizontal scroll
   - Check container query behavior on media cards

3. **Screen Reader**
   - Navigate with NVDA (Windows) or VoiceOver (Mac)
   - Verify all landmarks are announced
   - Check heading hierarchy navigation
   - Confirm alt text for images

### Automated Testing
1. **HTML Validation**: https://validator.w3.org/
2. **CSS Validation**: https://jigsaw.w3.org/css-validator/
3. **Accessibility**: https://wave.webaim.org/ or axe DevTools

---

## 📄 License

This project was created as an educational assignment demonstrating web accessibility best practices.

---

## 👤 Author

**[Your Name]**  
**Course**: [Course Name/Number]  
**Date**: February 2026

---

## 🙏 Acknowledgments

- WCAG 2.1 Guidelines: https://www.w3.org/WAI/WCAG21/quickref/
- WebAIM: https://webaim.org/
- MDN Web Docs: https://developer.mozilla.org/
- Google Fonts (Inter): https://fonts.google.com/

---

## 📞 Support

For accessibility feedback or issues:
- Email: accessibility@storycast.example.com
- Report issues on the About page

---

**Built with ♿ accessibility in mind.**
