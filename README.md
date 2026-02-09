# Portfolio - React + Vite + Material UI

A modern, responsive portfolio website built with React, Vite, and Material UI featuring smooth animations and beautiful UI.

## 🚀 Tech Stack

- **React 18** - Modern React with Hooks
- **Vite** - Lightning fast build tool
- **Material UI 5** - Beautiful component library
- **Framer Motion** - Smooth animations

## 📁 Project Structure

```
portfolio/
├── public/
│   └── assets/
│       ├── images/              # All images
│       │   ├── 652cbbb4b59a4462b6f47c4fe77c3d06.png (logo)
│       │   ├── background img.jpeg
│       │   ├── work 1.jpeg
│       │   ├── work2.jpeg
│       │   └── work3.jpeg
│       └── resume/              # Resume PDFs
│           └── raghul resume.pdf
├── src/
│   ├── components/              # React components
│   │   ├── Header.jsx          # Navigation & Hero
│   │   ├── About.jsx           # About section
│   │   ├── Services.jsx        # Services cards
│   │   ├── Portfolio.jsx       # Projects showcase
│   │   └── Contact.jsx         # Contact form
│   ├── App.jsx                 # Main app component
│   ├── main.jsx                # Entry point
│   └── theme.jsx               # MUI theme config
├── index.html                   # HTML template
├── vite.config.js              # Vite configuration
└── package.json                # Dependencies
```

## ✨ Features

- ⚡ Lightning-fast development with Vite
- 🎨 Beautiful dark theme with Material UI
- 📱 Fully responsive design
- 🎭 Smooth animations and transitions
- 📧 Working contact form with Google Sheets integration
- 🎯 SEO friendly
- ♿ Accessible components
- 🎪 Gradient effects and modern UI
- 📄 Component-based architecture

## 🛠️ Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start development server:**
   ```bash
   npm run dev
   ```
   The app will open at [http://localhost:3000](http://localhost:3000)

3. **Build for production:**
   ```bash
   npm run build
   ```

4. **Preview production build:**
   ```bash
   npm run preview
   ```

## 📝 Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally

## 🎨 Customization

### Theme Colors

Edit `src/theme.jsx` to customize colors:

```javascript
primary: {
  main: '#ff004f',      // Primary color
  light: '#ff3366',     // Lighter shade
  dark: '#cc003f',      // Darker shade
},
```

### Content

- **About Section**: Edit content in `src/components/About.jsx`
- **Services**: Modify services array in `src/components/Services.jsx`
- **Portfolio**: Update projects in `src/components/Portfolio.jsx`
- **Contact**: Your info in `src/components/Contact.jsx`

## 📧 Contact Form Setup

The contact form uses Google Sheets. To set up your own:

1. Create a Google Form
2. Get the script URL from Apps Script
3. Update the `scriptURL` in `src/components/Contact.jsx`

## 🖼️ Assets

All assets are organized in the `public/assets` folder:

**Images** (`public/assets/images/`):
- `652cbbb4b59a4462b6f47c4fe77c3d06.png` - Logo
- `background img.jpeg` - Profile/About image
- `work 1.jpeg`, `work2.jpeg`, `work3.jpeg` - Portfolio project images

**Resume** (`public/assets/resume/`):
- `raghul resume.pdf` - Your resume file

To add new assets:
1. Place images in `public/assets/images/`
2. Place documents in `public/assets/resume/`
3. Reference them as `/assets/images/filename` or `/assets/resume/filename`

## 🌐 Deployment

### Vercel
```bash
npm run build
# Deploy dist folder
```

### Netlify
```bash
npm run build
# Deploy dist folder
```

## 📄 License

This project is open source and available for personal use.

## 👤 Author

**Raghul**
- LinkedIn: [raghul-t](https://linkedin.com/in/raghul-t-1b5175265)
- GitHub: [@Raghultom](https://github.com/Raghultom)
- Instagram: [@raghul.tom](https://instagram.com/raghul.tom)

---

Made with ❤️ using React + Vite + Material UI