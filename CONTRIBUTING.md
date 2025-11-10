# Contributing to Obsidian Theme for Zed

First off, thank you for considering contributing to the Obsidian Theme! It's people like you that make this theme better for everyone. 🖤

## Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When you create a bug report, please include as many details as possible:

- **Use a clear and descriptive title**
- **Describe the exact steps to reproduce the problem**
- **Provide specific examples** to demonstrate the steps
- **Describe the behavior you observed** and what behavior you expected
- **Include screenshots** if possible
- **Include your environment details** (Zed version, OS, etc.)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- **Use a clear and descriptive title**
- **Provide a detailed description** of the suggested enhancement
- **Provide specific examples** to demonstrate the enhancement
- **Describe the current behavior** and explain the expected behavior
- **Explain why this enhancement would be useful**

### Pull Requests

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Test your changes thoroughly
5. Commit your changes (see commit message guidelines below)
6. Push to your branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

## Development Setup

### Prerequisites

- Git
- A text editor (preferably Zed for testing)
- Basic knowledge of JSON

### Local Development

1. **Clone your fork:**
   ```bash
   git clone https://github.com/YOUR-USERNAME/obsidian-theme.zed.git
   cd obsidian-theme.zed
   ```

2. **Make your changes:**
   Edit `themes/obsidian-theme.json` for theme modifications

3. **Test locally in Zed:**
   - Copy the entire folder to your Zed extensions directory:
     ```bash
     # macOS
     cp -r . ~/Library/Application\ Support/Zed/extensions/obsidian-theme-dev

     # Linux
     cp -r . ~/.config/zed/extensions/obsidian-theme-dev
     ```
   - Restart Zed
   - Select the theme from the theme picker

### Theme Structure

The theme JSON follows the Zed theme schema. Key sections include:

- **metadata**: Theme name, author, appearance
- **style**: Core UI colors and properties
- **syntax**: Syntax highlighting colors

### Color Guidelines

When modifying colors:

1. **Maintain the monochromatic aesthetic** - Use grays and whites primarily
2. **Test contrast ratios** - Ensure readability (WCAG AA minimum)
3. **Keep it minimal** - Avoid adding unnecessary colors
4. **Test in different contexts** - Check how colors look with various file types

## Style Guide

### JSON Formatting

- Use 2 spaces for indentation
- Keep properties in alphabetical order within sections
- Use null for undefined values, not empty strings
- Include trailing commas except for the last item

### Color Format

- Use uppercase hex colors (e.g., `#FFFFFF` not `#ffffff`)
- Include alpha channel when needed (e.g., `#000000b3`)
- Use `null` for inherited or default values

## Commit Message Guidelines

We follow conventional commits for clear history:

### Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types
- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation only changes
- **style**: Changes that don't affect functionality
- **refactor**: Code change that neither fixes a bug nor adds a feature
- **test**: Adding missing tests
- **chore**: Changes to build process or auxiliary tools

### Examples
```
feat(theme): add hover state for buttons
fix(syntax): correct comment color contrast
docs(readme): update installation instructions
style(json): format theme file consistently
```

## Testing Checklist

Before submitting a PR, ensure:

- [ ] Theme loads without errors in Zed
- [ ] All UI elements are visible and readable
- [ ] Syntax highlighting works for major languages:
  - [ ] JavaScript/TypeScript
  - [ ] Python
  - [ ] Rust
  - [ ] HTML/CSS
  - [ ] Markdown
  - [ ] JSON
- [ ] Terminal colors are readable
- [ ] Theme works with both light and dark system themes
- [ ] No color conflicts or illegible combinations

## Version Guidelines

We use [Semantic Versioning](https://semver.org/):

- **MAJOR** (1.0.0): Incompatible changes
- **MINOR** (0.1.0): New features, backwards compatible
- **PATCH** (0.0.1): Bug fixes, backwards compatible

## Pull Request Process

1. **Update documentation** if needed
2. **Update CHANGELOG.md** with your changes
3. **Ensure version consistency** between extension.toml and tags
4. **Request review** from maintainers
5. **Address feedback** promptly
6. **Celebrate** when merged! 🎉

## Community

- **Issues**: Use for bug reports and feature requests
- **Discussions**: Use for questions and general discussions
- **Pull Requests**: Use for code contributions

## Recognition

Contributors will be:
- Listed in the README
- Mentioned in release notes
- Given credit in commit messages

## Questions?

Feel free to open an issue with the `question` label or start a discussion.

Thank you for contributing to making the Obsidian Theme better! 🖤