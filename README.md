A simple, minimalist personal website with trying to keep things as simple and straightforward as possible.
Write Markdown and push to repo. No static site generator required, no framework knowledge needed.

### Docsify
This template uses [Docsify](https://docsify.js.org/) to render Markdown files as html. Docsify dynamically loads and parses your Markdown files, so you don't need to build or compile anything.
LaTeX addon is included. 
> Note: Docsify doesn't support all Markdown features, you may need to tweak `js/docsify.js` or write extensions for advanced use cases.

### css/awsm.css
[Awsm.css](https://igoradamenko.com/awsm.css/v2/) is a minimal CSS framework that styles native HTML elements without adding extra classes or bloat. It's one of a kind in that regard.
No additional CSS is required, but you can add custom styles in `style.css`.

### css/style.css
This file contains custom styles to tweak the appearance of your site. Link colors added with respect to night mode, where blue links are hard to see.

### js/theme-switcher.js
This script adds a theme switcher to your site. Default is system theme. 

### Fonts
PT Serif from Google Fonts is used as the main font. JetBrains Mono is used for code blocks. You can change fonts in `index.html`.

### Getting Started
1. Clone this repository.
2. Edit `index.html` to set your site title, description, and other settings.
3. Edit `_index.md` to add your homepage content.
4. Write your content in Markdown files in /md/ directory. Note that links should be relative to the /md/ directory and in wiki format. Images should use relative paths as well, like `![Alt text](img/img1.png)`. 
5. Push your changes to your GitHub repository.
6. Host your site using GitHub Pages or any static file hosting service.
