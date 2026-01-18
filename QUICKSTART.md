# Quick Start Guide

## 🚀 Get Started in 3 Steps

### 1. Install Dependencies
```bash
npm install
```

### 2. Add Your Images
Before running the dev server, add these images to `public/images/`:
- `profile.jpg` - Your profile picture
- `project-1.jpg` through `project-6.jpg` - Project screenshots

**Quick placeholder option:** Use placeholder services temporarily:
- Profile: `https://via.placeholder.com/512x512`
- Projects: `https://via.placeholder.com/800x600`

### 3. Customize Content
1. **Update personal info:**
   - `src/components/Hero.astro` - Name and title
   - `src/components/About.astro` - Bio and skills
   - `src/components/Contact.astro` - Email and social links
   - `src/components/Navigation.astro` - Site name

2. **Add your resume:**
   - Put your resume PDF in the `public/` folder as `resume.pdf`
   - Make sure it's a PDF format and under 10MB
   - The system will both email it and allow direct download

3. **Set up email delivery (optional but recommended):**
   - Create free EmailJS account at emailjs.com
   - Set up email service and template
   - Update credentials in `src/components/ResumeDownload.astro`
   - Without this, visitors can still download but won't receive email

3. **Add your projects:**
   - Edit `src/data/projects.js` with your actual projects

4. **Match Figma design:**
   - Update colors in `tailwind.config.mjs` (get hex codes from Figma)
   - Adjust spacing/padding in component classes
   - Update typography if needed

### 4. Run Development Server
```bash
npm run dev
```

Visit `http://localhost:4321`

### 5. Build & Deploy
```bash
npm run build
```

Deploy the `dist/` folder to Vercel (see README.md for details).

## 🎨 Matching Your Figma Design

1. **Open Figma** → Select elements → Use "Inspect" panel
2. **Copy exact values:**
   - Colors (hex codes) → Update `tailwind.config.mjs`
   - Spacing (px values) → Convert to Tailwind classes
   - Typography (font, size, weight) → Update component classes
3. **Test responsiveness** at: 320px, 768px, 1024px, 1280px

## 📝 Important Notes

- All images should be optimized (use Squoosh or TinyPNG)
- Replace placeholder text with your actual content
- Update all links (email, GitHub, LinkedIn, Twitter)
- Test accessibility with keyboard navigation
- Verify all sections are visible and properly spaced
