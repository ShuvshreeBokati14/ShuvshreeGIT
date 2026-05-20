# Personal Portfolio Website

A modern, responsive portfolio website built with Bootstrap 5 and custom CSS.

## 📁 Project Structure

```
├── index.html              # Home page
├── about.html             # About page with experience and certifications
├── portfolio.html         # Portfolio/Projects page with filtering
├── services.html          # Services and pricing page
├── contact.html           # Contact form page
├── assets/
│   ├── css/
│   │   └── style.css      # Custom styles and Bootstrap overrides
│   └── images/            # Placeholder for your images
└── README.md             # This file
```

## 🚀 Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Built with Bootstrap 5 and custom CSS with animations
- **Multiple Pages**:
  - Home page with hero section and featured projects
  - About page with experience, skills, and education
  - Portfolio page with project filtering
  - Services page with pricing plans
  - Contact page with contact form
- **Professional Styling**: Custom color scheme and smooth transitions
- **Font Awesome Icons**: Beautiful icons throughout the site
- **Bootstrap 5**: Latest Bootstrap version for responsive components

## 🎨 Color Scheme

- **Primary**: #667eea (Purple-Blue)
- **Secondary**: #764ba2 (Purple)
- **Accent**: #f093fb (Pink)
- **Dark Background**: #0f172a
- **Light Background**: #f8f9fa

## 📝 How to Customize

### 1. **Replace Text Content**
   - Open each `.html` file and replace placeholder text with your information
   - Change "John Doe" to your name throughout the files
   - Update contact information (email, phone, location)

### 2. **Add Your Images**
   - Place your images in `assets/images/` folder
   - Replace placeholder image URLs (via.placeholder.com) with your actual image paths
   - For profile photo on about page, use: `<img src="assets/images/your-image.jpg" alt="Your Name">`

### 3. **Update Social Links**
   - Update social media links in footer and contact page
   - Change URLs in the social links section to your profiles

### 4. **Modify Colors**
   - Edit CSS variables in `assets/css/style.css`:
     ```css
     :root {
         --primary-color: #667eea;
         --secondary-color: #764ba2;
         --accent-color: #f093fb;
     }
     ```

### 5. **Add Portfolio Projects**
   - Add more projects in `portfolio.html` following the existing structure
   - Update project categories for filtering functionality

### 6. **Update Skills & Services**
   - Modify the skills list in `about.html`
   - Add/remove services in `services.html`
   - Update pricing plans as needed

## 🔗 External Libraries Used

- **Bootstrap 5**: https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/
- **Font Awesome 6**: https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/

## 📸 Placeholder Images

Currently using `via.placeholder.com` for placeholder images. Replace these URLs with your actual image paths:
- Change `https://via.placeholder.com/400x250/...` to `assets/images/your-image.jpg`

## 💻 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📱 Responsive Breakpoints

- **Desktop**: 1024px and above
- **Tablet**: 768px - 1023px
- **Mobile**: Below 768px

## 🎯 SEO Tips

1. Update the `<title>` tag on each page
2. Add `<meta name="description">` tags
3. Update og tags for social sharing
4. Create a sitemap.xml
5. Submit to search engines

## 🔧 Form Handling

The contact form currently shows a message on submit. To make it functional:
1. Set up a backend service (Node.js, PHP, Python, etc.)
2. Update the form action or add an API call in JavaScript
3. Process and store form submissions

## 📧 Contact Form Enhancement

To send emails from the form, you'll need:
1. A backend service or third-party service (Formspree, EmailJS, Netlify Forms, etc.)
2. Update the form handling JavaScript

Example with Formspree:
```html
<form action="https://formspree.io/f/YOUR-FORM-ID" method="POST">
  <!-- form fields -->
</form>
```

## 📄 License

This portfolio template is free to use and customize for your personal use.

## 💡 Tips

- Keep images optimized for web (compressed and appropriate sizes)
- Ensure all links work correctly before publishing
- Test on multiple devices
- Add Google Analytics for tracking
- Consider adding a blog section if needed
- Implement dark mode toggle if desired

## 🚀 Deployment

Deploy to:
- Netlify
- Vercel
- GitHub Pages
- Traditional web hosting (Apache, Nginx)
- Any web server that supports static HTML

---

**Happy coding! Good luck with your portfolio! 🎉**
