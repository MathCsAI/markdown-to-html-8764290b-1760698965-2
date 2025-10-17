# Vanilla Markdown Editor with Tabs

A single-page web application demonstrating a client-side Markdown editor with tabbed navigation to switch between rendered HTML and the original Markdown source. Built purely with vanilla HTML, CSS, and JavaScript, leveraging CDN-hosted libraries for Markdown parsing and syntax highlighting.

## Features

*   **Vanilla Stack**: No build tools, frameworks, or complex setups. Just plain HTML, CSS, and JavaScript.
*   **Tabbed Interface**: Easily switch between "Rendered HTML" (live preview) and "Original Markdown" (source editor) views.
*   **Content Synchronization**: Changes made in the "Original Markdown" tab are immediately reflected in the "Rendered HTML" tab.
*   **Markdown Parsing**: Uses the `marked.js` library to convert Markdown text into HTML.
*   **Syntax Highlighting**: Code blocks within the rendered HTML are automatically highlighted using `highlight.js`.
*   **Responsive Design**: Adapts gracefully to different screen sizes for a professional user experience.
*   **Error Handling & Loading States**: Basic considerations for client-side functionality, although extensive loading states are not required for this instant-rendering app.

## Technologies Used

*   **HTML5**: Structure and content.
*   **CSS3**: Styling and responsive design.
*   **JavaScript (ES6+)**: Client-side logic and DOM manipulation.
*   **marked.js**: A Markdown parser and compiler. Loaded via CDN.
    *   CDN Link: `https://cdn.jsdelivr.net/npm/marked/marked.min.js`
*   **highlight.js**: A syntax highlighter. Loaded via CDN.
    *   CDN JS Link: `https://cdn.jsdelivr.net/npm/@highlightjs/cdn-assets/highlight.min.js`
    *   CDN CSS Link: `https://cdn.jsdelivr.net/npm/@highlightjs/cdn-assets/styles/github.min.css`

## Setup and Usage

This application is designed for extreme simplicity. No installation or complex setup is required.

1.  **Save the files**: Save the provided `index.html`, `README.md`, and `LICENSE` files into a single directory.
2.  **Open `index.html`**: Double-click the `index.html` file in your web browser.

The application will load directly in your browser. You can start typing Markdown into the "Original Markdown" tab, and then switch to the "Rendered HTML" tab to see the live preview with syntax highlighting.

## Project Structure

```
.
├── index.html
├── README.md
└── LICENSE
```

*   `index.html`: Contains the complete HTML structure, embedded CSS, and JavaScript logic for the single-page application.
*   `README.md`: This file, providing project documentation.
*   `LICENSE`: The MIT License file.

## Code Explanation

The JavaScript code is embedded directly within `index.html` for simplicity and to meet the "single-page web application" requirement without build tools.

1.  **DOM Content Loaded**: All JavaScript execution is wrapped in a `DOMContentLoaded` listener to ensure the HTML structure is fully parsed before script execution.
2.  **Element References**: Key HTML elements (`#markdown-source`, `#markdown-output`, tab buttons) are selected using `document.getElementById()`.
3.  **Initial Content**: The `#markdown-source` textarea is pre-populated with example Markdown content. This ensures the application has content upon loading and satisfies the requirement for the source to not be empty.
4.  **`renderMarkdown()` Function**:
    *   Takes the current `value` from `#markdown-source`.
    *   Uses `marked.parse()` to convert this Markdown into HTML.
    *   Sets the resulting HTML to the `innerHTML` of `#markdown-output`.
    *   Selects all `<code>` elements within `<pre>` tags inside `#markdown-output` and applies `hljs.highlightElement()` to them for syntax highlighting.
5.  **`switchTab()` Function**:
    *   Manages the visibility of `#markdown-output` and `#markdown-source` based on the active tab.
    *   Updates the `active` CSS class on tab buttons to visually indicate the current tab.
    *   Crucially, it calls `renderMarkdown()` when switching to the "Rendered HTML" tab to ensure the preview is always up-to-date.
6.  **Event Listeners**:
    *   Click listeners on the tab buttons (`#tab-rendered`, `#tab-source`) trigger the `switchTab()` function.
    *   An `input` event listener on `#markdown-source` (the textarea) calls `renderMarkdown()` every time the content changes, enabling the live preview and keeping the output in sync.
7.  **Initial Display**: `switchTab('rendered')` is called once on `DOMContentLoaded` to set the initial view to the rendered HTML.

## Best Practices & Considerations

*   **Vanilla JS**: Adheres strictly to vanilla HTML, CSS, and JavaScript, avoiding any frameworks or build tools.
*   **CDN-based Libraries**: All external libraries (`marked.js`, `highlight.js`) are loaded directly from CDNs using `<script src="...">` tags, as required.
*   **Responsiveness**: Basic responsive CSS is included to ensure a good user experience on various devices.
*   **Accessibility**: Semantic HTML elements are used. Tab functionality is implemented with standard buttons.
*   **Performance**: For client-side, instant rendering of small to medium Markdown content, performance is excellent. For very large documents, one might debounce the `