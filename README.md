# JobTech Consulting Website

A modern, responsive consulting website showcasing data analytics and technology solutions.

## Features

- **Responsive Design**: Fully responsive layout that works on all devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Elements**: Dynamic navigation, scroll effects, and form validation
- **Portfolio Showcase**: Display of projects and case studies
- **Contact Form**: Functional contact form with validation
- **Accessibility**: Semantic HTML and ARIA labels for better accessibility

## Sections

1. **Hero Section**: Eye-catching introduction with call-to-action buttons
2. **About Section**: Company information with statistics
3. **Services Section**: Six key service offerings with icons and descriptions
4. **Portfolio Section**: Project showcase with case studies
5. **Contact Section**: Contact information and inquiry form
6. **Footer**: Quick links and social media connections

## Technologies Used

- HTML5
- CSS3 (with CSS Variables for theming)
- Vanilla JavaScript (ES6+)
- Google Fonts (Inter & Poppins)
- SVG graphics

## File Structure

```
jobtech/
├── index.html          # Main HTML file
├── styles.css          # Stylesheet with responsive design
├── script.js           # JavaScript for interactivity
├── ward_clusters.png   # Portfolio image
└── README.md          # This file
```

## Key Features

### Navigation
- Fixed navigation bar with scroll effect
- Mobile-responsive hamburger menu
- Smooth scrolling to sections
- Active link highlighting

### Interactive Elements
- Scroll-to-top button
- Animated statistics counter
- Intersection Observer animations
- Form validation with notifications
- Hover effects on cards and buttons

### Responsive Breakpoints
- Desktop: 1200px and above
- Tablet: 768px - 1199px
- Mobile: Below 768px

## Customization

### Colors
The website uses CSS variables for easy color customization. Edit the `:root` section in `styles.css`:

```css
:root {
    --primary-color: #4F46E5;
    --secondary-color: #7C3AED;
    --accent-color: #2563EB;
    /* ... more variables */
}
```

### Content
Update the following in `index.html`:
- Company name and branding
- Service descriptions
- Portfolio projects
- Contact information
- Statistics

### Typography
Fonts can be changed by updating the Google Fonts import and CSS font-family declarations.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Getting Started

1. Clone or download the repository
2. Open `index.html` in a web browser
3. No build process required - it's pure HTML, CSS, and JavaScript!

## Form Submission

The contact form currently displays a success notification without actually sending data. To implement real form submission:

1. Set up a backend API endpoint
2. Update the form submission handler in `script.js`
3. Add proper server-side validation
4. Configure email service or database storage

## Future Enhancements

- [ ] Blog section for thought leadership content
- [ ] Client testimonials carousel
- [ ] Team members section
- [ ] Case study detail pages
- [ ] Newsletter subscription
- [ ] Dark mode toggle
- [ ] Multi-language support
- [ ] Performance optimization with lazy loading

## Performance

- Optimized CSS with minimal specificity
- Efficient JavaScript with event delegation
- Smooth animations using CSS transforms
- Intersection Observer for performance-friendly scroll animations

## License

This website template is available for personal and commercial use.

## Contact

For questions or support, please contact:
- Email: contact@jobtechconsulting.com
- Phone: +1 (555) 123-4567

---

Built with care for JobTech Consulting
