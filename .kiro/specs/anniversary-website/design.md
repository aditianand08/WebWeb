# Design Document

## Overview

The anniversary website is a single-page web application designed as a romantic 3-year anniversary gift. The application delivers an interactive, emotionally engaging experience through a carefully orchestrated sequence of content: a welcoming start screen, personalized love story message, photo slideshow, and surprise reveal mechanism.

### Core Design Philosophy

The design emphasizes emotional impact through simplicity and intentionality. Rather than overwhelming with features, the application creates moments of connection through:

- **Staged revelation**: Content unfolds progressively, treating each section as a distinct moment
- **Blue-centric aesthetics**: A cohesive color palette centered on blue tones creates visual harmony and personal connection
- **Smooth interactions**: Polished transitions and animations convey care and attention to detail
- **Responsive elegance**: The experience adapts seamlessly across devices without compromising visual quality

### Technology Stack

- **HTML5**: Semantic markup for content structure
- **CSS3**: Custom styling with CSS Grid, Flexbox, transitions, and animations
- **Vanilla JavaScript**: DOM manipulation, event handling, and slideshow logic
- **No external frameworks**: Zero dependencies for simplicity, control, and fast load times

This stack choice prioritizes simplicity, full control over styling and behavior, and minimal loading overhead. The website consists of a single HTML file with embedded CSS and JavaScript, making deployment trivial (can be hosted on any static file server or opened directly in a browser).

## Architecture

### Application Structure

The application follows a **single-page architecture** with section-based content organization:

```
anniversary-website/
├── index.html              # Main application file
├── images/                 # Photo slideshow assets
│   ├── photo1.jpg
│   ├── photo2.jpg
│   ├── photo3.jpg
│   ├── photo4.jpg
│   └── photo5.jpg
└── README.md              # Deployment instructions
```

### Section-Based Layout

The HTML document is organized into five semantic sections:

1. **Start Screen Section**: Initial landing with start button
2. **Love Story Section**: Personalized romantic message display
3. **Photo Slideshow Section**: Interactive image gallery with navigation
4. **Surprise Reveal Section**: Interactive choice buttons with reveal content
5. **Navigation Section**: Optional section navigation controls

Each section is implemented as a `<section>` element with unique ID, allowing for section-specific styling and JavaScript targeting.

### State Management

The application maintains minimal client-side state:

- **Current slideshow index**: Tracks which photo is currently displayed
- **Section visibility**: Tracks which section is currently active
- **Surprise reveal state**: Tracks whether surprise content has been revealed

State is managed through JavaScript variables and DOM manipulation (adding/removing CSS classes). No localStorage or sessionStorage is required since the experience is intended as a one-time, linear journey.

### CSS Architecture

The CSS is organized into logical layers:

1. **Reset and base styles**: Normalize browser defaults, set box-sizing
2. **CSS custom properties (variables)**: Color palette, spacing scale, timing values
3. **Layout styles**: Grid and flexbox containers for responsive layout
4. **Component styles**: Individual component styling (buttons, cards, slideshow)
5. **Animation definitions**: Keyframe animations and transition definitions
6. **Responsive media queries**: Breakpoint-specific adjustments

### JavaScript Architecture

The JavaScript is structured as an IIFE (Immediately Invoked Function Expression) containing:

- **DOM element references**: Cached references to frequently accessed elements
- **State variables**: Current slideshow index, section state
- **Event handlers**: Click handlers for buttons and navigation
- **Slideshow logic**: Functions for next/previous navigation and image display
- **Section transition logic**: Functions for smooth section transitions
- **Initialization**: DOM ready handler to set up event listeners

## Components and Interfaces

### 1. Start Screen Component

**Purpose**: Provides the initial entry point and sets the tone for the experience.

**Structure**:
```html
<section id="start-screen" class="section active">
  <div class="start-content">
    <h1 class="romantic-title">Happy 3-Year Anniversary</h1>
    <p class="subtitle">A special gift for you</p>
    <button id="start-button" class="btn-primary">START</button>
  </div>
</section>
```

**Styling Approach**:
- Centered content using flexbox
- Large, elegant typography for the title
- Blue gradient background
- Start button with hover/click animations (scale, glow effects)
- Optional floating heart decorations using CSS pseudo-elements

