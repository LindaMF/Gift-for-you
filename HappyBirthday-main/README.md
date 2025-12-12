# Graphic Designer Portfolio Website

A professional, minimalist portfolio website for graphic designers featuring a dominant purple color scheme.

## Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Modern UI**: Clean, minimalist aesthetic with purple color theme
- **Smooth Navigation**: Fixed navigation bar with smooth scrolling between sections
- **Portfolio Showcase**: Grid-based gallery displaying portfolio projects
- **Services Section**: Comprehensive listing of design services offered
- **Contact Form**: Functional contact form with client-side validation
- **Interactive Elements**: Hover effects, animations, and mobile hamburger menu

## Sections

1. **Hero Section**: Eye-catching introduction with call-to-action
2. **About**: Designer background, skills, and experience
3. **Portfolio**: Showcase of recent work with project details
4. **Services**: List of design services offered
5. **Contact**: Contact form and information

## Technologies

- HTML5 (Semantic markup)
- CSS3 (Custom properties, Grid, Flexbox, animations)
- Vanilla JavaScript (No frameworks)
- Rspack (Build tool)

## Color Scheme

- Primary Purple: `#7C3AED`
- Dark Purple: `#5B21B6`
- Light Purple: `#C4B5FD`
- Background: `#F9FAFB`
- Text: `#1F2937`

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start development server:
```bash
npm run dev
```

3. Build for production:
```bash
npm run build
```

## File Structure

```
.
├── index.html          # Main HTML file
├── style/
│   └── style.css      # Main stylesheet
├── script/
│   └── main.js        # Main JavaScript file
├── package.json       # Project dependencies
└── rspack.config.js   # Build configuration
```

## Customization

### Colors
Edit the CSS custom properties in `style/style.css`:
```css
:root {
    --primary-purple: #7C3AED;
    --dark-purple: #5B21B6;
    /* ... */
}
```

### Content
Update the content directly in `index.html`:
- Personal information in the About section
- Portfolio projects in the Portfolio section
- Services offered in the Services section
- Contact information in the Contact section

## Form Validation

The contact form includes validation for:
- Name (required, minimum 2 characters)
- Email (required, valid email format)
- Subject (required, minimum 3 characters)
- Message (required, minimum 10 characters)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT License
