# How to Create Your Resume PDF

Your website has a "Download Resume" button that links to `resume.pdf`. Here's how to create it:

## ✅ Recommended Method: Print from resume-print.html

1. **Open the resume-print.html file** in your browser:
   - Double-click `resume-print.html` in your project folder
   - OR right-click and select "Open with" → Your browser

2. **Click the blue "Print / Save as PDF" button** in the top right
   - OR press `Ctrl+P` (Windows) or `Cmd+P` (Mac)

3. **In the print dialog:**
   - **Destination:** Select "Save as PDF"
   - **Layout:** Portrait
   - **Margins:** Default or None
   - **Background graphics:** Enabled (to keep colors)

4. **Save the file:**
   - Name it exactly: `resume.pdf`
   - Save it in your project root folder (same folder as index.html)

5. **Done!** Your "Download Resume" button will now work.

---

## Alternative Method 1: Use Online Resume Builders

If you want a more polished design:

1. **Canva** (Recommended - Free)
   - Go to [canva.com/resumes](https://www.canva.com/resumes/)
   - Choose a template
   - Fill in your information (use the content from resume-print.html)
   - Download as PDF
   - Rename to `resume.pdf`

2. **Resume.io**
   - Go to [resume.io](https://resume.io/)
   - Create account (free)
   - Build resume with their templates
   - Download as PDF

3. **Novoresume**
   - Go to [novoresume.com](https://novoresume.com/)
   - Similar to Resume.io

---

## Alternative Method 2: Google Docs / Microsoft Word

1. Create your resume in Google Docs or Word
2. Use content from `resume-print.html` as a guide
3. Export/Download as PDF
4. Rename to `resume.pdf`
5. Place in project root folder

---

## Important Notes

- ✅ File name must be exactly `resume.pdf` (lowercase, no spaces)
- ✅ Place it in the project root folder (same level as index.html)
- ✅ File should be under 2MB for fast loading
- ✅ Test the download button before deploying

---

## Can't Create PDF Right Now?

No problem! You have two options:

### Option 1: Remove the Download Button Temporarily

Open `index.html` and find this line (around line 28):

```html
<a href="resume.pdf" class="btn btn-secondary" download>Download Resume</a>
```

Change it to link to LinkedIn instead:

```html
<a href="https://www.linkedin.com/in/ashmit-paul-6081a521b" target="_blank" class="btn btn-secondary">View LinkedIn</a>
```

### Option 2: Create a Placeholder

Create a simple text file:
1. Open Notepad
2. Type: "Resume available upon request. Contact: Paulashmit2003@gmail.com"
3. Save as `resume.txt`
4. Then print that page to PDF as `resume.pdf`

---

## Need Help?

If you have issues:
1. Make sure the PDF is in the correct folder
2. Check the file name is exactly `resume.pdf`
3. Try opening the HTML file directly in browser first
4. Clear browser cache and try again

---

**Quick Checklist:**
- [ ] Created resume.pdf
- [ ] Placed in project root folder  
- [ ] Tested download button locally
- [ ] File is under 2MB
- [ ] Ready to deploy!
