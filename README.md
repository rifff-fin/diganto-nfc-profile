# Diganto - NFC Digital Profile

A sleek, mobile-first React application designed to act as an instant digital portfolio, triggered via NFC smart cards.

## 🎯 Overview

Diganto is a modern digital portfolio platform that combines NFC technology with React to create an instant, shareable professional presence. Simply scan an NFC card with your phone to instantly access a beautifully designed professional profile.

## ✨ Features

- **NFC Integration**: Trigger digital profile with a simple card scan
- **Mobile-First Design**: Optimized for all mobile devices
- **Modern React App**: Built with React for optimal performance
- **Professional Portfolio**: Showcase your work, skills, and achievements
- **Responsive Layout**: Perfect appearance on any device
- **Fast Performance**: Quick load times with React optimization
- **Social Integration**: Easy links to all your social profiles
- **Customizable**: Easy to personalize with your information
- **SEO Ready**: Optimized for search engines and social sharing

## 🛠️ Technology Stack

- **Frontend Framework**: React 18
- **Styling**: CSS3 with responsive design
- **Build Tool**: Vite
- **UI Components**: Custom CSS components
- **Hosting**: Netlify / Vercel
- **NFC**: Web NFC API integration

## 📦 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/rifff-fin/diganto-nfc-profile.git
   cd diganto-nfc-profile
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Build for production**
   ```bash
   npm run build
   ```

5. **Access the application**
   - Development: `http://localhost:5173`
   - Production: Deploy to Netlify/Vercel

## 🎨 Customization

### Update Your Profile

1. **Personal Information**
   - Edit `src/data/profile.js` or create a context
   - Update name, title, bio, photo

2. **Skills & Expertise**
   - Add your technical skills
   - Include years of experience
   - Categorize by proficiency level

3. **Project Showcase**
   - Add your portfolio projects
   - Include project descriptions
   - Add links to live demos and repositories
   - Upload project thumbnails

4. **Social Links**
   - LinkedIn
   - GitHub
   - Twitter/X
   - Portfolio website
   - Email
   - Phone

### Styling Customization

1. **Colors & Theme**
   ```css
   :root {
     --primary-color: #your-color;
     --secondary-color: #your-color;
     --accent-color: #your-color;
     --text-color: #your-color;
     --background-color: #your-color;
   }
   ```

2. **Fonts**
   - Update font imports in CSS
   - Modify typography in theme

3. **Layout**
   - Adjust spacing and padding
   - Modify component sizes
   - Customize animations

## 🚀 Deployment

### Deploy to Netlify

1. **Connect Repository**
   - Sign in to Netlify
   - Connect your GitHub account
   - Select this repository

2. **Build Settings**
   - Build command: `npm run build`
   - Publish directory: `dist`

3. **Deploy**
   - Netlify automatically deploys on push
   - Access at `yourname.netlify.app`

### Deploy to Vercel

1. **Import Project**
   - Go to Vercel dashboard
   - Click "Import Project"
   - Select GitHub repository

2. **Configure**
   - Framework: Vite
   - Build: `npm run build`
   - Output: `dist`

3. **Deploy**
   - Vercel handles the rest
   - Access at your custom domain

## 📱 NFC Setup & Configuration

### Enable NFC Functionality

1. **Device Requirements**
   - NFC-capable Android device (Android 13+)
   - Browser with NFC API support (Chrome, Firefox, Edge)
   - HTTPS enabled website

2. **Write to NFC Card**
   ```
   Type: URL
   URL: https://yourdomain.com
   ```

3. **Setup Instructions**
   - Use Android NFC Tools app
   - Write the URL to your NFC tag/card
   - Test scanning with your phone

### Browser Compatibility

| Device | Browser | NFC Support |
|--------|---------|------------|
| Android 13+ | Chrome | ✅ Full |
| Android 13+ | Firefox | ✅ Full |
| Android 13+ | Edge | ✅ Full |
| iOS 14+ | Safari | ⚠️ Limited |
| iOS 14+ | Third-party | ⚠️ Limited |

## 📂 Project Structure

```
diganto-nfc-profile/
├── src/
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── Profile.jsx
│   │   ├── Skills.jsx
│   │   ├── Projects.jsx
│   │   ├── Contact.jsx
│   │   └── Footer.jsx
│   ├── styles/
│   │   ├── App.css
│   │   ├── components.css
│   │   └── responsive.css
│   ├── data/
│   │   └── profile.js
│   ├── App.jsx
│   └── main.jsx
├── public/
│   └── assets/
├── index.html
├── vite.config.js
├── package.json
└── README.md
```

## 🎯 Key Features Explained

### Header Section
- Profile photo
- Name and professional title
- Brief tagline or subtitle

### About Section
- Professional bio
- Core competencies
- Key achievements

### Skills Section
- Technical skills with proficiency levels
- Tools and technologies
- Languages and certifications

### Projects Section
- Featured portfolio projects
- Project descriptions
- Live links and GitHub repos
- Technology tags

### Contact Section
- Email
- Phone
- Social media links
- Contact form (optional)

## 🔐 Security & Privacy

- No external tracking (if not needed)
- Client-side only processing
- HTTPS recommended
- No data collection without consent
- GDPR compliant
- Privacy-focused design

## 📈 Performance Optimization

- Code splitting with React
- Lazy loading of images
- Optimized bundle size via Vite
- CSS minification
- Image compression
- Fast Time to Interactive (TTI)

## 🐛 Troubleshooting

### NFC Not Working
- Ensure HTTPS is enabled
- Check device NFC capability
- Verify browser supports Web NFC API
- Test with NFC Tools app first

### Build Issues
- Clear node_modules: `rm -rf node_modules && npm install`
- Clear cache: `npm cache clean --force`
- Check Node version compatibility

### Styling Issues
- Hard refresh browser (Ctrl+Shift+R)
- Check CSS file paths
- Verify Vite config

## 🚀 Performance Metrics

Target Metrics:
- ⚡ First Contentful Paint: < 1.5s
- 🎯 Lighthouse Score: > 90
- 📱 Mobile Score: > 85
- 🔄 Load Time: < 2s

## 🤝 Contributing

Contributions are welcome!
1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Push to branch
5. Submit pull request

## 📄 License

This project is licensed under the MIT License.

## 📞 Contact & Social

- **GitHub**: [rifff-fin](https://github.com/rifff-fin)
- **LinkedIn**: [Abdullah Al Rifat](https://linkedin.com/in/abdul-al-rifat-fin)
- **Email**: rifat.lions.002@gmail.com
- **Portfolio**: [abdullahalrifatportfolio.netlify.app](https://abdullahalrifatportfolio.netlify.app)

---

**Version**: 1.0.0  
**Status**: Production Ready  
**Last Updated**: 2026-05-25
