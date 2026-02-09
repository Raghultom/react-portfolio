# Assets Reference

## 📁 Folder Structure

```
public/
└── assets/
    ├── images/          # All images (logos, photos, portfolio)
    └── resume/          # PDF documents (resumes, certificates)
```

## 🖼️ Available Images

### Logo
- **File**: `652cbbb4b59a4462b6f47c4fe77c3d06.png`
- **Path**: `/assets/images/652cbbb4b59a4462b6f47c4fe77c3d06.png`
- **Used in**: Header component

### Profile/About Image
- **File**: `background img.jpeg`
- **Path**: `/assets/images/background img.jpeg`
- **Used in**: About component

### Portfolio Project Images
1. **File**: `work 1.jpeg`
   - **Path**: `/assets/images/work 1.jpeg`
   - **Project**: Social Media App

2. **File**: `work2.jpeg`
   - **Path**: `/assets/images/work2.jpeg`
   - **Project**: E-Commerce Platform

3. **File**: `work3.jpeg`
   - **Path**: `/assets/images/work3.jpeg`
   - **Project**: Portfolio Website

### Additional Images
- `1688738851035.jpeg`
- `1692711616578.jpeg`

## 📄 Documents

### Resume
- **File**: `raghul resume.pdf`
- **Path**: `/assets/resume/raghul resume.pdf`
- **Used in**: Contact component (Download CV button)

- **File**: `Resume Raghul (2).pdf`
- **Path**: `/assets/resume/Resume Raghul (2).pdf`

## 🔧 How to Use Assets in Components

### In JSX Components
```jsx
// For images
<img src="/assets/images/your-image.jpg" alt="Description" />

// For Box component
<Box component="img" src="/assets/images/your-image.jpg" alt="Description" />

// For links (PDF, documents)
<a href="/assets/resume/your-file.pdf" target="_blank">Download</a>
```

### Important Notes
- ✅ Always start paths with `/` (root)
- ✅ Use `/assets/images/` for images
- ✅ Use `/assets/resume/` for documents
- ✅ Vite serves files from `public/` folder at root URL
- ✅ No need to import - reference directly in src attributes

## 📝 Adding New Assets

1. **For Images**:
   - Add to `public/assets/images/`
   - Use path: `/assets/images/filename.jpg`

2. **For Documents**:
   - Add to `public/assets/resume/`
   - Use path: `/assets/resume/filename.pdf`

3. **After Adding**:
   - Vite will automatically detect new files
   - No restart needed (hot reload)
   - Update component to reference new asset

## 🎨 Current Component Usage

| Component | Asset Path | Type |
|-----------|-----------|------|
| Header | `/assets/images/652cbbb4b59a4462b6f47c4fe77c3d06.png` | Logo |
| About | `/assets/images/background img.jpeg` | Profile |
| Portfolio | `/assets/images/work2.jpeg` | Project 1 |
| Portfolio | `/assets/images/work 1.jpeg` | Project 2 |
| Portfolio | `/assets/images/work3.jpeg` | Project 3 |
| Contact | `/assets/resume/raghul resume.pdf` | Resume |
