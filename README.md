# Markdown Viewer

A lightweight, single-file Markdown editor with a live preview built using **HTML**, **CSS**, and **JavaScript**. The application runs entirely in the browser with no build tools or installation required.

## Features

* 📝 Live Markdown editing
* 👀 Real-time preview
* ☀️ Clean light theme
* 📱 Responsive layout
* 💾 Automatic saving using Local Storage
* 🔒 Safe HTML rendering with DOMPurify
* 📖 GitHub Flavored Markdown (GFM) support
* 🚀 No build process required
* 📄 Single HTML file

## Demo

Simply open the `index.html` file in any modern web browser.

## Getting Started

### Clone the repository

```bash
git clone https://github.com/your-username/markdown-viewer.git
```

### Open the application

No installation is required.

Simply open:

```text
index.html
```

in your preferred web browser.

## Technologies

* HTML5
* CSS3
* Vanilla JavaScript
* Marked.js
* DOMPurify

## Project Structure

```text
.
└── index.html
```

## Supported Markdown Features

* Headings
* Bold & Italic text
* Lists
* Blockquotes
* Links
* Images
* Tables
* Inline code
* Code blocks
* Horizontal rules

## Security

The rendered HTML is sanitized using **DOMPurify** before being displayed, helping protect against Cross-Site Scripting (XSS) attacks when rendering untrusted Markdown.

## Browser Support

The application works in all modern browsers, including:

* Google Chrome
* Microsoft Edge
* Mozilla Firefox
* Safari
* Brave
* Opera

## Future Improvements

* Dark mode toggle
* Syntax highlighting
* Drag & drop `.md` files
* Import and export Markdown files
* Split-pane resizing
* Scroll synchronization
* Word and character counter
* Print to PDF
* Offline version without CDN dependencies
* Progressive Web App (PWA) support

## License

This project is licensed under the MIT License. Feel free to use, modify, and distribute it.

## Acknowledgements

* Marked.js for Markdown parsing
* DOMPurify for secure HTML sanitization
