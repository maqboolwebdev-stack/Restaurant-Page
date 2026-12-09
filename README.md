# Restaurant Page

## Live Demo

[View the live website](https://maqboolwebdev-stack.github.io/Restaurant-Page/)

## About the Project

Ember & Olive is a restaurant website. It has a home page, a food menu, and an about page. Visitors can use the navigation buttons to move between these sections.

The home page introduces the restaurant and shows a special dish. The menu page lists food in categories, with a description and price for each item. The about page shares the restaurant's story, opening hours, location, and phone number.

## Technologies

- **HTML** provides the page structure.
- **CSS** styles the pages and supports different screen sizes.
- **JavaScript (ES modules)** creates and changes the page content when a visitor selects a section.
- **Webpack** combines the files and creates the production build.
- **Babel** helps prepare JavaScript for modern browsers.
- **Lenis** adds smooth scrolling.

## Run the Project on Your Computer

You need Node.js and npm installed.

1. Clone this repository:

   ```bash
   git clone https://github.com/maqboolwebdev-stack/Restaurant-Page.git
   ```

2. Open the project folder:

   ```bash
   cd Restaurant-Page
   ```

3. Install the project packages:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

Webpack opens the website in your browser. The development server updates the page as you work.

## Build for Production

Run this command to create the production files in the `dist` folder:

```bash
npm run build
```

## Project Structure

- `src/home/` contains the home page.
- `src/menu/` contains the menu page and its food data.
- `src/about/` contains the about page.
- `src/styles/` contains shared styles.
- `src/cursor/` contains the custom cursor.
- `src/index.js` loads the page modules and styles.
- `dist/` contains the production build.

## What I Practised

This project helped me practise JavaScript modules, working with the DOM, event listeners, CSS, and using Webpack to build a website.
