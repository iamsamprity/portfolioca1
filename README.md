# Personal Portfolio - Samprity Tarafdar

A fully responsive, modern, and high-performance personal portfolio website focusing on AI, Cybersecurity, and Software Development. Built completely with HTML, Tailwind CSS (via CDN for simplicity), and Vanilla JavaScript.

## Features

- **Dark Mode Script Theme:** Deep space aesthetic with neon blue/purple gradients and glassmorphism.
- **Typing Animation:** Dynamic text effect showcasing different roles.
- **Scroll Animations:** Smooth reveal effects on scroll and animated skill bars.
- **Fully Responsive:** Beautifully designed on both desktop and mobile layouts.
- **Interactive Contact Form:** Set up to connect directly with Formspree.

## Folder Structure

```text
/
├── index.html     # Main structural layout & content
├── style.css      # Custom styling, animations, and glassmorphism utilities
├── script.js      # Interaction logic (typing, reveal on scroll, mobile nav)
└── README.md
```

## How to View Locally

Simply open the `index.html` file in any modern web browser. No local development server or Node.js environment is required.

## Deployment Instructions

### Deploy to Netlify (Recommended)
1. Sign up/Log in to [Netlify](https://app.netlify.com/).
2. Drag and drop this folder (`portfolio`) directly into the "Sites" tab in the Netlify dashboard.
3. Your site will instantly be deployed!

### Deploy to Vercel
1. Sign up/Log in to [Vercel](https://vercel.com).
2. Click "Add New" > "Project".
3. Upload this folder. Vercel will automatically detect it as a static deployment and publish it.

### Deploy to GitHub Pages
1. Push this folder to a new repository on GitHub named `yourusername.github.io`.
2. Navigate to Settings > Pages, and select your main branch.
3. Your portfolio will be live at `https://yourusername.github.io`.

## Customization

- **Resume Highlights/Links:** Update the "Download Resume" link inside `index.html` (search for `fa-download`) to point to your actual PDF file link.
- **Contact Form:** The form uses a placeholder `formspree.io` link. Go to [Formspree](https://formspree.io/), create a new free form to get your endpoint URL, and replace `action="https://formspree.io/f/moqqaqoo"` in `index.html`.
