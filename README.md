# Anniversary Website

A romantic 3-year anniversary website featuring an interactive experience with a love story message, photo slideshow, and surprise reveal.

## Features

- **Start Screen**: Welcome screen with an interactive start button
- **Love Story Section**: Personalized romantic message display
- **Photo Slideshow**: Interactive gallery with navigation controls
- **Surprise Reveal**: Interactive choice buttons with surprise content
- **Responsive Design**: Works on mobile, tablet, and desktop devices
- **Blue Theme**: Cohesive blue color palette throughout

## Prerequisites

- A modern web browser (Chrome, Firefox, Safari, or Edge - latest version)
- No server or build tools required

## How to Use

1. Open `index.html` in your web browser by double-clicking the file or dragging it into your browser window
2. Click the "START" button to begin the anniversary experience
3. Navigate through the sections using the "Continue" buttons
4. Use the Previous/Next buttons to browse through photos in the slideshow
5. Make your choice in the surprise reveal section!

## Customization

### Personalizing the Love Story Message

1. Open `index.html` in a text editor
2. Find the `<section id="love-story">` section
3. Edit the text inside `<p class="story-text">` with your personal message

### Adding Your Photos

1. Place your photos in the `images/` folder
2. Name them as: `photo1.jpg`, `photo2.jpg`, `photo3.jpg`, `photo4.jpg`, `photo5.jpg`
3. You can add more photos by updating the JavaScript array in the `<script>` section
4. Recommended image size: Max 1920px width, JPEG format at 80-85% quality

### Customizing the Surprise Message

1. Open `index.html` in a text editor
2. Find the `<section id="surprise">` section
3. Edit the text inside `<p class="reveal-message">` with your personal surprise message
4. Modify the question in `<p class="surprise-question">` if desired

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Deployment

### Local Viewing
Simply open `index.html` in a web browser.

### Web Hosting
Upload all files to any static web hosting service:
- GitHub Pages
- Netlify
- Vercel
- Traditional web hosting (via FTP)

Ensure the folder structure is maintained:
```
├── index.html
├── images/
│   ├── photo1.jpg
│   ├── photo2.jpg
│   └── ...
└── README.md
```

## Technical Details

- **Built with**: HTML5, CSS3, Vanilla JavaScript
- **No dependencies**: Zero external libraries or frameworks
- **Single file**: All CSS and JavaScript embedded in `index.html`
- **Responsive**: Mobile-first responsive design
- **Accessible**: Keyboard navigation and ARIA labels

## Credits

Created with love as a 3-year anniversary gift 💙
