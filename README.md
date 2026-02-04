# 🎓 Afroz Kousar - Financial Mathematics Portfolio

A modern, interactive, and fully responsive portfolio website showcasing skills, projects, and achievements in Financial Mathematics.

## ✨ Features

### 🎨 Design & Visual Effects
- **Modern Gradient Backgrounds**: Smooth purple-to-violet gradients throughout
- **3D Rotating Cards**: Interactive skill cards with tilt-on-hover effects
- **Flip Cards**: Project cards that flip 180° on hover to reveal details
- **Animated Particles**: Floating particle background in hero section
- **Smooth Animations**: Fade-in, slide-up, and bounce effects
- **Gradient Motion**: Subtle background animations
- **Cursor Trail Effect**: Beautiful gradient trail following mouse movement (desktop only)
- **Scroll Progress Bar**: Top bar showing reading progress

### 🌓 Theme Support
- **Dark/Light Mode Toggle**: Persistent theme preference saved in localStorage
- **Smooth Transitions**: All theme changes animate smoothly
- **Beautiful in Both Modes**: Optimized colors for both light and dark themes

### 📱 Fully Responsive
- **Desktop**: Full 3D effects and animations
- **Tablet**: Optimized layout with touch-friendly interactions
- **Mobile**: Tap-to-flip cards, simplified animations, optimized performance

### 🎯 Interactive Elements
- **Smooth Scrolling**: Navigate between sections effortlessly
- **Active Navigation**: Highlights current section in navbar
- **Hover Effects**: Buttons, cards, and links with glow effects
- **Form Validation**: Real-time contact form validation
- **Notification System**: Beautiful toast notifications
- **Easter Egg**: Hidden Konami code surprise 🎉

### 📊 Sections Included
1. **Hero Section**: Name, title, tagline with typing animation
2. **About Me**: Professional introduction with key highlights
3. **Skills**: Three categories with 3D cards
   - Mathematical Skills
   - Technical Skills
   - Soft Skills
4. **Projects**: Flip cards showing 4 major projects
   - House Price Prediction
   - Portfolio Risk Analysis
   - Time Series Forecasting
   - Bale Management System
5. **Certifications**: Academic achievements and competitions
6. **Contact**: Form + direct contact links + social media

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- VS Code or any text editor (optional, for customization)

### Installation

1. **Download the Files**
   - Download all three files: `index.html`, `styles.css`, `script.js`
   - Keep them in the same folder

2. **Open in Browser**
   - Double-click `index.html` to open in your default browser
   - OR right-click → Open with → Choose your browser

3. **That's it!** Your portfolio is ready to use! 🎉

### For VS Code Users

1. Open the folder containing the files in VS Code
2. Install "Live Server" extension (optional but recommended)
3. Right-click on `index.html` → "Open with Live Server"
4. Your portfolio will open with auto-reload on changes

## 🎨 Customization

### Changing Colors

Open `styles.css` and modify the CSS variables at the top:

```css
:root {
    --primary-color: #667eea;      /* Main purple */
    --secondary-color: #764ba2;     /* Darker purple */
    --accent-color: #f093fb;        /* Light pink */
    /* Change these to your preferred colors */
}
```

### Adding More Projects

In `index.html`, find the `projects-grid` section and add:

```html
<div class="project-card">
    <div class="project-card-inner">
        <div class="project-front">
            <div class="project-icon">
                <i class="fas fa-your-icon"></i>
            </div>
            <h3>Your Project Name</h3>
            <p class="project-brief">Brief Description</p>
            <span class="flip-hint">Hover to learn more</span>
        </div>
        <div class="project-back">
            <h3>Your Project Name</h3>
            <p>Detailed description of your project.</p>
            <div class="project-tools">
                <span class="tool-tag">Tool 1</span>
                <span class="tool-tag">Tool 2</span>
            </div>
        </div>
    </div>
</div>
```

### Updating Contact Information

In `index.html`, search for:
- `ma7960576@gmail.com` - Replace with your email
- LinkedIn URL - Replace with your profile link
- Add more social media icons as needed

## 🛠️ Technologies Used

- **HTML5**: Semantic structure
- **CSS3**: Advanced animations, gradients, 3D transforms
- **Vanilla JavaScript**: No frameworks needed!
- **Font Awesome**: Beautiful icons (loaded via CDN)
- **CSS Grid & Flexbox**: Responsive layouts

## 🎯 Browser Support

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Opera 76+

## 📝 Features Breakdown

### Performance Optimizations
- Lazy loading for images and animations
- Intersection Observer for scroll animations
- Reduced motion support for accessibility
- Efficient event listeners
- Minimal dependencies (only Font Awesome CDN)

### Accessibility Features
- Keyboard navigation support
- ARIA labels on interactive elements
- Focus indicators
- Semantic HTML structure
- Color contrast ratios meet WCAG standards

### Interactive Elements
- **3D Tilt Cards**: Move your mouse over skill cards
- **Flip Cards**: Hover over project cards to see details
- **Typing Animation**: Watch the tagline type out
- **Particle System**: Animated background particles
- **Form Handler**: Opens email client with pre-filled message
- **Scroll Animations**: Elements fade in as you scroll
- **Theme Toggle**: Click moon/sun icon to switch themes

## 🎨 Color Palette

### Light Theme
- Primary: #667eea (Purple)
- Secondary: #764ba2 (Deep Purple)
- Accent: #f093fb (Pink)
- Background: #ffffff (White)
- Text: #2d3748 (Dark Gray)

### Dark Theme
- Primary: #7c3aed (Bright Purple)
- Secondary: #a78bfa (Light Purple)
- Background: #1a202c (Dark Blue-Gray)
- Text: #f7fafc (Off White)

## 📱 Mobile Optimizations

- Touch-friendly tap-to-flip cards
- Simplified animations for performance
- Responsive typography
- Optimized button sizes
- Collapsed navigation (ready for hamburger menu if needed)

## 🐛 Troubleshooting

### Issue: Icons not showing
**Solution**: Check internet connection. Icons load from Font Awesome CDN.

### Issue: Animations not working
**Solution**: Ensure JavaScript is enabled in your browser.

### Issue: Theme toggle not persisting
**Solution**: Check if browser allows localStorage. Some private modes block it.

### Issue: Form not sending email
**Solution**: This requires an email client installed. Use the direct email link instead.

## 🚀 Deployment Options

### GitHub Pages (Free)
1. Create a GitHub repository
2. Upload all three files
3. Go to Settings → Pages
4. Select main branch
5. Your site is live at `username.github.io/repository-name`

### Netlify (Free)
1. Drag and drop your folder to netlify.com/drop
2. Get instant live URL
3. Optional: Connect to GitHub for auto-updates

### Vercel (Free)
1. Sign up at vercel.com
2. Import your project
3. Deploy with one click

## 📧 Contact

**Afroz Kousar**
- Email: ma7960576@gmail.com
- LinkedIn: [linkedin.com/in/afroz-kousar-836510393](https://www.linkedin.com/in/afroz-kousar-836510393)

## 📄 License

This portfolio template is free to use and modify for personal use.

## 🎉 Easter Eggs

Try the Konami Code: ↑ ↑ ↓ ↓ ← → ← → B A

---

**Built with ❤️ for Financial Mathematics**

*Last Updated: February 2026*
