# Zack Neural Engine · React portfolio

The portfolio includes a language switcher, ERP examples and a multistep form. [main.jsx](src/main.jsx) mounts the app. [App.jsx](src/App.jsx) handles interactions. Use Node.js and npm. Open the URL printed by the development server.

## Terminal

Run these commands from the repository root.

```sh
npm install
# Build before starting the development server
npm run build
npm run dev
```

## Development notes

Select an ERP, switch languages and return to the form. If a selection disappears, inspect `activeERP`, `lang` and `formStep` in React DevTools. Validating one step should preserve data from previous steps.

Run `npm run preview` to inspect the production build. Check typography offline as well, since the CSS imports external fonts.