**Behavior**:
- On button click: fade out start screen, fade in love story section
- Transition duration: 500ms with ease-in-out timing

### 2. Love Story Section Component

**Purpose**: Displays personalized romantic message text in a readable, emotionally impactful format.

**Structure**:
```html
<section id="love-story" class="section">
  <div class="story-container">
    <h2 class="section-title">Our Love Story</h2>
    <div class="story-content">
      <p class="story-text">
        [Personalized romantic message content goes here]
      </p>
    </div>
    <button class="btn-next">Continue</button>
  </div>
</section>
```

**Styling Approach**:
- Maximum width constraint (700px) for optimal readability
- Generous line height (1.8) for comfortable reading
- Soft blue background with white/light text
- Typography: elegant serif or modern sans-serif font
- Subtle fade-in animation when section becomes active

**Behavior**:
- Section becomes visible after start button click
- "Continue" button transitions to photo slideshow section

### 3. Photo Slideshow Component

**Purpose**: Displays personal photos in an interactive slideshow format with manual navigation controls.

**Structure**:
```html
<section id="slideshow" class="section">
  <div class="slideshow-container">
    <h2 class="section-title">Our Memories</h2>
    <div class="slideshow-wrapper">
      <button class="nav-btn prev-btn" aria-label="Previous photo">❮</button>
      <div class="slide-display">
        <img id="slideshow-image" src="images/photo1.jpg" alt="Memory 1">
        <div class="slide-counter">
          <span id="current-slide">1</span> / <span id="total-slides">5</span>
        </div>
      </div>
      <button class="nav-btn next-btn" aria-label="Next photo">❯</button>
    </div>
    <button class="btn-next">Continue</button>
  </div>
</section>
```

**Styling Approach**:
- Centered image display with consistent dimensions
- Navigation buttons positioned on left/right sides
- Image container with max-width and auto height (maintains aspect ratio)
- Smooth fade transition between images using CSS opacity transition
- Slide counter displayed below image
- Blue-themed navigation buttons with hover effects

**JavaScript Interface**:
```javascript
// Slideshow state
let currentSlideIndex = 0;
const totalSlides = 5;
const slidePaths = [
  'images/photo1.jpg',
  'images/photo2.jpg',
  'images/photo3.jpg',
  'images/photo4.jpg',
  'images/photo5.jpg'
];

// Functions
function showSlide(index) {
  // Update image src
  // Update counter display
  // Apply fade transition
}

function nextSlide() {
  // Increment index (with wrap-around)
  // Call showSlide()
}

function prevSlide() {
  // Decrement index (with wrap-around)
  // Call showSlide()
}
```

**Behavior**:
- Previous button: Navigate to previous photo (wraps to last if at first)
- Next button: Navigate to next photo (wraps to first if at last)
- Image fade transition: 300ms opacity transition
- Keyboard support (optional enhancement): Arrow keys for navigation

### 4. Surprise Reveal Component

**Purpose**: Provides an interactive choice mechanism that reveals special surprise content.

**Structure**:
```html
<section id="surprise" class="section">
  <div class="surprise-container">
    <h2 class="section-title">One More Thing...</h2>
    <p class="surprise-question">Will you be my forever?</p>
    <div class="choice-buttons">
      <button id="yes-button" class="btn-choice">Yes! 💙</button>
      <button id="no-button" class="btn-choice">No</button>
    </div>
    <div id="surprise-reveal" class="reveal-content hidden">
      <div class="reveal-animation">
        <div class="heart-animation">❤️</div>
        <p class="reveal-message">
          [Special surprise message appears here]
        </p>
      </div>
    </div>
  </div>
</section>
```

**Styling Approach**:
- Choice buttons: Large, prominent, side-by-side layout
- Blue theme applied to "Yes" button (primary action)
- Reveal content initially hidden (opacity: 0, display: none)
- When revealed: fade in with scale animation
- Heart animation: pulse/beat effect using CSS keyframes
- Reveal message: Large, centered, emotionally impactful typography

**Behavior**:
- Yes button click: Hide buttons, reveal surprise content with animation
- No button click: Same behavior (both lead to surprise reveal)
- Reveal animation: Fade in + scale up effect over 600ms
- Heart animation: Continuous pulse using CSS animation

### 5. Navigation System (Optional Enhancement)

**Purpose**: Allows users to revisit previous sections.

