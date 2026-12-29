# Social Media UI
 
A responsive social media user interface built with Bootstrap and Sass for the Noroff CSS Frameworks course assignment.
 
**Live site:** https://cssframeworks.vercel.app
 
![The feed page, with search, sorting and post cards](screenshots/feed.webp)
 
## Features
 
- Login page with form validation
- Feed page with posts, search, sorting and a form to create a post
- Profile page with user information and posts
- Navigation that matches the page: the login page only shows the logo, while the feed and profile pages show Feed, Profile and Log out
- Custom light theme, built with Bootstrap's Sass variables
- Responsive design with a mobile navigation menu
- Visible focus outlines for keyboard users
 
![The login page with the custom light theme](screenshots/login.webp)
 
## Built With
 
- HTML
- Bootstrap 5 (installed via npm, JavaScript loaded from the jsDelivr CDN)
- Sass
- Vercel
 
## Getting Started
 
### Install dependencies
 
```
npm install
```
 
### Compile Sass while you work
 
```
npm run dev
```
 
This watches `scss/styles.scss` and compiles it to `css/styles.css`.
 
### Compile minified CSS
 
```
npm run build:css
```
 
### View the site
 
Open `index.html` with Live Server in VS Code, or directly in your browser. The compiled `css/styles.css` is committed, so the site also works without running Sass.
 
## Project Structure
 
```
index.html          Login page
feed/index.html     Feed page
profile/index.html  Profile page
scss/styles.scss    Bootstrap theme variables and custom styles
css/styles.css      Compiled CSS
```
 
## Improvements (Portfolio 2)
 
- **Navigation:** The navigation now matches whether the user is logged in, and the current page is marked with `aria-current` for screen readers.
- **Custom Bootstrap theme:** Replaced the default dark theme with a light theme by setting Bootstrap's Sass variables before importing it, instead of overriding styles with extra CSS.
- **Deployment:** Removed the committed `node_modules` folder, loaded Bootstrap's JavaScript from a CDN, and deployed the site to Vercel.
 
## Author
 
**Lloyd Bjelland**
 
- [Portfolio](https://lloydbjellandportfolio.netlify.app)
- [GitHub](https://github.com/Bjelland14)