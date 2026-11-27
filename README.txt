PERSONAL PORTFOLIO WEBSITE
Shahanni Jean F. Bandingon - BSIT, First Year

PURPOSE
A one-page personal portfolio that introduces me, shows my skills, and
shows my certificates. Built with HTML and CSS only (no JavaScript).

FILES INCLUDED
- index.html ........ the website content and structure
- style.css ......... all colors, layout, hover effects, responsiveness
- README.txt ........ this guide
- TEMPLATE-SOURCE.txt  design reference note
- assets/
    profile.jpg ...................... my portrait (About Me)
    certificates/ .................... my certificate images and PDFs
    moodboard.jpg .................... portfolio mood board
    edulab-reference.jpg ............. Edulab layout reference

HOW TO OPEN
1. Extract (unzip) the folder first. Do not open index.html from inside the zip.
2. Keep index.html, style.css, and assets/ together in the same folder.
3. Double-click index.html. It opens in your browser (Chrome, Edge, Firefox).

EXPLAINING THE CODE
index.html
- <header> and <nav> hold the menu. Each link (href="#about") jumps to the
  section with the matching id.
- <main> has five <section> tags: home, about, skills, certificates, contact.
- <footer> holds the name and copyright.
- The mobile menu uses a hidden checkbox and a label (the hamburger icon).
  When it is checked, CSS shows the menu. No JavaScript needed.

style.css (numbered sections with comments)
- :root stores the color palette as variables, like var(--deep-purple).
- Flexbox is used for the navbar and buttons. Grid is used for the About
  layout and the skill, project, and reference cards.
- html { scroll-behavior: smooth; } makes the links scroll smoothly.
- :hover and transition create the hover effects.
- @media (max-width: ...) changes the layout for tablets and phones.
- object-fit: cover keeps images neatly sized without stretching.

EDITING TIPS
- Social links: in the Contact section, replace each href="#" with your link.
- Colors: change the variables at the top of style.css.
