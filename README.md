# Portfolio Website

A modern, responsive portfolio website inspired by professional portfolio designs. Features smooth animations, interactive elements, and a clean layout perfect for showcasing your skills, experience, and projects.

## 🌟 Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Modern UI**: Clean and professional design with smooth animations
- **Single Page Application**: Smooth scrolling navigation between sections
- **Interactive Elements**: Hover effects, parallax scrolling, and animated cards
- **Contact Form**: Built-in contact form for easy communication
- **Gallery Page**: Separate gallery page for showcasing photos
- **Social Media Integration**: Links to all your social profiles

## 📁 Project Structure

```
portfolio-website/
├── index.html          # Main portfolio page
├── gallery.html        # Gallery page
├── style.css          # Main stylesheet with animations
├── script.js          # Interactive JavaScript features
├── assets/
│   ├── img/           # Image assets
│   │   ├── profile.jpg      # Hero profile picture
│   │   ├── about.jpg        # About section image
│   │   ├── company1-4.png   # Company logos
│   │   ├── project1-3.jpg   # Project images
│   │   └── gallery1-6.jpg   # Gallery images
│   └── resume.pdf     # Your resume file
└── README.md          # This file
```

## 🚀 Getting Started

### 1. Customize Your Content

Open `index.html` and replace the following placeholders with your information:

- **Name**: Replace "Your Name" and "YourName" with your actual name
- **Title**: Update "Systems Test Engineer" to your job title
- **About**: Edit the about section with your description
- **Skills**: Modify the skills section with your technologies
- **Experience**: Update work experience with your positions
- **Projects**: Add your projects with descriptions
- **Education**: Fill in your educational background
- **Social Links**: Update social media URLs (GitHub, LinkedIn, etc.)

### 2. Add Your Images

Place the following images in the `assets/img/` folder:

**Required Images:**
- `profile.jpg` - Your professional profile photo (350x350px recommended)
- `about.jpg` - About section image
- `company1.png` to `company4.png` - Company/organization logos
- `project1.jpg` to `project3.jpg` - Project screenshots or mockups
- `gallery1.jpg` to `gallery6.jpg` - Gallery photos (for gallery.html)

**Recommended Image Sizes:**
- Profile: 350x350px (square, will be displayed as circle)
- About: 400x500px (portrait)
- Projects: 600x400px (landscape)
- Gallery: 800x600px or larger

### 3. Add Your Resume

Place your resume PDF file in `assets/` folder and name it `resume.pdf`, or update the link in index.html:

```html
<a href="assets/your-resume-name.pdf" class="btn btn-secondary" target="_blank">Resume</a>
```

### 4. Customize Colors (Optional)

To change the color scheme, edit the CSS variables in `style.css`:

```css
:root {
    --primary-color: #2563eb;      /* Main brand color */
    --secondary-color: #1e40af;    /* Secondary brand color */
    --accent-color: #3b82f6;       /* Accent color */
    /* ... other colors */
}
```

### 5. Update Hero Gradient (Optional)

To change the hero section gradient in `style.css`:

```css
.hero {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

## 🌐 Deployment

### Option 1: GitHub Pages

1. Create a GitHub repository
2. Upload all files to the repository
3. Go to Settings → Pages
4. Select the branch (usually `main`) and root folder
5. Click Save - your site will be live at `https://yourusername.github.io/repository-name`

### Option 2: Netlify

1. Create a free account at [Netlify](https://www.netlify.com/)
2. Drag and drop your project folder
3. Your site will be instantly deployed with a custom URL

### Option 3: Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in your project directory
3. Follow the prompts to deploy

### Option 4: Local Testing

Simply open `index.html` in your web browser to test locally.

## 📝 Sections Overview

### Home/Hero
- Large hero section with profile picture
- Name, title, and tagline
- Call-to-action buttons

### About
- Professional summary
- Additional image
- Link to gallery

### Skills
- Grid of technology icons
- Hover animations
- Links to projects

### Experience
- Timeline layout
- Company logos
- Job descriptions with dates

### Projects
- Project cards with images
- Technology stack icons
- Links to live projects

### Education
- Educational background
- Degrees and certifications
- Dates and locations

### Contact
- Contact form
- Social media links
- Email integration (requires backend setup)

## 🛠️ Customization Tips

### Adding More Skills

In `index.html`, add more skill cards:

```html
<div class="skill-card">
    <i class="fab fa-icon-name skill-icon"></i>
    <h3>Skill Name</h3>
</div>
```

Find icons at [Font Awesome](https://fontawesome.com/icons)

### Adding More Projects

Copy and paste a project card block and update the content:

```html
<div class="project-card">
    <div class="project-image">
        <img src="assets/img/project-new.jpg" alt="Project Name">
    </div>
    <div class="project-content">
        <h3>Project Name</h3>
        <p>Description...</p>
        <div class="project-tech">
            <!-- Add technology icons -->
        </div>
        <a href="#" class="btn btn-project">Visit Project</a>
    </div>
</div>
```

### Contact Form Backend

The contact form currently only shows an alert. To make it functional, you need to:

1. Use a service like [Formspree](https://formspree.io/) or [EmailJS](https://www.emailjs.com/)
2. Or implement your own backend (Node.js, PHP, etc.)
3. Update the form handling in `script.js`

Example with Formspree:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <!-- form fields -->
</form>
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 License

This project is free to use for personal and commercial purposes. Attribution is appreciated but not required.

## 🤝 Contributing

Feel free to fork this project and customize it for your needs!

## 📧 Contact

For questions or support, please reach out through the contact form on the website.

---

**Built with HTML, CSS, and JavaScript**

Enjoy your new portfolio website! 🎉
