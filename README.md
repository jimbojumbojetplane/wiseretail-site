# WiseRetail Website - Deployment Instructions

## ✅ Site is Ready to Deploy!

All files have been created in this directory with:
- **Updated hero background**: Blue from WiseRetail logo
- **Updated CTA button**: Orange accent color from logo
- **All 4 brand logos**: Bell, aloSIM, TTC, SIM Shop

---

## File Structure

```
wiseretail-site/
├── index.html          ✅ Created
├── styles.css          ✅ Created (with logo colors)
├── script.js           ✅ Created
├── netlify.toml        ✅ Created
├── README.md           ✅ This file
└── wiseretail-assets/  ✅ Your logos folder
    ├── customcolor_icon_customcolor_background.png (WiseRetail logo)
    ├── bell_logo.png
    ├── alosim_logo.png
    ├── ttc_logo.svg
    └── simshop_logo.svg
```

---

## Deploy to Netlify - 3 Options

### Option 1: Drag & Drop (Easiest - 30 seconds)

1. Open Finder
2. Navigate to: `/Users/jgf/Documents/Sites:Brands/`
3. Drag the entire `wiseretail-site` folder
4. Drop it on: https://app.netlify.com/drop
5. Done! ✅

### Option 2: Netlify CLI

```bash
cd /Users/jgf/Documents/Sites:Brands/wiseretail-site
netlify deploy --prod
```

### Option 3: Git + Netlify (Best for ongoing updates)

```bash
cd /Users/jgf/Documents/Sites:Brands/wiseretail-site
git init
git add .
git commit -m "Initial WiseRetail site"
git remote add origin YOUR_GITHUB_REPO
git push -u origin main

# Then connect in Netlify dashboard
```

---

## What's Been Updated

### Colors (from your logo):
- **Hero background**: `#00A4E4` → `#0077B6` (blue gradient)
- **Get Started button**: `#FF6B35` (orange accent)
- **Primary color**: `#1a4d6d` (deep blue)
- **Secondary color**: `#00A4E4` (bright blue)

### Brand Logos:
- ✅ Bell Mobility
- ✅ aloSIM
- ✅ TTC (Toronto Transit)
- ✅ SIM Shop

### Features:
- ✅ Responsive mobile design
- ✅ Smooth scrolling
- ✅ Contact form (Netlify Forms)
- ✅ Animated case studies
- ✅ Mobile hamburger menu

---

## Test Locally (Optional)

```bash
cd /Users/jgf/Documents/Sites:Brands/wiseretail-site
python3 -m http.server 8000

# Open browser to: http://localhost:8000
```

---

## After Deployment

1. **Test the contact form** - Submit a test message
2. **Check mobile view** - Resize browser
3. **Verify all logos display** - Should show 4 brand logos
4. **Test navigation** - Click menu items

---

## Custom Domain Setup

Once deployed, to use wiseretail.io:

1. Go to Netlify Dashboard → Domain Settings
2. Add custom domain: `wiseretail.io`
3. Update DNS records (Netlify will show you)
4. SSL certificate is automatic

---

## AI Editing Ready! 🤖

Now you can use AI to modify:
- "Add a services page"
- "Create a team section"
- "Change the color scheme"
- "Add a blog"

All files are standard HTML/CSS/JS - fully AI-editable!

---

## Support

Site is production-ready. Just drag and drop to Netlify!
