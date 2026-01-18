# Portfolio Website

A modern, responsive portfolio website built with **Astro** and **Tailwind CSS**. This static site is optimized for performance, accessibility, and SEO.

## Features

- 🚀 **Fast & Lightweight** - Built with Astro for optimal performance
- 📱 **Fully Responsive** - Mobile-first design that works on all devices
- ♿ **Accessible** - Semantic HTML and ARIA labels for screen readers
- 🎨 **Modern Design** - Clean, professional UI with Tailwind CSS
- 🔍 **SEO Optimized** - Proper meta tags and semantic structure
- ⚡ **Static Site** - No backend required, deploy anywhere
- 📄 **Resume Download** - Email subscription required for resume download

## Project Structure

```
├── public/
│   ├── images/          # Place your images here
│   └── resume.pdf       # Your resume PDF file
├── src/
│   ├── components/
│   │   ├── Layout.astro
│   │   ├── Hero.astro
│   │   ├── About.astro
│   │   ├── ResumeDownload.astro  # Resume download section
│   │   ├── Projects.astro
│   │   └── Contact.astro
│   ├── data/
│   │   └── projects.js  # Project data
│   └── pages/
│       └── index.astro  # Main page
├── astro.config.mjs
├── tailwind.config.mjs
└── package.json
```

## Getting Started

### Prerequisites

- Node.js 18+ and npm (or yarn/pnpm)

### Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Add your images:**
   - Place your profile picture at `public/images/profile.jpg`
   - Add project images to `public/images/` (project-1.jpg, project-2.jpg, etc.)
   - Add a favicon at `public/favicon.svg`

3. **Add your resume:**
   - Replace `public/resume.pdf` with your actual resume PDF file
   - Make sure the filename matches what's referenced in the download link

4. **Customize content:**
   - Update `src/data/projects.js` with your projects
   - Edit component files to update text, links, and information
   - Modify `tailwind.config.mjs` to match your Figma design colors

### Development

Start the development server:

```bash
npm run dev
```

Visit `http://localhost:4321` to preview your site.

### Build

Build for production:

```bash
npm run build
```

The output will be in the `dist/` directory.

### Preview Production Build

Preview the production build locally:

```bash
npm run preview
```

## Resume Download Feature

The resume download section includes:

- **Email Subscription Form** - Visitors enter their email to receive resume via email AND download
- **Form Validation** - Client-side email validation
- **Email Delivery** - Resume sent as PDF attachment via EmailJS
- **Dual Access** - Both email delivery and direct download
- **Success State** - Shows download link after successful email delivery
- **Accessibility** - Proper ARIA labels and error handling

### Setting Up Email Delivery

To enable resume email delivery, you need to set up EmailJS:

1. **Create EmailJS Account:**
   - Go to [emailjs.com](https://www.emailjs.com/) and create a free account
   - Verify your email address

2. **Set Up Email Service:**
   - In EmailJS dashboard, go to "Email Services"
   - Add a new service (Gmail, Outlook, or any SMTP provider)
   - Follow the setup wizard to connect your email account

3. **Create Email Template:**
   - Go to "Email Templates"
   - Create a new template with these variables:
     - `{{to_email}}` - Recipient's email
     - `{{from_name}}` - Your name (Anurag Tyagi)
     - `{{to_name}}` - Recipient's name
     - `{{message}}` - Custom message
     - `{{reply_to}}` - Your email address

4. **Configure Template:**
   - Subject: "Anurag Tyagi - Resume"
   - Template content: "Hi {{to_name}}, {{message}}"
   - Enable file attachments in template settings

5. **Update Component Credentials:**
   - In `src/components/ResumeDownload.astro`, replace:
     ```javascript
     const EMAILJS_SERVICE_ID = 'YOUR_SERVICE_ID';  // Your service ID
     const EMAILJS_TEMPLATE_ID = 'YOUR_TEMPLATE_ID'; // Your template ID
     const EMAILJS_PUBLIC_KEY = 'YOUR_PUBLIC_KEY';  // Your public key
     ```
   - Find these values in your EmailJS dashboard

6. **Test Email Delivery:**
   - Test with your own email first
   - Make sure attachments are working
   - Check spam folder if emails don't arrive

### Resume File Location

**Put your resume PDF in the `public/` folder:**
- File name: `resume.pdf`
- Path: `public/resume.pdf`
- This file will be both emailed as attachment and available for download

**Resume file requirements:**
- PDF format only
- File size under 10MB (EmailJS limit)
- Clear, professional formatting
- Include your actual resume content

### Alternative Email Services

If EmailJS doesn't work for you, consider:

1. **Formspree + Zapier:**
   - Use Formspree for form handling
   - Connect to Zapier for email delivery with attachments

2. **Netlify Functions:**
   - Deploy to Netlify
   - Use serverless functions to send emails

3. **Custom Backend:**
   - Create your own API endpoint using Node.js/Express
   - Use services like SendGrid or AWS SES for email delivery

## Deployment

This is a static site. You can deploy to Vercel:

1. Create a new project in Vercel connected to this repo.
2. Set the framework to **Astro**.
3. Build command: `npm run build`
4. Output directory: `dist/` (Astro's default).
5. Set any environment variables if needed (for email service integration).

## Customization

### Colors

Update colors in `tailwind.config.mjs` to match your Figma design:

```js
colors: {
  primary: {
    // Your primary color palette
  },
  accent: {
    // Your accent color palette
  },
}
```

### Typography

The site uses Inter font by default. To change:

1. Update the font import in `src/components/Layout.astro`
2. Modify `fontFamily` in `tailwind.config.mjs`

### Content

- **Projects:** Edit `src/data/projects.js`
- **About Section:** Update `src/components/About.astro`
- **Resume Section:** Modify `src/components/ResumeDownload.astro`
- **Contact Info:** Edit `src/components/Contact.astro`

### Images

Replace placeholder images:
- Profile: `public/images/profile.jpg` (recommended: 512x512px, square)
- Projects: `public/images/project-1.jpg`, `project-2.jpg`, etc. (recommended: 800x600px, landscape)
- Resume: `public/resume.pdf` (your actual resume PDF)
- Favicon: `public/favicon.svg`

## Performance Tips

- Optimize images before adding them (use tools like [Squoosh](https://squoosh.app/))
- Use WebP format for better compression
- Keep project images under 500KB each
- Consider using Astro's image optimization features

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available under the MIT License.

## Notes

This portfolio template was created to replicate a Figma design. If you notice any discrepancies with your design:

1. **Colors:** Update the Tailwind config with exact hex codes from Figma
2. **Spacing:** Adjust padding/margin classes in components to match Figma values
3. **Typography:** Modify font sizes and weights in component classes
4. **Layout:** Adjust grid/flex layouts to match design specifications

For exact Figma design matching:
- Use Figma's Inspect panel to get exact colors, spacing, and typography
- Update Tailwind classes accordingly
- Test responsiveness at breakpoints: 320px, 768px, 1024px, 1280px
