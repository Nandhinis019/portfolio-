# 🎨 Customization Guide

Quick guide to personalizing your portfolio website.

---

## 📝 Update Personal Information

### 1. Navigation & Logo
**File:** `index.html` (Lines 20-45)

```html
<!-- Current -->
<a href="#" class="logo">
    <span class="logo-text">NS</span>
</a>

<!-- Change to your initials -->
<span class="logo-text">YI</span>  <!-- Your Initials -->
```

### 2. Hero Section
**File:** `index.html` (Lines 50-95)

```html
<!-- Update name -->
<h1 class="hero-name">Your Name</h1>

<!-- Update description -->
<p class="hero-description">
    Your professional description here...
</p>
```

**File:** `script.js` (Lines 6-13)

```javascript
// Change typing animation roles
const roles = [
    'Your Primary Title',
    'Your Secondary Title',
    'Your Third Title',
    // Add more roles...
];
```

### 3. About Section
**File:** `index.html` (Lines 105-180)

Update the about paragraphs with your story:
- Professional background
- Skills and expertise
- Leadership roles
- Career goals

Update stats:
```html
<div class="stat-item reveal">
    <h3 class="stat-number" data-target="7.93">0</h3>  <!-- Your CGPA -->
    <p class="stat-label">CGPA</p>
</div>
```

### 4. Contact Information
**File:** `index.html`

Search and replace all instances:
- Email: `nandhini.s2024aids@sece.ac.in` → Your email
- Phone: `9894957734` → Your phone
- GitHub: `Nandhinis019` → Your GitHub username
- LinkedIn: `nandhinis19` → Your LinkedIn username

Quick find locations:
- Line 80-100: Hero social links
- Line 600-650: Contact section

---

## 🎨 Change Colors & Theme

### Main Color Scheme
**File:** `style.css` (Lines 7-25)

```css
:root {
    /* Primary brand color - used for buttons, links, accents */
    --primary: #00d9ff;        /* Neon cyan - change to your brand color */
    --primary-dark: #00a8cc;   /* Darker shade */
    --primary-glow: rgba(0, 217, 255, 0.5);  /* Glow effect */
    
    /* Secondary color - for gradients and variety */
    --secondary: #7000ff;      /* Purple */
    
    /* Accent color - for highlights */
    --accent: #ff006e;         /* Pink */
}
```

### Popular Color Combinations

**Option 1: Green Tech**
```css
--primary: #00ff88;
--secondary: #00cc6a;
--accent: #00ffcc;
```

**Option 2: Orange Energy**
```css
--primary: #ff6b00;
--secondary: #ff8c00;
--accent: #ffa500;
```

**Option 3: Blue Professional**
```css
--primary: #0066ff;
--secondary: #004db3;
--accent: #3399ff;
```

**Option 4: Purple Creative**
```css
--primary: #9d00ff;
--secondary: #7000cc;
--accent: #cc00ff;
```

### Background Colors
```css
--bg-primary: #0a0a0f;      /* Main background - darker = more dramatic */
--bg-secondary: #12121a;    /* Section backgrounds */
--bg-tertiary: #1a1a28;     /* Card backgrounds */
```

For lighter theme (not recommended, but possible):
```css
--bg-primary: #ffffff;
--bg-secondary: #f5f5f5;
--text-primary: #1a1a1a;
--text-secondary: #666666;
```

---

## ✏️ Update Content Sections

### Skills Section
**File:** `index.html` (Lines 200-280)

Add/remove skills:
```html
<div class="skill-category reveal">
    <div class="category-icon">
        <!-- SVG icon here -->
    </div>
    <h3>Category Name</h3>
    <div class="skill-tags">
        <span class="skill-tag">Skill 1</span>
        <span class="skill-tag">Skill 2</span>
        <!-- Add more skills -->
    </div>
</div>
```

### Experience/Timeline Section
**File:** `index.html` (Lines 290-350)

Add new experience:
```html
<div class="timeline-item reveal">
    <div class="timeline-dot"></div>
    <div class="timeline-content">
        <div class="timeline-date">2024 - Present</div>
        <h3>Your Job Title</h3>
        <p class="timeline-company">Company Name</p>
        <ul class="timeline-points">
            <li>Achievement 1</li>
            <li>Achievement 2</li>
        </ul>
        <div class="timeline-tags">
            <span>Skill 1</span>
            <span>Skill 2</span>
        </div>
    </div>
</div>
```

### Projects Section
**File:** `index.html` (Lines 360-550)

