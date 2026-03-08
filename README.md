# Serenity Flow | Yoga & Pilates Studio Landing Page

A serene, wellness-focused landing page for Serenity Flow - a Yoga and Pilates studio offering classes for all experience levels.

## Features

- **Responsive Design**: Mobile-first approach with breakpoints for tablets and desktops
- **Calming Wellness Aesthetic**: Purple, teal, and green color palette promoting relaxation
- **Complete Sections**:
  - Hero with trust indicators (students, classes, experience)
  - Classes (6 yoga and pilates offerings)
  - Weekly schedule with interactive tabs
  - Instructor profile with certifications
  - Membership pricing (3 tiers)
  - Testimonials (3 student reviews)
  - FAQ (6 expandable items)
  - Join/contact form with multiple fields
  - Footer with links and contact information
- **Accessibility**: Semantic HTML, ARIA labels, keyboard navigation support
- **Interactive Elements**: 
  - Mobile navigation toggle
  - Schedule day/weekend tabs
  - Smooth scrolling
  - Form validation
  - Hover effects on cards and buttons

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
│   ├── hero-motherhood.svg # Original hero illustration
│   └── favicon.svg         # Site favicon
└── README.md              # This file
```

## Design Decisions

### Color Palette
- Primary: `#7c3aed` (violet-600) - Spiritual, calming
- Secondary: `#059669` (emerald-600) - Growth, balance
- Accent: `#db2777` (pink-600) - Passion, energy
- Warm: `#f59e0b` (amber-500) - Warmth, vitality
- Backgrounds: White, soft purples, and light greens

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

## Sections Overview

### Hero
- Welcoming headline and call-to-action
- Trust indicators showing community size
- Custom lotus flower illustration
- Primary and secondary CTA buttons

### Classes
- 6 class types: Hatha Yoga, Vinyasa Flow, Mat Pilates, Yin Yoga, Power Yoga, Prenatal Yoga
- Each card shows level and duration
- Hover effects for engagement
- Custom SVG icons for each class

### Schedule
- Interactive weekday/weekend tabs
- Shows time, class name, description, and instructor
- Book buttons for each class
- Responsive grid layout

### Instructor
- Lead instructor profile (Maya Chen)
- Certifications displayed as badges
- Professional bio and experience
- Custom yoga pose illustration

### Pricing
- Three tiers: Drop-In ($20), Monthly Unlimited ($149), 10-Class Pack ($150)
- Feature comparison
- Highlighted "Best Value" option
- Clear pricing structure

### Testimonials
- 3 authentic student reviews
- Star ratings
- Avatar initials
- Member duration context

### FAQ
- 6 common questions with expandable answers
- Smooth details/summary animation
- Covers experience, equipment, booking, cancellations, ages, and private sessions

### Join/Contact
- Comprehensive lead capture form
- Multiple contact methods
- Feature highlights
- Privacy-focused design

## Customization

To customize the landing page:

1. **Colors**: Edit CSS variables in `:root` section of `styles.css`
2. **Content**: Modify text in `index.html`
3. **Images**: Replace SVG illustrations in `assets/` folder
4. **Classes/Schedule**: Edit corresponding sections in HTML
5. **Pricing**: Update pricing tiers and features in the pricing section
6. **Instructor**: Update instructor info, photo, and bio

## Dummy Data

This landing page uses placeholder data including:
- Fake instructor name (Maya Chen)
- Sample pricing plans
- Placeholder testimonials
- Generic contact information
- Dummy schedule times

Replace all dummy data with real information before going live.