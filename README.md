This repository contains the implementation of Lab3, focusing on advanced CSS styling using the SCSS preprocessor, 7-1 Architecture, and Responsive Design.

The main goal was to transform a raw HTML structure (from Lab2) into a fully styled, responsive website using modern SCSS techniques without relying on external CSS frameworks like Bootstrap.

What i did?
6 points:
— Architecture 7–1: folders abstracts, base, layout, components, pages.
Connection with main.scss.
— Mixins: _mixins.scss and _grid.scss files.
— Adaptive:Variables $mobile, $tablet, $desktop and their use in the grid and header.

10 points:
— Utility/Print: utility classes and styles for printing in _utilities.scss.
— Animations: @keyframes slideUp to create a staggered entrance effect for grid items on page load.

12 points:
— Custom grid mixin: row-flex and column logic in _grid.scss.

How start my project?
1. Make sure you have:
— Node.js and Git

2. Open a terminal and run the commands:

  #1. Clone the repository
    git clone ...
  
  #2. Go to the project folder
    cd WebLab3

  #3. Install dependencies
    npm install

3. Run Dev Server/Build the project
  npm run dev:vite
  npm run build
    
Key Achievements:
## Academic honesty / AI usage
- Keep a weekly **DEVLOG.md** and **Prompts.md** if AI was used.
- Unique prefixes in class/selectors encouraged to reduce plagiarism.
