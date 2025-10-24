# Clic&Pay Website

A modern, responsive landing page for Clic&Pay - a revolutionary restaurant payment solution that allows customers to scan QR codes, split bills, and pay individually in seconds.

## Features

### Sections

1. **Hero Section**
   - Eye-catching hero banner with gradient background
   - Clic&Pay branding with custom logo
   - Clear value proposition and call-to-action
   - Smooth scroll navigation to demo booking form

2. **How It Works**
   - Three-step process explanation with custom SVG icons
   - Clean card-based layout
   - Hover animations for better user engagement

3. **Benefits Section**
   - Four key benefits with icons
   - Dark background for visual contrast
   - Highlights value propositions for restaurant owners

4. **Pilot Program & FAQ**
   - Registration form with validation
   - Input fields for restaurant owner information
   - Interactive FAQ accordion
   - Real-time form validation with user feedback

5. **Footer**
   - Company branding and social media links
   - Contact information
   - Professional layout with hover effects

### Technical Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Modern CSS**: Uses CSS Grid and Flexbox for layout
- **Interactive Elements**: JavaScript-powered FAQ accordion and form validation
- **Smooth Animations**: Intersection Observer API for scroll animations
- **Form Validation**: Client-side validation with user-friendly error messages
- **Accessibility**: Semantic HTML and keyboard navigation support
- **Performance**: Optimized with minimal dependencies

## Technologies Used

- HTML5
- CSS3 (with Grid and Flexbox)
- Vanilla JavaScript (ES6+)
- Google Fonts (Inter)
- SVG Icons

## File Structure

```
clicpay-claude-test/
├── index.html          # Main HTML file
├── styles.css          # Stylesheet with responsive design
├── script.js           # JavaScript for interactivity
└── README.md          # Documentation
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd clicpay-claude-test
   ```

2. Open the website:
   - Simply open `index.html` in your web browser
   - Or use a local server:
     ```bash
     # Using Python 3
     python -m http.server 8000

     # Using Node.js (with http-server)
     npx http-server
     ```

3. Access the website:
   - Direct file: `file:///path/to/index.html`
   - Local server: `http://localhost:8000`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Customization

### Colors

The main color scheme can be customized in `styles.css`:
- Primary Blue: `#3b82f6`
- Dark Blue: `#1e3a8a`
- Gold: `#fbbf24` and `#f59e0b`
- Navy: `#1e293b` and `#0f172a`

### Content

All text content is in French and can be easily modified in `index.html`. Key sections to customize:
- Hero headline and subheading
- Process steps in "How It Works"
- Benefits list
- FAQ questions and answers
- Contact information in footer

### Form Submission

Currently, the form submission is simulated with a timeout. To integrate with a backend:

1. Modify the form submission handler in `script.js`:
```javascript
// Replace the setTimeout with actual API call
fetch('/api/register', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: JSON.stringify({
        fullname,
        restaurant,
        email,
        phone,
        city
    })
})
.then(response => response.json())
.then(data => {
    showNotification('Merci! Nous vous contactons bientôt.', 'success');
    form.reset();
})
.catch(error => {
    showNotification('Une erreur est survenue. Réessayez.', 'error');
});
```

## Interactive Features

### FAQ Accordion
- Click any question to expand/collapse the answer
- Only one answer is visible at a time
- Smooth animations for better UX

### Form Validation
- All fields are required
- Email format validation
- Phone number format validation
- Real-time feedback with notifications
- Disabled submit button during processing

### Scroll Animations
- Elements fade in as you scroll
- Smooth scroll behavior for navigation
- Intersection Observer for performance

## Performance Optimization

- Minimal external dependencies (only Google Fonts)
- Inline SVG icons for faster loading
- CSS animations using transform and opacity
- Efficient event listeners with event delegation
- Lazy loading considerations for images (if added)

## Accessibility

- Semantic HTML5 elements
- ARIA labels for social media links
- Keyboard navigation support for FAQ
- Focus states for interactive elements
- Sufficient color contrast ratios

## Future Enhancements

- [ ] Add navigation menu for larger sites
- [ ] Integrate with backend API for form submissions
- [ ] Add real reCAPTCHA integration
- [ ] Implement analytics tracking
- [ ] Add more languages (i18n)
- [ ] Create CMS integration
- [ ] Add testimonials section
- [ ] Include demo video

## License

Copyright © 2025 Clic&Pay

## Contact

- Email: contact@clicandpay.eu
- Phone: +49 223 3874
- Address: 200 avenue Jean Jaurès, 69150, Décines charpieu, Lyon, France

---

**Powered by Clic&Pay**
