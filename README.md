# Natours

> [!NOTE] This README was generated with the assistance of Claude Code.

Exciting tours for adventurous people - A modern, responsive landing page built with advanced CSS and Sass

[![Deploy to GitHub Pages](https://github.com/qiekn/Natours/actions/workflows/deploy.yml/badge.svg)](https://github.com/qiekn/Natours/actions/workflows/deploy.yml)

##  Links

- **Live Preview**: [https://qiekn.github.io/Natours](https://qiekn.github.io/Natours)
- **Udemy Course**: [Advanced CSS and Sass](https://www.udemy.com/course/advanced-css-and-sass/)
- **My Course Notes on Notion**: [My Learning Notes](https://qiekn.notion.site/advanced-css-and-sass)

## 📖 About

This project was created while following the **Advanced CSS and Sass** course on Udemy.

This project is a beautiful landing page for a fictional nature tour company called "Natours". It was built as part of learning advanced CSS and Sass techniques, featuring modern design patterns, animations, and responsive layouts.

## ✨ Features

- **Modern CSS Architecture** - Using Sass with the 7-1 pattern
- **Advanced Animations** - CSS animations and transitions
- **Responsive Design** - Mobile-first approach with media queries
- **CSS Grid & Flexbox** - Modern layout techniques
- **Custom Navigation** - Animated hamburger menu
- **Form Handling** - Styled contact forms
- **Video Backgrounds** - Engaging multimedia content
- **Popup Modals** - Interactive UI components

## 🛠️ Technologies

- **HTML5**
- **CSS3** - Advanced features including:
  - Animations & Keyframes
  - CSS Grid & Flexbox
  - Custom Properties (CSS Variables)
  - Clip-path, Transforms, and more
- **Sass (Dart Sass)** - CSS preprocessor with:
  - `@use` and `@forward` modules
  - Mixins & Functions
  - Variables & Nesting
  - 7-1 Architecture Pattern
- **Live Server** - Development server with hot reload
- **GitHub Actions** - Automated deployment

## 📂 Project Structure

```
Natours/
├── css/                  # Compiled CSS
├── img/                  # Images and assets
├── sass/                 # Sass source files
│   ├── abstracts/        # Variables, mixins, functions
│   ├── base/             # Base styles, typography, utilities
│   ├── components/       # Reusable components (buttons, cards, etc.)
│   ├── layout/           # Layout components (header, footer, grid)
│   ├── pages/            # Page-specific styles
│   └── style.scss        # Main Sass file
├── index.html            # Main HTML file
└── package.json          # Project dependencies
```

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v20 or higher recommended)
- npm (comes with Node.js)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/qiekn/Natours.git
cd Natours
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to:
```
http://localhost:3000
```

##  Available Scripts

- `npm run dev` - Start development server with Sass compilation and live reload
- `npm run build` - Compile Sass to compressed CSS for production
- `npm run watch:sass` - Watch Sass files for changes
- `npm run server` - Start live server only

##  CSS Architecture

This project follows the **7-1 Sass architecture pattern**:

- `abstracts/` - Variables, mixins, functions
- `base/` - Reset, typography, utilities, animations
- `components/` - Buttons, cards, forms, etc.
- `layout/` - Header, footer, navigation, grid
- `pages/` - Page-specific styles
- `themes/` - (Not used in this project)
- `vendors/` - (Not used in this project)

##  Deployment

The project uses **GitHub Actions** for automatic deployment to GitHub Pages. Every push to the `main` branch triggers:

1. Dependency installation
2. Sass compilation (compressed output)
3. Deployment to GitHub Pages


##  Key Concepts Covered

- Modern CSS features (Grid, Flexbox, Custom Properties)
- Advanced Sass techniques (@use, @forward, mixins, functions)
- CSS animations and transitions
- Responsive design principles
- BEM naming methodology
- Component-based architecture
- Performance optimization
- Cross-browser compatibility

## 🙏 Acknowledgments

- Course instructor Jonas Schmedtmann
- Unsplash for beautiful nature images
- Icon fonts and design inspiration

---

Made with ❤️ while learning advanced CSS and Sass
