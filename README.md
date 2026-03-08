# MotherWell Landing Page

A professional, clinical landing page for MotherWell - a motherhood appointment booking service.

## Features

- **Responsive Design**: Mobile-first approach with breakpoints for tablets and desktops
- **Professional Aesthetic**: Clean, medical-inspired blue/teal color palette
- **Complete Sections**:
  - Hero with trust indicators
  - Services (6 maternity care categories)
  - How It Works (3-step process)
  - Pricing (3 tiers)
  - Testimonials (3 reviews)
  - FAQ (6 expandable items)
  - Contact form
  - Footer with links
- **Accessibility**: Semantic HTML, ARIA labels, keyboard navigation support
- **Interactive Elements**: Mobile menu toggle, smooth scrolling, form handling

## Viewing Locally

### Option 1: Direct File Opening
Simply open `index.html` in your web browser:
- Double-click the file, or
- Right-click and select "Open with" → Your browser

### Option 2: Using Python Simple Server
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```
Then visit: http://localhost:8000

### Option 3: Using Node.js
```bash
# Install live-server globally (if not already installed)
npm install -g live-server

# Run
live-server
```

### Option 4: Using VS Code Live Server
1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

## Technology Stack

- **HTML5**: Semantic markup
- **CSS3**: Custom CSS with CSS variables
- **JavaScript**: Minimal vanilla JS for interactivity
- **No frameworks**: Pure HTML/CSS implementation

## File Structure

```
prodTest/
├── index.html              # Main landing page
├── styles.css              # All styling (mobile-first)
├── assets/
│   ├── hero-motherhood.svg # Hero illustration
│   └── favicon.svg         # Site favicon
└── README.md              # This file
```

## Design Decisions

### Color Palette
- Primary: `#0891b2` (cyan-500) - Medical, calming
- Secondary: `#0e7490` (cyan-700) - Depth
- Accent: `#f472b6` (pink-400) - Warmth, motherhood
- Backgrounds: White, light grays, and subtle tints

### Typography
- System font stack for optimal performance
- Clear hierarchy with 6 heading levels
- Readable line heights (1.6 base)

### Mobile-First Strategy
- Base styles target 375px width
- Breakpoints: 640px (sm), 768px (md), 1024px (lg), 1280px (xl)
- Touch-friendly tap targets (minimum 44px)
- Stacked layouts that expand on larger screens

### Accessibility
- Semantic HTML elements
- ARIA labels where needed
- Focus indicators on interactive elements
- Color contrast meets WCAG AA standards
- Keyboard navigation support

## Customization

To customize the landing page:

1. **Colors**: Edit CSS variables in `:root` section of `styles.css`
2. **Content**: Modify text in `index.html`
3. **Images**: Replace SVG files in `assets/` folder
4. **Services/Pricing**: Edit corresponding sections in HTML