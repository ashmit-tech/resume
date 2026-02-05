# 🚀 Netlify Deployment Guide

Step-by-step guide to deploy your resume website on Netlify for free!

---

## ⚡ Quick Deploy (5 Minutes)

### Method 1: Drag & Drop (Easiest - No Git Required)

Perfect for beginners!

1. **Prepare Your Files**
   - Make sure you have `resume.pdf` in your project folder
   - If not, follow instructions in `HOW-TO-CREATE-PDF.md`

2. **Go to Netlify**
   - Visit [app.netlify.com](https://app.netlify.com)
   - Sign up with email, GitHub, or GitLab (free)

3. **Deploy**
   - Look for the drag & drop area at the bottom of the page
   - Drag your entire `resume` folder onto the page
   - Wait 10-30 seconds...
   - **Your site is live!** 🎉

4. **Get Your URL**
   - Netlify gives you a URL like: `random-name-123456.netlify.app`
   - Click "Domain settings" to customize it to: `ashmit-paul.netlify.app`

---

## 🔄 Method 2: GitHub + Netlify (Recommended for Updates)

This method auto-deploys when you push to GitHub!

### Step 1: Push to GitHub

```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Resume website"

# Create main branch
git branch -M main

# Add your GitHub repository (create it first on github.com)
git remote add origin https://github.com/ashmit-tech/resume.git

# Push
git push -u origin main
```

### Step 2: Connect Netlify to GitHub

1. Go to [app.netlify.com](https://app.netlify.com)
2. Click **"Add new site"** → **"Import an existing project"**
3. Choose **"GitHub"**
4. Authorize Netlify to access your repos
5. Select your `resume` repository
6. Netlify will auto-detect settings from `netlify.toml`
7. Click **"Deploy site"**

### Step 3: Done!

- Your site deploys automatically
- Every time you push to GitHub, Netlify rebuilds your site
- Changes go live in ~30 seconds

---

## 🎨 Customize Your Domain

### Free Netlify Subdomain

1. Go to **Site settings** → **Domain management**
2. Click **"Options"** → **"Edit site name"**
3. Change to: `ashmit-paul` (if available)
4. Your URL becomes: `ashmit-paul.netlify.app`

### Custom Domain (Optional - Costs ~$10/year)

1. **Buy a domain:**
   - [Namecheap](https://www.namecheap.com/) - ~$9/year for .com
   - [Google Domains](https://domains.google.com/)
   - [GoDaddy](https://www.godaddy.com/)

2. **Connect to Netlify:**
   - In Netlify: **Domain settings** → **Add custom domain**
   - Enter your domain (e.g., `ashmitpaul.com`)
   - Follow DNS setup instructions
   - Netlify provides free HTTPS automatically!

---

## 📱 Testing Your Live Site

Once deployed, test:

✅ All links work (LinkedIn, GitHub, Email)  
✅ Download Resume button works  
✅ Mobile responsiveness (open on phone)  
✅ Smooth scrolling navigation  
✅ All sections display correctly  

---

## 🔄 Making Updates

### If Using Drag & Drop Method:

1. Edit files locally
2. Drag entire folder to Netlify again
3. It will update your existing site

### If Using GitHub Method:

```bash
# Make your changes in files
# Then:

git add .
git commit -m "Update project description"
git push

# Site auto-updates in 30 seconds!
```

---

## 🛠️ Troubleshooting

### Issue: Download Resume button doesn't work

**Solution:**
- Make sure `resume.pdf` exists in your project root
- Re-upload/re-deploy with the PDF included
- Check file name is exactly `resume.pdf` (lowercase)

### Issue: Site looks broken

**Solution:**
- Make sure you uploaded ALL files:
  - `index.html`
  - `styles.css`
  - `script.js`
  - `resume.pdf`
  - `netlify.toml`
- Clear browser cache (`Ctrl+Shift+R`)
- Check browser console for errors (`F12`)

### Issue: Changes not showing

**Solution:**
- Wait 1-2 minutes for Netlify to build
- Hard refresh: `Ctrl+Shift+R` (Windows) or `Cmd+Shift+R` (Mac)
- Check Netlify dashboard for deployment status

### Issue: Can't connect custom domain

**Solution:**
- Wait 24-48 hours for DNS propagation
- Double-check DNS records in domain provider
- Use Netlify's DNS for easier setup

---

## 📊 Adding Analytics (Optional)

Track visitors to your site:

### Google Analytics (Free)

1. Go to [analytics.google.com](https://analytics.google.com)
2. Create account and property
3. Get tracking ID
4. Add to `index.html` before `</head>`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Netlify Analytics (Paid - $9/month)

- Built-in analytics
- No tracking code needed
- More accurate than Google Analytics
- Enable in Netlify dashboard

---

## 🎯 Next Steps After Deployment

1. **Share your link:**
   - Add to LinkedIn profile
   - Include in job applications
   - Share on Twitter/social media

2. **Test everything:**
   - Open on different devices
   - Ask friends to review
   - Check all links work

3. **Keep updating:**
   - Add new projects as you build them
   - Update skills as you learn
   - Keep content fresh

4. **Set up custom domain** (optional but professional)

5. **Monitor performance:**
   - Check Netlify analytics
   - See which sections get most attention
   - Optimize based on feedback

---

## 🆘 Need Help?

- **Netlify Docs:** [docs.netlify.com](https://docs.netlify.com/)
- **Netlify Support:** [answers.netlify.com](https://answers.netlify.com/)
- **Your contact:** Paulashmit2003@gmail.com

---

## 🎉 You're All Set!

Your professional resume site is now live and accessible worldwide. Good luck with your internship search! 🚀

**Example URL:** `https://ashmit-paul.netlify.app`

---

**Deployment Checklist:**
- [ ] Created resume.pdf
- [ ] Tested site locally
- [ ] Created Netlify account
- [ ] Deployed site
- [ ] Customized domain name
- [ ] Tested all links on live site
- [ ] Shared URL on LinkedIn
- [ ] Added to job applications

**You're ready to get that AI Engineering internship! 💪**
