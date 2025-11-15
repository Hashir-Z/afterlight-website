# AfterLight Website

A modern, responsive, and healing-focused website for AfterLight - a therapeutic tool for grief support.

## Overview

This is a static website designed to be deployed on GitHub Pages. It provides an overview of AfterLight, explaining its purpose as a therapeutic tool for helping people reconnect with cherished memories in a safe, guided environment.

## Features

- **Modern Design**: Clean, gentle aesthetic with soft colors and smooth animations
- **Responsive**: Works beautifully on desktop, tablet, and mobile devices
- **Interactive**: Smooth scrolling, parallax effects, and gentle animations
- **Accessible**: Built with accessibility in mind, including reduced motion support
- **Healing-Focused**: Design and messaging centered on therapeutic use and healing

## Deployment to GitHub Pages

### Option 1: Automatic Deployment (Recommended)

1. Create a new repository on GitHub (e.g., `afterlight-website`)
2. Push this folder's contents to the repository
3. Go to repository Settings → Pages
4. Under "Source", select the branch containing your files (usually `main` or `master`)
5. Select the root folder (`/`)
6. Click Save
7. Your site will be available at `https://[your-username].github.io/afterlight-website/`

### Option 2: Using GitHub Actions

If you want more control, you can set up a GitHub Actions workflow for deployment.

### Option 3: Manual Deployment

1. Create a new repository on GitHub
2. Initialize git in this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/[your-username]/[repo-name].git
   git push -u origin main
   ```
3. Follow steps 3-7 from Option 1

## Local Development

To view the website locally:

1. **Simple HTTP Server (Python)**:
   ```bash
   python -m http.server 8000
   ```
   Then open `http://localhost:8000` in your browser

2. **Node.js (http-server)**:
   ```bash
   npx http-server -p 8000
   ```

3. **VS Code Live Server**: Use the Live Server extension

## File Structure

```
afterlight/
├── index.html      # Main HTML file
├── styles.css      # All styling and animations
├── script.js       # Interactive functionality
└── README.md       # This file
```

## Customization

### Colors

Edit the CSS variables in `styles.css` under `:root` to customize the color scheme:

```css
:root {
    --bg-primary: #FAF9F6;
    --accent-primary: #6B8E9F;
    /* ... other variables */
}
```

### Content

Edit `index.html` to update text, sections, or add new content.

### Animations

Animations are defined in `styles.css`. You can adjust timing, easing, and effects as needed.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Notes

- This is a static website - no backend required
- All animations respect `prefers-reduced-motion` for accessibility
- The design is optimized for the sensitive nature of the content
- Images and additional assets can be added to an `assets/` folder if needed

## License

This website is part of the AfterLight project.
