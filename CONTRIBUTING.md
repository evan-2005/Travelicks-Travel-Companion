# Contributing to Travelicks

First off, thank you for considering contributing to Travelicks! It's people like you that make Travelicks such a great tool.

## Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the issue list as you might find out that you don't need to create one. When you are creating a bug report, please include as many details as possible:

* **Use a clear and descriptive title**
* **Describe the exact steps to reproduce the problem**
* **Provide specific examples to demonstrate the steps**
* **Describe the behavior you observed and what behavior you expected**
* **Include screenshots if possible**
* **Include your environment details** (OS, PHP version, Laravel version, etc.)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, please include:

* **Use a clear and descriptive title**
* **Provide a step-by-step description of the suggested enhancement**
* **Provide specific examples to demonstrate the steps**
* **Describe the current behavior and explain the expected behavior**
* **Explain why this enhancement would be useful**

### Pull Requests

* Fill in the required template
* Do not include issue numbers in the PR title
* Follow the PHP and JavaScript styleguides
* Include screenshots and animated GIFs in your pull request whenever possible
* End all files with a newline
* Write meaningful commit messages

## Styleguides

### Git Commit Messages

* Use the present tense ("Add feature" not "Added feature")
* Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
* Limit the first line to 72 characters or less
* Reference issues and pull requests liberally after the first line

### PHP Styleguide

* Follow [PSR-12](https://www.php-fig.org/psr/psr-12/) coding standard
* Use type hints and return types
* Write PHPDoc comments for all methods
* Keep methods small and focused on a single task

### JavaScript Styleguide

* Use 4 spaces for indentation
* Use semicolons
* Use single quotes for strings
* Use camelCase for variables and functions
* Use PascalCase for components and classes
* Add comments for complex logic

### Vue.js Styleguide

* Follow the [official Vue.js style guide](https://vuejs.org/style-guide/)
* Use composition API with `<script setup>`
* Keep components small and reusable
* Use descriptive prop names
* Emit events with descriptive names

## Development Setup

1. Fork the repo
2. Clone your fork
3. Install dependencies:
   ```bash
   composer install
   npm install
   ```
4. Copy `.env.example` to `.env` and configure
5. Generate app key: `php artisan key:generate`
6. Run migrations: `php artisan migrate --seed`
7. Create a branch: `git checkout -b my-feature-branch`
8. Make your changes
9. Run tests: `php artisan test`
10. Commit your changes
11. Push to your fork
12. Submit a pull request

## Testing

* Write tests for new features
* Ensure all tests pass before submitting PR
* Maintain or improve code coverage

```bash
# Run all tests
php artisan test

# Run specific test
php artisan test --filter=TestName

# Run with coverage
php artisan test --coverage
```

## Additional Notes

### Issue and Pull Request Labels

* `bug` - Something isn't working
* `enhancement` - New feature or request
* `documentation` - Documentation improvement
* `good first issue` - Good for newcomers
* `help wanted` - Extra attention needed
* `question` - Further information requested

Thank you for contributing! 🎉
