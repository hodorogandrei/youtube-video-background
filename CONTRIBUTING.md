# Contributing to Hero Video Background POC

First off, thank you for considering contributing to this project! It's people like you that make open source such a great community.

## 🤝 Code of Conduct

By participating in this project, you are expected to uphold our values of:
- **Respect**: Value each other's ideas, styles, and viewpoints
- **Inclusion**: Welcome developers of all experience levels and backgrounds
- **Collaboration**: Work together to solve problems and build features
- **Quality**: Strive for excellence in code and documentation

## 🚀 How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When creating a bug report, include:

- **Clear title and description**: Be specific about what's broken
- **Steps to reproduce**: List the exact steps to recreate the issue
- **Expected behavior**: What should happen?
- **Actual behavior**: What actually happens?
- **Screenshots**: If applicable
- **Environment details**: Browser, OS, device type

### Suggesting Enhancements

Enhancement suggestions are welcome! Please provide:

- **Use case**: Why is this enhancement needed?
- **Proposed solution**: How do you envision it working?
- **Alternative solutions**: Have you considered other approaches?
- **Additional context**: Mockups, examples, or references

### Pull Requests

1. **Fork the repository** and create your branch from `main`
2. **Follow the coding standards** outlined below
3. **Write clear commit messages** using conventional commits format
4. **Update documentation** if you change functionality
5. **Test your changes** across different browsers
6. **Submit your PR** with a comprehensive description

## 📝 Coding Standards

### HTML
- Use semantic HTML5 elements
- Include ARIA labels for accessibility
- Maintain proper document structure
- Validate HTML using W3C validator

### CSS
- Use CSS custom properties for theming
- Follow mobile-first responsive design
- Ensure cross-browser compatibility
- Optimize for performance (minimize reflows/repaints)

### JavaScript
- Write clean, readable ES6+ code
- Add error handling for all external API calls
- Comment complex logic
- Avoid global variables when possible
- Test in multiple browsers

### Accessibility
- Maintain WCAG 2.1 AA compliance
- Test with screen readers (NVDA, JAWS, VoiceOver)
- Ensure keyboard navigation works
- Provide appropriate focus indicators

## 🔍 Testing Checklist

Before submitting a PR, ensure:

- [ ] Video loads and plays correctly
- [ ] Audio controls work as expected
- [ ] Responsive design works on mobile/tablet/desktop
- [ ] Works in Chrome, Safari, Firefox, Edge
- [ ] Keyboard navigation functions properly
- [ ] Screen reader announces states correctly
- [ ] Performance metrics meet standards
- [ ] No console errors or warnings

## 💻 Development Setup

1. Fork and clone the repository:
```bash
git clone git@github.com:hodorogandrei/youtube-video-background.git
cd youtube-video-background
```

2. Create a feature branch:
```bash
git checkout -b feature/your-feature-name
```

3. Make your changes to `index.html`

4. Test locally using a web server:
```bash
python3 -m http.server 8000
# or
npx http-server
```

5. Commit your changes:
```bash
git add .
git commit -m "feat: add amazing feature"
```

6. Push to your fork:
```bash
git push origin feature/your-feature-name
```

7. Open a Pull Request

## 🏷️ Commit Message Format

We use [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code style changes (formatting, etc.)
- `refactor:` Code refactoring
- `perf:` Performance improvements
- `test:` Test additions or corrections
- `chore:` Maintenance tasks

Examples:
```
feat: add volume memory across sessions
fix: correct video quality detection on slow networks
docs: update README with deployment instructions
perf: optimize CSS animations for mobile devices
```

## 🎯 Priority Areas

We're particularly interested in contributions that:

1. **Improve accessibility**: Better screen reader support, keyboard navigation
2. **Enhance performance**: Reduce load times, optimize animations
3. **Expand compatibility**: Support more browsers/devices
4. **Add features**: Picture-in-picture, playlist support, custom controls
5. **Improve documentation**: Better examples, tutorials, translations

## 🤔 Questions?

Feel free to:
- Open an issue for discussion
- Reach out via the contact information in the README
- Check existing issues and pull requests for context

## 🎉 Recognition

Contributors will be:
- Added to the README contributors section
- Mentioned in release notes
- Given credit in code comments for significant contributions

## 📄 License

By contributing, you agree that your contributions will be licensed under the same MIT License that covers this project.

---

Thank you for making this project better! Your contributions, no matter how small, are greatly appreciated. 🙏