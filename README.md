# MkDocs Material YouTube Tutorial

This repository contains the supporting code for my YouTube tutorial video:

## 🚀 About the Video
Learn how to build a professional documentation website using [MkDocs Material](https://squidfunk.github.io/mkdocs-material/), one of the most popular static site generators for technical documentation. This tutorial covers everything from basic setup to advanced customization.

## 📂 Repository Contents
- **docs/**: Contains all Markdown documentation pages
- **assests/**: Images and other assets used in the documentation
- **mkdocs.yml**: Main configuration file for MkDocs
- **docs/stylesheets/extra.css**: Custom CSS for styling the documentation
- **.github/workflows/ci.yml**: GitHub Actions workflow for automatic deployment

## 🛠️ Getting Started

### Prerequisites
- Python 3.x installed
- pip (Python package installer)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/mkdocs-material-youtube-tutorial.git
   cd mkdocs-material-youtube-tutorial
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Running Locally
To preview the documentation locally, run:
```bash
mkdocs serve
```
Then open [http://localhost:8000](http://localhost:8000) in your browser.

## 🎨 Customization

### Edit Documentation
To add or edit documentation pages, modify the Markdown files in the `docs/` directory.

### Change Styling
For custom styling, edit the CSS file:
```css
/* docs/stylesheets/extra.css */
```

## 🤖 Automatic Deployment

This project uses GitHub Actions to automatically deploy the documentation to GitHub Pages on every push. To enable this:

1. Ensure you have a GitHub Pages site configured
2. Push your changes to the `main` branch
3. The workflow will automatically build and deploy the documentation

## 📚 MkDocs Material Resources

- [Official Documentation](https://squidfunk.github.io/mkdocs-material/)
- [Configuration Reference](https://squidfunk.github.io/mkdocs-material/setup/configuration/)
- [Theme Customization](https://squidfunk.github.io/mkdocs-material/setup/changing-the-appearance/)
- [Navigation Configuration](https://squidfunk.github.io/mkdocs-material/setup/setting-up-navigation/)
- [Plugins](https://squidfunk.github.io/mkdocs-material/plugins/)

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License
This project is licensed under the terms of the MIT license.