**Structure**:
```html
<nav class="section-nav">
  <button class="nav-dot" data-section="start-screen"></button>
  <button class="nav-dot" data-section="love-story"></button>
  <button class="nav-dot" data-section="slideshow"></button>
  <button class="nav-dot" data-section="surprise"></button>
</nav>
```

**Styling Approach**:
- Fixed position at bottom of viewport
- Small circular dots representing each section
- Active section dot highlighted with blue fill
- Hover effects on dots

**Behavior**:
- Click on dot: Transition to corresponding section
- Active section tracking: Update active dot as sections change

## Data Models

### Image Data Structure

The slideshow component relies on a simple array of image paths:

```javascript
const photos = [
  {
    path: 'images/photo1.jpg',
    alt: 'Memory 1',
    caption: 'Optional caption text' // Optional feature
  },
  {
    path: 'images/photo2.jpg',
    alt: 'Memory 2',
    caption: 'Optional caption text'
  },
  // ... additional photos
];
```

**Properties**:
- `path` (string, required): Relative path to image file
- `alt` (string, required): Accessibility description
- `caption` (string, optional): Optional caption text displayed below image

### Section State Model

Section visibility is managed through CSS classes and JavaScript state:

```javascript
const sections = {
  startScreen: {
    id: 'start-screen',
    element: null, // DOM element reference
    active: true
  },
  loveStory: {
    id: 'love-story',
    element: null,
    active: false
  },
  slideshow: {
    id: 'slideshow',
    element: null,
    active: false
  },
  surprise: {
    id: 'surprise',
    element: null,
    active: false
  }
};
```

### Color Palette Model

The blue theme is implemented using CSS custom properties:

```css
:root {
  /* Primary blues */
  --color-primary: #2563eb;        /* Bright blue */
  --color-primary-dark: #1e40af;   /* Darker blue for hover states */
  --color-primary-light: #60a5fa;  /* Light blue for accents */
  
  /* Background blues */
  --color-bg-primary: #eff6ff;     /* Very light blue background */
  --color-bg-secondary: #dbeafe;   /* Slightly darker blue background */
  
  /* Text colors */
  --color-text-primary: #1e3a8a;   /* Dark blue for headings */
  --color-text-secondary: #3b82f6; /* Medium blue for body text */
  --color-text-light: #ffffff;     /* White for text on dark backgrounds */
  
  /* Accent and decorative */
  --color-accent: #f472b6;         /* Pink for hearts and romantic elements */
  --color-shadow: rgba(37, 99, 235, 0.2); /* Blue shadow */
}
```

This model provides:
- Semantic color naming for easy maintenance
- Consistent blue theme across all components
- Easy theme customization by modifying root variables

## Error Handling

### Image Loading Failures

**Problem**: Personal images may fail to load due to incorrect paths, missing files, or network issues.

**Solution**:
```javascript
function handleImageError(imgElement) {
  imgElement.src = 'data:image/svg+xml,...'; // Inline SVG placeholder
  imgElement.alt = 'Image unavailable';
  imgElement.classList.add('image-error');
}

// Apply to slideshow image
document.getElementById('slideshow-image').addEventListener('error', function() {
  handleImageError(this);
});
```

**Fallback Strategy**:
1. Attempt to load image from specified path
2. On error: Replace with inline SVG placeholder (blue heart icon or message)
3. Apply error styling: Grayscale filter or blue tint to indicate issue
4. Log error to console for debugging

### Browser Compatibility Issues

**Problem**: Older browsers may not support CSS Grid, custom properties, or modern JavaScript features.

**Solution**:
- Use feature detection before applying advanced features
- Provide graceful degradation for unsupported features
- Test on modern browsers (Chrome, Firefox, Safari, Edge) last 2 versions
- Accept that IE11 and older browsers may have degraded experience

**Example**:
```javascript
// Check for CSS custom property support
if (!window.CSS || !CSS.supports('color', 'var(--test)')) {
  // Fallback: Use inline styles with hardcoded colors
  document.body.style.backgroundColor = '#eff6ff';
}
```

### JavaScript Disabled

**Problem**: Users may have JavaScript disabled or blocked.

**Solution**:
- Ensure basic HTML structure and CSS styling work without JavaScript
- Display all sections stacked vertically when JavaScript is disabled
- Include `<noscript>` tag with message: "For the best experience, please enable JavaScript"
- Use CSS-only transitions where possible

