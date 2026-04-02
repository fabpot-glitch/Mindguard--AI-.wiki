# Contributing Guidelines

Thank you for your interest in contributing to Mindguard-AI! This document provides guidelines for contributing to the project.

## 🌟 Ways to Contribute

- 🐛 Report bugs
- ✨ Suggest new features
- 📝 Improve documentation
- 🔧 Submit bug fixes
- 💡 Add new features
- ✅ Write tests
- 🎨 Improve UI/UX
- 🌍 Translate documentation

## 🚀 Getting Started

### 1. Fork and Clone
```bash
# Fork the repository on GitHub, then clone your fork
git clone https://github.com/YOUR-USERNAME/Mindguard--AI-.git
cd Mindguard--AI-

# Add upstream remote
git remote add upstream https://github.com/fabpot-glitch/Mindguard--AI-.git
```

### 2. Set Up Development Environment
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies including dev tools
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Install pre-commit hooks
pre-commit install
```

### 3. Create a Branch
```bash
# Update main branch
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/your-feature-name
# Or for bug fixes
git checkout -b fix/bug-description
```

## 📝 Development Workflow

### Code Standards

#### Python Style Guide
We follow [PEP 8](https://pep8.org/) with some modifications:

- **Line Length:** 100 characters maximum
- **Imports:** Organized with `isort`
- **Formatting:** Use `black` for automatic formatting
- **Type Hints:** Required for all functions
- **Docstrings:** Google-style docstrings

**Example:**
```python
from typing import List, Optional

def process_data(
    input_data: List[str],
    max_length: int = 100,
    filter_empty: bool = True
) -> Optional[List[str]]:
    """Process input data with specified parameters.
    
    Args:
        input_data: List of strings to process
        max_length: Maximum length for each item
        filter_empty: Whether to filter empty strings
    
    Returns:
        Processed list of strings, or None if input is invalid
    
    Raises:
        ValueError: If input_data is empty
    """
    if not input_data:
        raise ValueError("input_data cannot be empty")
    
    # Implementation here
    return processed_data
```

### Running Tests
```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=mindguard --cov-report=html

# Run specific test file
pytest tests/test_model.py

# Run tests matching pattern
pytest -k "test_predict"
```

### Code Quality Tools
```bash
# Format code
black .

# Sort imports
isort .

# Type checking
mypy mindguard

# Linting
flake8 mindguard
pylint mindguard

# Run all checks
pre-commit run --all-files
```

## 🔄 Commit Guidelines

### Commit Message Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```bash
feat(api): add batch prediction endpoint

Add new endpoint for processing multiple inputs in a single request.
Includes rate limiting and error handling.

Closes #123

---

fix(model): resolve memory leak in inference

Fixed memory not being released after batch predictions.
Reduced memory usage by 40%.

Fixes #456

---

docs(readme): update installation instructions

Added Docker installation method and troubleshooting section.
```

### Commit Best Practices

- Write clear, descriptive commit messages
- Keep commits atomic (one logical change per commit)
- Reference issue numbers when applicable
- Explain **why** not just **what**

## 📤 Pull Request Process

### 1. Prepare Your PR
```bash
# Update your branch with latest changes
git checkout main
git pull upstream main
git checkout feature/your-feature-name
git rebase main

# Push to your fork
git push origin feature/your-feature-name
```

### 2. Create Pull Request

Go to GitHub and create a PR from your fork to the main repository.

### 3. PR Template

Fill out the PR template:
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Breaking change

## Testing
- [ ] Tests added/updated
- [ ] All tests passing
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No new warnings generated

## Related Issues
Closes #123
```

### 4. Review Process

- **Automated Checks:** CI/CD must pass
- **Code Review:** At least one maintainer approval required
- **Testing:** All tests must pass
- **Documentation:** Updated if needed

### 5. After Approval

Once approved, a maintainer will merge your PR. Your contribution will be included in the next release!

## 🐛 Reporting Bugs

### Before Submitting

1. Check [existing issues](https://github.com/fabpot-glitch/Mindguard--AI-/issues)
2. Update to latest version
3. Try to reproduce with minimal example

### Bug Report Template
```markdown
## Bug Description
Clear description of the bug

## To Reproduce
Steps to reproduce:
1. Go to '...'
2. Click on '...'
3. See error

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- OS: [e.g., Ubuntu 22.04]
- Python: [e.g., 3.10.0]
- Version: [e.g., 1.2.3]

## Additional Context
Screenshots, logs, etc.
```

## 💡 Feature Requests

### Template
```markdown
## Feature Description
Clear description of the feature

## Use Case
Why is this feature needed?

## Proposed Solution
How should it work?

## Alternatives Considered
Other approaches you've thought about

## Additional Context
Any other relevant information
```

## 📚 Documentation Contributions

### Types of Documentation

- **Code Documentation:** Docstrings, comments
- **Wiki Pages:** Guides, tutorials
- **README:** Project overview
- **API Docs:** Reference documentation
- **Examples:** Sample code and notebooks

### Documentation Style

- Clear and concise language
- Include code examples
- Add screenshots where helpful
- Keep it up to date
- Proofread for errors

## 🏆 Recognition

Contributors are recognized in:
- README.md Contributors section
- Release notes
- Annual contributor highlights

## ❓ Questions?

- **General Questions:** [Discussions](https://github.com/fabpot-glitch/Mindguard--AI-/discussions)
- **Bug Reports:** [Issues](https://github.com/fabpot-glitch/Mindguard--AI-/issues)
- **Security Issues:** Email [maintainer email]

## 📜 Code of Conduct

We follow the [Contributor Covenant](https://www.contributor-covenant.org/) code of conduct. Please be respectful and inclusive.

### Our Standards

- Be welcoming and inclusive
- Respect differing viewpoints
- Accept constructive criticism
- Focus on what's best for the community
- Show empathy towards others

## 📄 License

By contributing, you agree that your contributions will be licensed under the same license as the project.

---

**Thank you for contributing to Mindguard-AI! 🎉**