# Ashmit Paul - Personal Resume Website

A clean, professional, GitHub-style personal resume website showcasing my AI/ML background, skills, and projects. Built with pure HTML, CSS, and JavaScript for optimal performance and easy deployment.

## 🌟 Features

- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI** - Clean, professional GitHub-inspired design
- **Smooth Animations** - Elegant scroll effects and transitions
- **SEO Optimized** - Proper meta tags and semantic HTML
- **Fast Loading** - No frameworks, pure vanilla JavaScript
- **Easy to Update** - Simple HTML structure for quick content changes

## 🚀 Quick Start

### Viewing Locally

1. Clone or download this repository
2. Open `index.html` in your web browser
3. That's it! No build process required.

### Project Structure

```
resume/
├── index.html          # Main HTML file with all content
├── styles.css          # All styling and responsive design
├── script.js           # Interactive features and animations
├── resume.pdf          # Downloadable PDF resume (add your own)
├── netlify.toml        # Netlify deployment configuration
└── README.md           # This file
```

## 📦 Deployment on Netlify

### Method 1: Drag and Drop (Easiest)

1. Go to [netlify.com](https://www.netlify.com/)
2. Sign up or log in
3. Drag the entire project folder to the Netlify dashboard
4. Your site is live! Netlify will provide a URL like `your-site-name.netlify.app`

### Method 2: Git Integration (Recommended)

1. Push your code to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/ashmit-tech/resume.git
   git push -u origin main
   ```

2. Connect to Netlify:
   - Go to [app.netlify.com](https://app.netlify.com/)
   - Click "Add new site" → "Import an existing project"
   - Choose "GitHub" and select your repository
   - Netlify will detect your `netlify.toml` configuration
   - Click "Deploy site"

3. Your site is live! Every push to GitHub will auto-deploy.

### Method 3: Netlify CLI

1. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```

2. Deploy:
   ```bash
   netlify deploy --prod
   ```

## 🎨 Customization

### Updating Content

All content is in `index.html`. Simply search and replace:

- **Name**: Search for "Ashmit Paul"
- **Email**: Search for "Paulashmit2003@gmail.com"
- **Social Links**: Update the `href` attributes in the hero and contact sections
- **Skills**: Edit the skill tags in the Skills section
- **Projects**: Modify or add project cards in the Projects section

### Changing Colors

Edit CSS variables in `styles.css` (line 6-17):

```css
:root {
    --primary-color: #2563eb;      /* Main brand color */
    --primary-hover: #1d4ed8;      /* Hover state */
    --text-primary: #0f172a;       /* Dark text */
    --text-secondary: #475569;     /* Gray text */
    /* ... more variables ... */
}
```

### Adding Sections

1. Add HTML in `index.html` following the existing pattern
2. Update navigation menu with new link
3. Add corresponding styles in `styles.css`

## 📄 Creating Your Resume PDF

The site includes a "Download Resume" button that links to `resume.pdf`. You have a few options:

### Option 1: Create PDF from Your Site
1. Open your deployed site in Chrome
2. Press `Ctrl/Cmd + P` to print
3. Select "Save as PDF"
4. Save as `resume.pdf` in your project folder

### Option 2: Use a Resume Builder
- [Canva](https://www.canva.com/resumes/)
- [Resume.io](https://resume.io/)
- [Novoresume](https://novoresume.com/)

### Option 3: Export from Word/Google Docs
- Create your resume in Word or Google Docs
- Export as PDF
- Name it `resume.pdf` and add to project folder

## 🔧 Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with Flexbox and Grid
- **JavaScript (ES6+)** - Interactive features
- **Netlify** - Hosting and deployment

## 🌐 Custom Domain (Optional)

To use your own domain (e.g., `ashmitpaul.com`):

1. Purchase a domain from [Namecheap](https://www.namecheap.com/), [GoDaddy](https://www.godaddy.com/), or [Google Domains](https://domains.google/)
2. In Netlify dashboard, go to "Domain settings"
3. Click "Add custom domain"
4. Follow Netlify's instructions to update DNS settings
5. Netlify provides free HTTPS automatically!

## 📱 Testing Responsiveness

Test your site on different devices:
- Chrome DevTools: `F12` → Toggle device toolbar
- Firefox: `Ctrl/Cmd + Shift + M`
- Real devices: Use Netlify's preview URL

## ✨ Performance Optimization

The site is already optimized:
- ✅ No external dependencies
- ✅ Minimal CSS/JS files
- ✅ Lazy loading animations
- ✅ Optimized images (when added)
- ✅ Browser caching via Netlify headers

## 🐛 Troubleshooting

**Q: My site looks broken on mobile**
- Clear browser cache and hard refresh (`Ctrl/Cmd + Shift + R`)
- Check that all files uploaded to Netlify

**Q: Download Resume button doesn't work**
- Make sure `resume.pdf` exists in your project root
- Check file name is exactly `resume.pdf` (case-sensitive)

**Q: Changes not showing after deployment**
- Clear browser cache
- Wait a few minutes for Netlify to update
- Check you pushed to the correct branch

## 📈 Next Steps

Consider adding:
- **Blog section** - Share your learning journey
- **More projects** - Add as you build them
- **Contact form** - Use Netlify Forms (free)
- **Google Analytics** - Track visitors
- **Dark mode toggle** - User preference
- **Testimonials** - Recommendations from colleagues

## 📝 License

This project is open source and available for anyone to use. Feel free to fork and customize!

## 🤝 Contact

**Ashmit Paul**
- Email: Paulashmit2003@gmail.com
- LinkedIn: [linkedin.com/in/ashmit-paul-6081a521b](https://www.linkedin.com/in/ashmit-paul-6081a521b)
- GitHub: [github.com/ashmit-tech](https://github.com/ashmit-tech)
- Location: Delhi, India

---

Made with ❤️ and interest in AI Engineering | Looking for internship opportunities in LLM & RAG systems