### Touch Device Support

**Problem**: Mobile devices require touch-friendly interactions.

**Solution**:
- Ensure buttons are minimum 44x44px (iOS touch target recommendation)
- Add touch event listeners in addition to click events
- Implement swipe gestures for slideshow navigation (optional enhancement)
- Test on actual mobile devices, not just browser emulation

**Swipe Implementation**:
```javascript
let touchStartX = 0;
let touchEndX = 0;

slideshowElement.addEventListener('touchstart', (e) => {
  touchStartX = e.changedTouches[0].screenX;
});

slideshowElement.addEventListener('touchend', (e) => {
  touchEndX = e.changedTouches[0].screenX;
  handleSwipe();
});

function handleSwipe() {
  if (touchEndX < touchStartX - 50) nextSlide();  // Swipe left
  if (touchEndX > touchStartX + 50) prevSlide();  // Swipe right
}
```

### Performance Optimization

**Problem**: Large images may cause slow loading or layout shifts.

**Solution**:
1. **Image optimization**: Compress images to web-appropriate sizes (max 1920px width, 80-85% JPEG quality)
2. **Lazy loading**: Load slideshow images only when slideshow section becomes active
3. **Aspect ratio preservation**: Use CSS aspect-ratio property to prevent layout shift
4. **Preloading**: Preload first slideshow image for instant display

**Implementation**:
```css
.slide-display img {
  aspect-ratio: 4 / 3; /* Or specific ratio matching actual images */
  object-fit: cover;
  width: 100%;
  height: auto;
}
```

```javascript
// Preload first image
const preloadImage = new Image();
preloadImage.src = photos[0].path;
```

## Testing Strategy

### Manual Testing Approach

Since this is a presentational, interactive web application focused on visual design and user experience, the testing strategy emphasizes **manual testing** across devices and browsers rather than automated unit or property-based testing.

### Test Categories

#### 1. Visual Design Testing

**Objective**: Verify that the blue theme, typography, spacing, and romantic design elements appear correctly and create the intended emotional impact.

**Test Cases**:
- Verify blue color palette is applied consistently across all sections
- Verify text is readable with sufficient contrast against backgrounds
- Verify romantic design elements (hearts, decorative flourishes) render correctly
- Verify spacing and layout create visual harmony
- Verify animations feel smooth and polished, not jarring

**Testing Method**:
- Visual inspection in target browsers (Chrome, Firefox, Safari, Edge)
- Compare against design mockups or specifications
- Validate CSS using browser DevTools

#### 2. Responsive Design Testing

**Objective**: Ensure the website displays and functions correctly across mobile, tablet, and desktop screen sizes.

**Test Cases**:
- Mobile (320px - 767px):
  - Verify all sections fit within viewport without horizontal scroll
  - Verify text remains readable at smaller sizes
  - Verify buttons are touch-friendly (minimum 44x44px)
  - Verify slideshow images scale appropriately
  - Verify navigation controls are accessible and usable
  
- Tablet (768px - 1023px):
  - Verify layout adapts to medium screen size
  - Verify images display at appropriate size
  - Verify touch interactions work correctly
  
- Desktop (1024px+):
  - Verify content is centered and not stretched too wide
  - Verify hover states work on interactive elements
  - Verify keyboard navigation functions

**Testing Method**:
- Use browser DevTools responsive mode to test various screen sizes
- Test on actual devices: iPhone, Android phone, iPad, laptop, desktop
- Use browser zoom to test accessibility at different zoom levels (up to 200%)

#### 3. Interaction Testing

**Objective**: Verify all interactive elements function correctly and provide appropriate feedback.

**Test Cases**:
- Start button:
  - Click transitions from start screen to love story section
  - Hover effect displays correctly
  - Animation plays smoothly
  
- Slideshow navigation:
  - Previous button navigates to previous photo
  - Next button navigates to next photo
  - Navigation wraps around at boundaries (first ↔ last)
  - Slide counter updates correctly
  - Image transitions are smooth (no flashing or jumping)
  
- Surprise reveal buttons:
  - Both Yes and No buttons trigger surprise reveal
  - Buttons hide after click
  - Surprise content fades in smoothly
  - Heart animation plays continuously
  
