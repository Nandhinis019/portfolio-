# 🌟 Nandhini S - Portfolio Website

A modern, dynamic, and professional personal portfolio website showcasing Full Stack MERN development skills, AI/ML projects, and leadership experience.

## ✨ Features

### 🎨 Design
- **Dark Theme** with neon blue/cyan accents
- **Glassmorphism** effects and modern UI
- **Smooth Animations** including:
  - Typing animation for roles
  - Scroll-triggered reveal animations
  - 3D card tilt effects on hover
  - Magnetic button interactions
  - Parallax scrolling
  - Cursor trail effects
  - Gradient animations

### 📱 Responsive
- Mobile-first design
- Optimized for all screen sizes (mobile, tablet, desktop)
- Hamburger menu for mobile navigation

### 🚀 Performance
- Vanilla JavaScript (no dependencies)
- Optimized animations with throttling
- Smooth 60fps interactions
- Fast load times

### ♿ Accessibility
- Semantic HTML5
- ARIA labels
- Skip to content link
- Keyboard navigation support

### 📊 Sections
1. **Hero** - Eye-catching introduction with typing animation
2. **About** - Professional bio with animated stats
3. **Skills** - Categorized tech stack with hover effects
4. **Experience** - Timeline-style work history
5. **Projects** - Featured projects with detailed descriptions
6. **Contact** - Multiple contact methods with social links

## 🛠️ Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Grid, Flexbox, animations
- **JavaScript (ES6+)** - Vanilla JS for interactions
- **Google Fonts** - Inter & Space Grotesk

## 📦 Project Structure

```
nandhini-portfolio/
├── index.html          # Main HTML file
├── style.css           # Styling and animations
├── script.js           # Interactive features
└── README.md           # Documentation
```

## 🚀 Deployment

### Option 1: Netlify (Recommended)

1. **Drag & Drop**
   - Go to [Netlify Drop](https://app.netlify.com/drop)
   - Drag the entire `nandhini-portfolio` folder
   - Your site will be live instantly!

2. **GitHub Integration**
   ```bash
   # Initialize git repository
   git init
   git add .
   git commit -m "Initial commit: Portfolio website"
   
   # Create GitHub repository and push
   git remote add origin https://github.com/Nandhinis019/portfolio.git
   git branch -M main
   git push -u origin main
   ```
   - Connect your GitHub repo to Netlify
   - Auto-deploy on every push

### Option 2: Vercel

1. Install Vercel CLI (optional)
   ```bash
   npm install -g vercel
   ```

2. Deploy
   ```bash
   cd nandhini-portfolio
   vercel
   ```

3. Or use the [Vercel Dashboard](https://vercel.com/new) and import from GitHub

### Option 3: GitHub Pages

1. Push to GitHub (see Netlify instructions above)
2. Go to repository Settings → Pages
3. Select branch: `main`, folder: `/ (root)`
4. Save and wait for deployment

## 🎨 Customization

### Colors
Edit CSS variables in `style.css`:
```css
:root {
    --primary: #00d9ff;           /* Neon cyan */
    --secondary: #7000ff;         /* Purple */
    --accent: #ff006e;            /* Pink */
    --bg-primary: #0a0a0f;        /* Dark background */
}
```

### Content
- Personal info: Edit `index.html`
- Projects: Update the `.project-card` sections
- Skills: Modify `.skill-category` sections
- Contact: Update links and information

### Fonts
Change fonts in `index.html` <head> section and update CSS:
```css
:root {
    --font-primary: 'Your Font', sans-serif;
    --font-display: 'Your Display Font', sans-serif;
}
```

## 🎯 SEO Optimization

Already included:
- Meta tags for description and keywords
- Semantic HTML structure
- Proper heading hierarchy (H1, H2, H3)
- Alt text ready for images
- Open Graph tags ready

To enhance further:
1. Add `og:image` meta tag with portfolio screenshot
2. Create and link `sitemap.xml`
3. Add `robots.txt`
4. Implement Google Analytics

## 🔧 Local Development

Simply open `index.html` in your browser:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (http-server)
npx http-server

# Using PHP
php -S localhost:8000

# Or just double-click index.html
```

Then visit: `http://localhost:8000`

## 📝 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Android)

## 🎭 Easter Eggs

Try the Konami Code: ↑ ↑ ↓ ↓ ← → ← → B A

## 📄 License

Free to use for personal projects. Attribution appreciated but not required.

## 🤝 Contributing

Feel free to fork and customize for your own portfolio!

## 📧 Contact

**Nandhini S**
- 📧 Email: nandhini.s2024aids@sece.ac.in
- 📱 Phone: +91 9894957734
- 💼 LinkedIn: [nandhinis19](https://www.linkedin.com/in/nandhinis19)
- 💻 GitHub: [@Nandhinis019](https://github.com/Nandhinis019)

---

**Built with passion and code** ✨

Created: January 2026
