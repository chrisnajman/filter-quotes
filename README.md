# Filter Quotes

<details>
  <summary><strong id="menu">Menu</strong></summary>

- [Description](#description)
- [Features](#features)
- [JavaScript](#javascript)
- [Accessibility](#accessibility)
- [Theme Toggling](#theme-toggling)
- [Testing and Compatibility](#testing-and-compatibility)
- [How to Run](#how-to-run)
- [Build & Deployment Setup for `/docs` Folder](#build--deployment-setup-for-docs-folder)

</details>

## Description

A lightweight web app for browsing and filtering a collection of quotes by author or tag. Built with semantic HTML and modern vanilla JavaScript, it focuses on accessibility, clear structure, and clean UI design.

[View on GitHub Pages](https://chrisnajman.github.io/filter-quotes)

[Back to menu](#menu)

---

## Features

### Filtering Quotes

- Displays a list of quotes, each containing one or more filter buttons (e.g. author names or tags).
- Clicking a filter button shows only the quotes that include that author or tag.
- The active filter is visually highlighted across all matching buttons.
- A "Clear filters" button resets the list to show all quotes.

### Details dropdown

- Keyboard support: pressing `Escape` closes the currently focused `<details>`.
- ARIA attributes (`aria-expanded`) synchronized with open/close state.

[Back to menu](#menu)

---

## JavaScript

Built with **vanilla ES6 JavaScript**, focusing on modern syntax and browser APIs.

The JavaScript has been split into separate modules, improving code modularity:

- `quotes.js`: Controls the interactive filtering behavior for the quotes list:
  - Selects and caches key DOM elements: the list items (.quote), each quote’s filter buttons, and the "Clear filters" button.
  - Tracks which filter (author or tag) is currently active.
  - Handles click events on quote buttons to apply or remove filters.
    - Clicking a button shows only quotes containing that author or tag.
    - Clicking the same button again resets the view.
  - Updates visual states:
    - Highlights active filter buttons across all matching quotes.
    - Enables and styles the "Clear filters" button when a filter is active.
    - Disables and clears it when no filter is applied.
  - Uses simple helper functions:
    - `applyFilter(selectedValue)` — hides non-matching quotes and updates button states.
    - `filterInactive()` — resets all filters and restores the full quote list.
- `details.js`: Handles `<details>` accessibility and behavior.
  - Syncs `aria-expanded` between `<summary>` and `<details>`.
  - Supports closing via the `Escape` key and restores focus.

### Other

- `loader.js`: See [Loader Git repository](https://github.com/chrisnajman/loader)
- `theme.js`: Handles theme toggling (light/dark mode) and local storage management.

[Back to menu](#menu)

---

## Accessibility

- ARIA attributes (`aria-expanded`) dynamically updated on all `<summary>` elements.
- Escape key support: closes the open `<details>` and returns focus to its `<summary>`.
- Clicking outside a `<nav>` closes only its dropdown menus.

### No JS

If JavaScript is disabled, the loader animation, theme-toggler, mobile menu and filtering cease to function. However, all content remains accessible.

[Back to menu](#menu)

---

## Theme Toggling

The application includes a dark mode and light mode toggle:

- The current theme state is stored in **local storage** and applied automatically on page reload.
- Accessible buttons with appropriate ARIA attributes are used to improve usability.

> [!IMPORTANT]
> Remember to change `const LOCAL_STORAGE_PREFIX` in `js-modules/theme.js` to a unique identifier.

[Back to menu](#menu)

---

## Testing and Compatibility

The application has been tested on the following platforms and browsers:

- **Operating System**: Windows 11
- **Browsers**:
  - Google Chrome
  - Mozilla Firefox
  - Microsoft Edge

### Device View Testing

The layout and functionality have been verified in both browser and device simulation views to ensure responsiveness and usability.

[Back to menu](#menu)

---

## How to Run

1. Clone or download the repository to your local machine.
2. Open the project folder and start a simple HTTP server (e.g., using `Live Server` in VS Code or Python's `http.server` module).
3. Open the project in a modern browser (e.g., Chrome, Firefox, or Edge).

[Back to menu](#menu)

---

## Build & Deployment Setup for `/docs` Folder

If you want to deploy a minified version of this project to **GitHub Pages**, read on.

### 1. Install Required Packages

Run this once in your project root to install dev dependencies:

```bash
npm install
```

### 2. Run the full build process

> [!IMPORTANT]
> Any assets not described in `package.json` must be added. In the current project we don't have an `img` folder. If you create one and add images to it, you have to add this to `copy:assets`, e.g.

#### Current `package.json`

```
"copy:assets": "shx cp -r  site.webmanifest favicon.ico favicon-16x16.png favicon-32x32.png apple-touch-icon.png android-chrome-192x192.png android-chrome-512x512.png docs/",
```

#### Updated `package.json` with "img"

```
"copy:assets": "shx cp -r  img site.webmanifest favicon.ico favicon-16x16.png favicon-32x32.png apple-touch-icon.png android-chrome-192x192.png android-chrome-512x512.png docs/",
```

etc, etc.

Then in the terminal, run:

```bash
npm run build
```

### 3. Deploy to GitHub Pages

Once you've created a repository and pushed the files,

- go to `https://github.com/[your-name]/[your-project-name]/settings/pages`.
- Under "Build and deployment > Branch" make sure you set the branch to `main` and folder to `/docs`.
- Click "Save".

> [!NOTE]
> For a detailed description of the build process, configuration files and npm packages see my [GitHub Pages Optimised Build](https://github.com/chrisnajman/github-pages-optimised-build).

[Back to menu](#menu)
