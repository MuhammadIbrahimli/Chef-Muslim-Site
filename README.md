# Chef Muslim Website

A responsive, multilingual restaurant website for Chef Muslim. The React application presents restaurant information, a categorized menu, contact details, and an AI-assisted dish finder. The interface includes Russian, Azerbaijani, and English translations.

## Features

- Restaurant landing page with About, Menu, Contact, and footer sections
- Language switching for Russian, Azerbaijani, and English
- Menu filtering and menu data helpers
- AI-assisted dish discovery based on menu items and preferences
- Responsive styling

The current menu data and contact details contain placeholders. See [REQUIRED_DATA.md](REQUIRED_DATA.md) for the content and assets needed to complete the site.

## Development

Requires Node.js and npm.

```bash
git clone https://github.com/MuhammadIbrahimli/Chef-Muslim-Site.git
cd Chef-Muslim-Site
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

## Build

```bash
npm run build
npm run preview
```

The Vite build outputs static files to `dist/`. The repository currently includes a GitHub Pages base path in its Vite configuration.

## Updating menu data

Menu items and categories are defined in `src/utils/menuData.js`. Use the existing `addMenuItems` and `setMenuData` helpers and follow the data requirements in [REQUIRED_DATA.md](REQUIRED_DATA.md).

## Technology

React 18, Vite, JavaScript, and CSS.

## License

See [LICENSE](LICENSE).