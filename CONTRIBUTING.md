# Contributing to Professional Portfolio Website

Thank you for your interest in contributing to this project! This guide will help you get started.

## 🚀 Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/yourusername/My-Portfolio.git
   cd My-Portfolio
   ```
3. **Create a branch** for your feature:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## 🛠️ Development Setup

This project uses vanilla HTML, CSS, and JavaScript, so no build process is required.

1. Open `index.html` in your browser
2. Make your changes
3. Refresh the browser to see updates

For better development experience, you can use a local server:
```bash
# Python
python -m http.server 8000

# Node.js
npx live-server
```

## 📝 Making Changes

### Code Style Guidelines

#### HTML
- Use semantic HTML5 elements
- Maintain proper indentation (2 spaces)
- Include appropriate ARIA labels for accessibility
- Use meaningful class names following BEM methodology

#### CSS
- Follow the existing CSS architecture
- Use CSS custom properties (variables) for colors and spacing
- Write mobile-first responsive CSS
- Group related properties together
- Comment complex styles

#### JavaScript
- Use ES6+ features where appropriate
- Follow consistent naming conventions (camelCase)
- Add comments for complex logic
- Ensure cross-browser compatibility
- Use meaningful variable and function names

### Accessibility Guidelines
- Ensure proper color contrast ratios
- Include alt text for all images
- Make all interactive elements keyboard accessible
- Test with screen readers when possible
- Follow WCAG 2.1 guidelines

## 🧪 Testing

Before submitting your changes:

1. **Manual Testing**
   - Test on different screen sizes (mobile, tablet, desktop)
   - Test on different browsers (Chrome, Firefox, Safari, Edge)
   - Verify all links and forms work correctly
   - Check for console errors

2. **Accessibility Testing**
   - Use browser accessibility tools
   - Test keyboard navigation
   - Verify proper heading hierarchy

3. **Performance Testing**
   - Check loading times
   - Optimize images if necessary
   - Verify smooth animations

## 📤 Submitting Changes

1. **Commit your changes** with a descriptive message:
   ```bash
   git add .
   git commit -m "Add: brief description of your changes"
   ```

2. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

3. **Create a Pull Request** on GitHub with:
   - Clear title and description
   - Screenshots for visual changes
   - List of changes made
   - Any breaking changes

## 🐛 Reporting Issues

When reporting bugs or issues:

1. **Check existing issues** first
2. **Use the issue template** if available
3. **Provide detailed information**:
   - Browser and version
   - Operating system
   - Steps to reproduce
   - Expected vs actual behavior
   - Screenshots if applicable

## 💡 Feature Requests

For new features:

1. **Check if it's already been requested**
2. **Explain the use case** and benefit
3. **Provide mockups** or examples if possible
4. **Consider implementation complexity**

## 🎯 Types of Contributions Welcome

- **Bug fixes** - Always appreciated!
- **Performance improvements** - Optimize code, images, or animations
- **Accessibility enhancements** - Make the site more inclusive
- **New features** - Useful additions that enhance the portfolio
- **Documentation** - Improve README, comments, or guides
- **Design improvements** - Better UX/UI while maintaining the professional aesthetic

## 📋 Contribution Ideas

If you're looking for ways to contribute:

- [ ] Add dark mode improvements
- [ ] Implement smooth page transitions
- [ ] Add animation on scroll effects
- [ ] Improve mobile navigation
- [ ] Add loading states for forms
- [ ] Implement service worker for PWA
- [ ] Add more customization options
- [ ] Improve SEO optimization
- [ ] Add unit tests
- [ ] Create additional themes

## 🏷️ Commit Message Guidelines

Use clear and meaningful commit messages:

- `Add: new feature or file`
- `Fix: bug fix`
- `Update: modify existing feature`
- `Remove: delete code or files`
- `Refactor: code restructuring`
- `Style: formatting changes`
- `Docs: documentation updates`

Example:
```
Add: responsive navigation menu for mobile devices

- Implemented hamburger menu
- Added smooth transitions
- Tested on various screen sizes
```

## 🔍 Code Review Process

1. All contributions require code review
2. Maintainers will review your PR within 2-3 business days
3. Address any feedback or requested changes
4. Once approved, your PR will be merged

## 📞 Getting Help

If you need help:

- Check the README.md for setup instructions
- Look through existing issues and discussions
- Create a new issue with the "question" label
- Join our community discussions

## 🎉 Recognition

Contributors will be:
- Added to the contributors list
- Mentioned in release notes for significant contributions
- Given attribution in the project documentation

Thank you for helping make this project better! 🚀