# Health Journal Application

A health tracking and wellness management application built with HTML/CSS/JavaScript.

## Overview

The Health Journal app provides a comprehensive interface for users to track their daily health metrics, wellness activities, and health goals.

## Features

- Health metrics tracking
- Wellness activity logging
- Goal management and progress tracking
- Responsive design for desktop and mobile devices
- Real-time data updates

## Getting Started

1. Open `index.html` in a web browser
2. No installation or build process required
3. All functionality runs client-side in your browser

## CI/CD Pipeline

This repository uses GitHub Actions for automated testing and deployment:

### Workflows

- **lint-validate.yml**: Validates HTML syntax, accessibility, and structure on every push and PR
- **test.yml**: Runs tests from `APP_Health_Check.tests.md` on every push and PR
- **deploy.yml**: Builds on push to `dev` and `prod`; deploys to GitHub Pages only on push to `prod`

### Deployment

The application is automatically deployed to GitHub Pages:
- **Live URL**: Available at `https://xDeniel.github.io/health-journal`
- **Updates**: New changes merged to the `prod` branch are deployed automatically

## Running Tests Locally

Tests are defined in `APP_Health_Check.tests.md` and are executed via the CI/CD pipeline.

## Project Structure

```
.
├── index.html                     # Main application entry point
├── APP_Health_Check.tests.md      # Test cases and documentation
├── README.md                       # This file
├── .gitignore                      # Git ignore patterns
└── .github/
    └── workflows/
        ├── lint-validate.yml       # HTML validation workflow
        ├── test.yml                # Test execution workflow
        └── deploy.yml              # GitHub Pages deployment workflow
```

## Development

### Local Development

1. Clone the repository
2. Open `index.html` in your browser
3. Make changes and test locally
4. Commit and push to trigger CI/CD

### Code Changes

- All changes are committed to the `dev` branch first; `prod` receives them only after testing
- CI/CD pipeline automatically runs tests and deploys on push
- Monitor GitHub Actions for build status

## Support & Feedback

For issues or feature requests, please open an issue on GitHub.

## License

© 2026 Health Journal Application. All rights reserved.
