# WhoWins (包大人) Developer Website

This is the developer website for WhoWins (包大人) - an AI-powered fun social/family "fire extinguisher" tool.

## Project Structure

```
AiJudgerWebsite/
├── index.html          # Main homepage
├── privacy.html        # Privacy Policy page
├── styles.css          # Stylesheet with Neo-Chinese Pop design
├── script.js           # JavaScript for smooth scrolling and animations
├── netlify.toml        # Netlify deployment configuration
├── README.md          # This file
├── Developer Website Content.md  # Content reference document
└── Privacy Policy.md   # Privacy policy content reference
```

## Features

- **Homepage**: Showcases app features, use cases, technical specifications, and FAQ
- **Privacy Policy Page**: Complete privacy policy with detailed information about data collection and usage
- **Responsive Design**: Mobile-friendly design that works on all devices
- **Neo-Chinese Pop Style**: Modern design with Cyber Red (#FF4B4B), Electric Yellow (#FEE500), and Carbon Black (#1D1D1F) color scheme

## Deployment to Netlify

### Method 1: Git Deployment (Recommended)

1. Initialize git repository (if not already done):
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. Push to GitHub/GitLab/Bitbucket:
   ```bash
   git remote add origin <your-repo-url>
   git push -u origin main
   ```

3. Connect to Netlify:
   - Go to [Netlify](https://www.netlify.com/)
   - Click "New site from Git"
   - Connect your repository
   - Netlify will automatically detect the settings from `netlify.toml`
   - Click "Deploy site"

### Method 2: Manual Deployment

1. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```

2. Deploy:
   ```bash
   netlify deploy --prod
   ```

## Customization

### Update Email Addresses

Replace `[your-email@example.com]` in the following files:
- `index.html` (Contact section)
- `privacy.html` (Contact sections)

### Update App Store Link

Replace the `#` in the download button link in `index.html` with your actual App Store URL.

### Custom Domain

After deploying to Netlify:
1. Go to Site settings > Domain management
2. Add your custom domain
3. Follow Netlify's DNS configuration instructions

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

© 2024 WhoWins. All rights reserved.


