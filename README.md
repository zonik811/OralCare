# PARETSDENT - Landing Page

Modern, elegant landing page for PARETSDENT dental clinic in Parets del Vallès, Barcelona.

## 🎨 Design

Professional minimalist design featuring:
- **Color Palette**: Turquoise/Aqua/Green tones (#06B6D4, #67E8F9, #10B981)
- **Typography**: Inter font family (Google Fonts)
- **Style**: Clean, modern, medical-professional aesthetic

## ✨ Features

- **7 Complete Sections**:
  - Hero with background image and dual CTAs
  - Values showcase (3-column grid)
  - Treatments with real images (4 services)
  - Special promotions banner
  - Patient testimonials
  - Final call-to-action
  - Footer with contact info and Google Maps

- **Responsive Design**: Mobile-first approach with breakpoints
- **Smooth Animations**: Scroll-triggered fade-in effects
- **Sticky Navigation**: Blur backdrop header on scroll
- **SEO Optimized**: Meta tags, semantic HTML5

## 📁 Project Structure

```
OralCare/
├── index.html      # Main HTML structure
├── styles.css      # Complete design system
├── script.js       # Minimal JavaScript interactions
└── img/
    ├── 1.jpg       # Hero background
    ├── 2.webp      # Invisible Orthodontics
    ├── 3.webp      # Dental Implants
    ├── 4.webp      # Dental Aesthetics
    └── 5.webp      # Whitening
```

## 🚀 Quick Start

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/zonik811/OralCare.git
cd OralCare
```

2. Open `index.html` in your browser:
```bash
# Windows
start index.html

# Mac
open index.html

# Linux
xdg-open index.html
```

No build process or dependencies required!

## 🌐 Deployment

### GitHub Pages

1. Go to repository Settings
2. Navigate to Pages section
3. Select `main` branch as source
4. Your site will be live at: `https://zonik811.github.io/OralCare/`

### Other Hosting (Netlify, Vercel, etc.)

Simply upload all files maintaining the folder structure. The site is static HTML/CSS/JS with no build step required.

## 📝 Customization

### Update Contact Information

Search and replace in `index.html`:
- **Phone**: `93 573 00 23`
- **Email**: `info@paretsdent.com`
- **Address**: `Av. de Catalunya, 77, Parets del Vallès`

### Change Colors

Edit CSS variables in `styles.css` (lines 1-40):
```css
:root {
    --color-primary: #06B6D4;      /* Main turquoise */
    --color-secondary: #67E8F9;    /* Light cyan */
    --color-accent: #10B981;       /* Green for CTAs */
}
```

### Replace Images

Replace files in `img/` folder keeping the same filenames:
- `1.jpg` - Hero background (recommended: 1920x1080px)
- `2.webp` to `5.webp` - Treatment cards (recommended: 400x300px)

## 🛠️ Technology Stack

- **HTML5**: Semantic structure
- **CSS3**: Custom properties, Flexbox, Grid, animations
- **Vanilla JavaScript**: No frameworks or dependencies
- **Google Fonts**: Inter family
- **Font Awesome**: Icons (v6.5.1 CDN)

## 📱 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📞 Contact

**PARETSDENT Clínica Dental**
- 📍 Av. de Catalunya, 77, 08150 Parets del Vallès, Barcelona
- 📱 93 573 00 23
- ✉️ info@paretsdent.com

---

Created with ❤️ for PARETSDENT
