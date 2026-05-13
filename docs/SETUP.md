# Photography Blog - Setup Guide

## Quick Start

### Prerequisites
- Web browser (Chrome, Firefox, Safari, Edge)
- Text editor (VSCode, Sublime, etc.) - optional
- Python (for local server) - optional

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Bsreddy45/photography-blog.git
   cd photography-blog
   ```

2. **Open locally**
   - Option 1: Double-click `index.html` to open in browser
   - Option 2: Use local server
     ```bash
     python -m http.server 8000
     # Visit http://localhost:8000
     ```

3. **Start developing**
   - Edit HTML files to change structure
   - Modify CSS files in `css/` for styling
   - Update JavaScript in `js/` for functionality

## File Structure

```
photography-blog/
├── index.html              # Main HTML file
├── css/
│   ├── styles.css         # Main stylesheet
│   ├── animations.css     # Animation keyframes
│   └── responsive.css     # Media queries
├── js/
│   ├── data.js            # Photographer and gallery data
│   ├── utils.js           # Utility functions
│   ├── carousel.js        # Carousel logic
│   ├── gallery.js         # Gallery and lightbox logic
│   └── script.js          # Main initialization script
└── docs/
    ├── README.md          # Project documentation
    ├── CONTRIBUTING.md    # Contributing guidelines
    └── SETUP.md           # This file
```

## Configuration

### Customizing Photographers

Edit `js/data.js` to add/modify photographers:

```javascript
const photographers = [
    {
        id: 1,
        name: "Your Name",
        title: "Your Title",
        description: "Short description",
        image: "image-url",
        followers: 10000,
        projects: 100,
        experience: 5,
        bio: "Longer biography...",
        website: "https://yourwebsite.com",
        instagram: "@yourinsta",
        lifestyle: [
            {
                image: "image-url",
                title: "Activity",
                description: "Description"
            }
        ]
    }
];
```

### Adding Gallery Images

Edit `js/data.js` to add gallery items:

```javascript
const gallery = [
    {
        id: 13,
        title: "Photo Title",
        photographer: "Photographer Name",
        category: "portrait", // portrait, landscape, lifestyle, travel
        image: "image-url",
        description: "Photo description"
    }
];
```

### Changing Colors

Edit `css/styles.css` CSS variables:

```css
:root {
    --primary-color: #ff6b6b;      /* Main color */
    --secondary-color: #4ecdc4;    /* Accent color */
    --dark-color: #2c3e50;         /* Text color */
    --light-color: #ecf0f1;        /* Background */
}
```

## Features

### Photographer Carousel
- Auto-rotates every 5 seconds
- Manual navigation with buttons
- Click photographer to view featured profile
- Dot indicators show current position
- Pauses on hover

### Gallery Features
- 5 category filters
- Hover effects
- Click image to open lightbox
- Search functionality available

### Lightbox Controls
- **Arrow Keys** - Navigate images
- **Escape** - Close viewer
- **Mouse Buttons** - Navigate with arrows
- **Click Outside** - Close viewer

### Responsive Design
- Automatic mobile layout
- Hamburger menu on small screens
- Touch-friendly buttons
- Optimized images

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| ← | Previous image (lightbox) |
| → | Next image (lightbox) |
| Esc | Close lightbox |
| # | Jump to section |

## Browser Compatibility

| Browser | Version | Status |
|---------|---------|--------|
| Chrome | Latest | ✅ Full support |
| Firefox | Latest | ✅ Full support |
| Safari | Latest | ✅ Full support |
| Edge | Latest | ✅ Full support |
| IE 11 | N/A | ❌ Not supported |

## Local Development

### Using Python Server
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then visit `http://localhost:8000`

### Using Node.js
```bash
# Install http-server
npm install -g http-server

# Run server
http-server
```

### Using Live Server (VSCode)
- Install "Live Server" extension
- Right-click `index.html`
- Select "Open with Live Server"

## Customization Tips

### Change Carousel Interval
In `js/carousel.js`, change this line:
```javascript
autoRotateInterval = setInterval(() => {
    nextPhotographer();
}, 5000); // Change 5000 to your desired milliseconds
```

### Add More Sections
1. Add HTML in `index.html`
2. Add CSS in `css/styles.css`
3. Add JavaScript in appropriate `js/` file
4. Update navigation links

### Modify Animations
Edit animation speeds in `css/animations.css` or `css/responsive.css`

## Deployment

### GitHub Pages
1. Push to `main` branch
2. Go to repository settings
3. Enable GitHub Pages
4. Select `main` branch as source

### Other Hosting
- Upload all files to your server
- Ensure file structure is maintained
- Test all links and images

## Troubleshooting

### Images Not Loading
- Check image URLs are correct
- Ensure images are accessible
- Use full URLs (starting with http/https)

### Carousel Not Working
- Check console for errors (F12)
- Verify `js/data.js` is loaded
- Check photographer data format

### Lightbox Not Opening
- Click on actual image, not overlay
- Check image URL is valid
- Verify lightbox HTML is in `index.html`

### Mobile Menu Not Working
- Check hamburger HTML is present
- Verify JavaScript is loaded
- Test touch events

## Performance Tips

1. **Use optimized images**
   - Compress before uploading
   - Use modern formats (WebP)
   - Lazy load with `loading="lazy"`

2. **Minimize CSS/JS**
   - Use production builds
   - Remove unused code
   - Combine files if needed

3. **Cache strategy**
   - Use browser caching
   - Serve from CDN
   - Implement service workers

## Security

- Don't expose sensitive data in HTML
- Validate form inputs
- Use HTTPS for deployment
- Keep dependencies updated

## Support & Help

- Check GitHub Issues
- Review documentation
- Test on multiple browsers
- Check browser console for errors

---

**Need More Help?**
- Visit: https://github.com/Bsreddy45/photography-blog
- Create an issue for bugs
- Check discussions for questions

**Happy Developing!** 📸