- Section navigation (if implemented):
  - Clicking navigation dots transitions to correct section
  - Active dot updates correctly

**Testing Method**:
- Manual clicking and interaction testing
- Test all interaction paths (happy path and edge cases)
- Use keyboard navigation to verify accessibility
- Test on touch devices for touch interaction

#### 4. Animation and Transition Testing

**Objective**: Verify animations and transitions are smooth, performant, and enhance the experience.

**Test Cases**:
- Section transitions complete within 500ms
- No janky animations or dropped frames
- Fade effects are smooth, not abrupt
- Heart animation pulses continuously without stuttering
- Button hover effects respond within 100ms
- No layout shifts during animations

**Testing Method**:
- Visual observation during interaction
- Use browser DevTools Performance panel to check for frame drops
- Test on lower-powered devices to ensure performance
- Verify animations use GPU-accelerated properties (transform, opacity)

#### 5. Image Loading Testing

**Objective**: Verify images load correctly and handle errors gracefully.

**Test Cases**:
- All slideshow images load successfully
- Image aspect ratios are maintained
- No layout shift occurs when images load
- Error handling displays placeholder if image fails to load
- Images are optimized and load quickly (under 2 seconds on 3G)

**Testing Method**:
- Test with normal image paths
- Test with intentionally broken paths to trigger error handling
- Use browser DevTools Network panel to simulate slow connections
- Verify placeholder appears on image load failure

#### 6. Cross-Browser Testing

**Objective**: Ensure consistent appearance and functionality across different browsers.

**Test Browsers**:
- Chrome (latest version)
- Firefox (latest version)
- Safari (latest version on macOS/iOS)
- Edge (latest version)

**Test Cases**:
- Layout renders consistently
- Colors display correctly
- Animations work smoothly
- JavaScript functionality works
- No console errors

**Testing Method**:
- Manual testing on each browser
- Use BrowserStack or similar service for browser testing
- Check for browser-specific CSS issues

#### 7. Accessibility Testing

**Objective**: Ensure the website is usable by people with disabilities.

**Test Cases**:
- Keyboard navigation works (Tab, Enter, Arrow keys)
- Focus indicators are visible
- Images have descriptive alt text
- Color contrast meets WCAG AA standards (4.5:1 for normal text)
- Screen reader compatibility (test with NVDA or VoiceOver)

**Testing Method**:
- Navigate entire site using only keyboard
- Use browser accessibility DevTools (Chrome Lighthouse, Firefox Accessibility Inspector)
- Test with screen reader software
- Use contrast checker tools

### Testing Checklist

Before considering the website complete, verify:

- [ ] Blue theme applied consistently across all sections
- [ ] All text is readable with good contrast
- [ ] Romantic design elements render correctly
- [ ] Start button transitions to love story section
- [ ] Love story section displays message correctly
- [ ] Slideshow displays all 5+ images
- [ ] Previous/Next buttons navigate correctly
- [ ] Slideshow wraps around at boundaries
- [ ] Slide counter updates correctly
- [ ] Surprise reveal buttons trigger reveal animation
- [ ] Heart animation plays smoothly
- [ ] All transitions complete within 500ms
- [ ] No layout shifts during page load or interactions
- [ ] Responsive layout works on mobile (320px+)
- [ ] Responsive layout works on tablet (768px+)
- [ ] Responsive layout works on desktop (1024px+)
- [ ] Touch interactions work on mobile devices
- [ ] Hover states work on desktop
- [ ] Image error handling displays placeholder
- [ ] No JavaScript console errors
- [ ] Tested in Chrome, Firefox, Safari, Edge
- [ ] Keyboard navigation works
- [ ] Focus indicators are visible
- [ ] Alt text provided for all images
- [ ] Color contrast meets WCAG AA standards

### Note on Automated Testing

This project does not include automated unit tests or property-based tests because:

1. **Visual nature**: The primary value is emotional impact through visual design, which requires human evaluation
2. **Limited logic**: The JavaScript consists of simple DOM manipulation and event handling, not complex algorithms or data transformations
3. **One-time experience**: The website is a personal gift meant for a single user, not a production application requiring regression testing
4. **Simplicity**: The codebase is small enough (single HTML file) that manual testing is efficient and comprehensive

If this were a production application or reusable component library, automated testing would be appropriate. For this personal project, thorough manual testing provides better value.