Add new project:
```html
<div class="project-card reveal">
    <div class="project-image">
        <div class="project-overlay"></div>
    </div>
    <div class="project-content">
        <div class="project-header">
            <h3>Project Name</h3>
            <div class="project-links">
                <a href="YOUR_GITHUB_LINK" class="project-link" aria-label="View Code">
                    <!-- GitHub icon -->
                </a>
            </div>
        </div>
        <p class="project-description">
            Your project description...
        </p>
        <div class="project-tech">
            <span>Tech 1</span>
            <span>Tech 2</span>
        </div>
    </div>
</div>
```

To make a project "featured" (larger):
```html
<div class="project-card featured reveal">
```

---

## 🔤 Change Fonts

### Using Google Fonts
**File:** `index.html` (Lines 13-14)

Current fonts:
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">
```

To change:
1. Visit [Google Fonts](https://fonts.google.com)
2. Select fonts you like
3. Copy the `<link>` tag
4. Replace in HTML

Then update CSS:
**File:** `style.css`
```css
:root {
    --font-primary: 'Your-Font-Name', sans-serif;
    --font-display: 'Your-Display-Font', sans-serif;
}
```

### Popular Font Combinations

**Modern Tech:**
```css
--font-primary: 'Inter', sans-serif;
--font-display: 'Space Grotesk', sans-serif;
```

**Professional:**
```css
--font-primary: 'Roboto', sans-serif;
--font-display: 'Montserrat', sans-serif;
```

**Creative:**
```css
--font-primary: 'Poppins', sans-serif;
--font-display: 'Outfit', sans-serif;
```

---

## 🎭 Customize Animations

### Typing Speed
**File:** `script.js` (Lines 10-35)

```javascript
let typingSpeed = 100;  // Milliseconds - lower = faster
```

### Scroll Animation Speed
**File:** `style.css` (Lines 850-860)

```css
.reveal {
    transition: all 0.8s ease;  /* Change 0.8s to your preference */
}
```

### Disable Specific Animations

To remove cursor trail effect:
**File:** `script.js` (Lines 280-310)
Comment out the entire cursor trail section.

To remove parallax effect:
**File:** `script.js` (Lines 265-275)
Comment out the parallax section.

---

## 📱 Adjust Responsive Breakpoints

**File:** `style.css` (Bottom of file)

Current breakpoints:
```css
@media (max-width: 1024px) { /* Tablets */ }
@media (max-width: 768px)  { /* Mobile */ }
@media (max-width: 480px)  { /* Small mobile */ }
```

Adjust sizes or add new breakpoints as needed.

---

## 🌟 Add New Features

### Add a Resume Download Button
**File:** `index.html` (In hero-buttons section)

```html
<a href="path/to/resume.pdf" download class="btn btn-secondary">
    <span>Download Resume</span>
    <svg><!-- Download icon --></svg>
</a>
```

### Add a Contact Form
Replace contact section with:
```html
<form class="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <input type="text" name="name" placeholder="Your Name" required>
    <input type="email" name="email" placeholder="Your Email" required>
    <textarea name="message" placeholder="Your Message" required></textarea>
    <button type="submit" class="btn btn-primary">Send Message</button>
</form>
```

Sign up at [Formspree](https://formspree.io) to get your form ID.

---

## 🎯 SEO Customization

### Update Meta Tags
**File:** `index.html` (Lines 5-12)

```html
<meta name="description" content="Your custom description">
<meta name="keywords" content="Your, Keywords, Here">
<title>Your Name | Your Title</title>
```

### Add Open Graph Tags (for social media)
Add after existing meta tags:
```html
<meta property="og:title" content="Your Name - Portfolio">
<meta property="og:description" content="Your description">
<meta property="og:image" content="URL_to_preview_image.jpg">
<meta property="og:url" content="https://yourwebsite.com">
```

---

## 💡 Quick Tips

1. **Preview Changes**: Open `index.html` in browser, press Ctrl+F5 to refresh
2. **Backup**: Always keep a copy before major changes
3. **Test Mobile**: Use Chrome DevTools (F12) → Device toolbar
4. **Colors**: Use [Coolors.co](https://coolors.co) to generate palettes
5. **Icons**: Get free icons from [Feather Icons](https://feathericons.com)

---

## 🆘 Common Customization Issues

**Problem: Colors not changing**
- Clear browser cache (Ctrl + F5)
- Check you're editing the CSS variables in `:root`
- Ensure no typos in color codes

**Problem: Animations broken after editing**
- Check JavaScript console for errors
- Ensure you didn't modify class names in HTML vs CSS
- Revert to backup if needed

**Problem: Layout broken on mobile**
- Test in DevTools mobile view
- Check you didn't remove responsive CSS
- Verify media queries are intact

---

**Happy customizing! Make it yours.** ✨
