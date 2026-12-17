# Jyothi Swarupa – Personal Portfolio

A 12-page responsive portfolio website built with **HTML5 and CSS3 only**.

## Pages
1. Home
2. About
3. Education
4. Technical Skills
5. Soft Skills
6. Projects
7. Achievements
8. Acting & Modeling
9. Hobbies
10. Gallery
11. Resume
12. Contact

## Run the website
1. Extract the ZIP file.
2. Open the `JYOTHI-SWARUPA-PORTFOLIO` folder in VS Code.
3. Open `index.html` in your browser. You can also use the VS Code Live Server extension.
4. Use the navigation bar to visit all 12 pages.

## Add your profile photo
1. Copy your chosen photo into `assets/images/profile/`.
2. In `index.html`, find the `.portrait-placeholder` block.
3. Replace it with:
   `<img class="profile-photo" src="assets/images/profile/your-photo.jpg" alt="Jyothi Swarupa">`
4. Add this CSS to `css/home.css`:
   `.profile-photo{width:min(300px,80vw);aspect-ratio:4/5;object-fit:cover;border-radius:160px 160px 35px 35px;border:1px solid rgba(188,170,255,.4);z-index:2}`

## Add gallery images
Replace the placeholder `<div class="gallery-placeholder">...</div>` blocks in `pages/gallery.html` with image elements, for example:
`<img src="../assets/images/gallery/photo1.jpg" alt="Nature photography">`
Add CSS:
`.gallery-grid img{width:100%;height:240px;object-fit:cover;border-radius:18px;border:1px solid var(--line)}`

## Add your resume PDF
Copy your PDF into `assets/resume/`, then change the Resume page link to:
`<a class="btn" href="../assets/resume/Jyothi-Swarupa-Resume.pdf" download>Download Resume</a>`

## Important notes
- The contact form is a front-end visual template only. It does not send messages until connected to a form service or backend.
- No JavaScript or framework is used.
- The project uses Google Fonts through an online font import; system fallback fonts will be used if offline.
- Confirm all personal details and project descriptions before publishing. Add only photos and contact information you are comfortable sharing publicly.
