STUDENT PORTFOLIO WEBSITE

FILES
- index.html: page content and sections
- style.css: design, colors, layout, responsive styles
- script.js: mobile navigation, active menu, year, contact email form

EDIT BEFORE PUBLISHING
1. Open index.html and replace the sample introduction, education placeholders, project descriptions and links.
2. Replace your-email@example.com in BOTH index.html and script.js with your real email.
3. Replace the GitHub and LinkedIn placeholder URLs with your own profile links.
4. To add a profile photo, create an images folder, put your image there as profile.jpg, then replace the initials div in index.html with:
   <img src="images/profile.jpg" alt="Kean Lawrence Daguino">
   Add styling for .portrait-frame img in style.css if desired:
   .portrait-frame img { width:100%; height:100%; object-fit:cover; }

RUN LOCALLY
Open the folder in VS Code. Open index.html in your browser, or use the Live Server extension.

PUBLISH WITH GITHUB PAGES
1. Create a new public repository on GitHub, for example kean-portfolio.
2. Upload index.html, style.css, script.js and README.txt to the repository root.
3. In the repository, open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select branch main and folder /(root), then Save.
6. Wait a few minutes. Your site will be at:
   https://YOUR-GITHUB-USERNAME.github.io/kean-portfolio/
