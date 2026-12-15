# Priyansh Jain — Personal Portfolio

A personal portfolio website showcasing my web-development journey, technical skills, and hands-on HTML and CSS projects. The site includes a home page, an about section, a skills overview, a dedicated projects gallery, and contact links.

## ✨ Features

- **Portfolio landing page** introducing Priyansh Jain and his work.
- **Animated loading screen** with a custom arch illustration, progress indicator, and skip button.
- **About section** presenting background and learning journey.
- **Skills section** highlighting technical skills.
- **Projects gallery** with cards that open individual project pages.
- **Responsive navigation** linking the main portfolio sections and projects page.
- **Visual design** inspired by Jaipur blue pottery and marigold colours, with jharokha-style arch motifs.
- **Motion and interaction** including hover effects, CSS animations, and smooth scrolling.
- **Contact and social links** for getting in touch.

## 🧰 Built With

- HTML5
- CSS3
- JavaScript (for page interactions and the loading screen)
- Font Awesome (icons)
- Google Fonts — Bricolage Grotesque and Figtree
- Firebase Hosting configuration

## 📁 Project Structure

```text
Portfolio/
├── index.html             # Main portfolio page
├── projects.html          # Complete projects gallery
├── style.css              # Main stylesheet
├── favicon.png
├── assets/                # Portfolio images and visual assets
├── projects/              # Individual HTML/CSS projects
├── public/                # Firebase Hosting public directory
│   ├── index.html
│   ├── style.css
│   ├── assets/
│   └── projects/
├── firebase.json          # Firebase Hosting configuration
└── .firebaserc             # Firebase project association
```

The `public/` directory is configured as the Firebase Hosting deployment directory. Keep the root and `public/` copies in sync when making changes intended for the deployed site.

## 🖥️ Run Locally

This is a static website and does not require a package installation or build step.

1. Download or clone this repository.
2. Open the `Portfolio` folder.
3. Open `index.html` in your browser.

For a local development server, you can use the **Live Server** extension in Visual Studio Code or any static-file server.

## 🚀 Deploy to Firebase Hosting

The repository includes a `firebase.json` file configured to serve the `public` directory.

1. Install the Firebase CLI:
   ```bash
   npm install -g firebase-tools
   ```
2. Sign in:
   ```bash
   firebase login
   ```
3. From the project directory, select or confirm the Firebase project:
   ```bash
   firebase use --add
   ```
4. Deploy:
   ```bash
   firebase deploy
   ```

Make sure the correct Firebase project is selected before deploying.

## 📚 Projects Included

The projects page currently showcases examples such as:

- Background Image
- Newspaper Layout
- Flexbox Layout
- Image Gallery
- Profile Card
- Navigation Bar Design
- HTML Table Structure
- Sidebar Navigation
- CSS Box Model Structure
- CSS Animation Examples
- Login Form Layout
- Pushkar Website
- Alex Tepito
- Advertisement
- Interactive Card
- Profile Card
- Tech Event Banner

Each project is available from its corresponding card on the **Projects** page.

## 🎯 Purpose

This portfolio is a collection of practical exercises and projects created while learning web development. It demonstrates my progress with HTML, CSS, page layouts, navigation, styling, and introductory JavaScript interactions.

---

**Created by Priyansh Jain**
