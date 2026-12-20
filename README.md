# Shoppy Admin Dashboard

An admin dashboard interface built with React, Tailwind CSS and Syncfusion components. All data is sample data from `src/data/dummy.js`. There is no backend.

## Features

- Ecommerce overview with earnings, revenue charts and transactions
- Tables for orders, employees and customers, with paging and, depending on the table, sorting, search, editing or export
- Apps: calendar with drag and drop, kanban board, rich text editor and color picker
- Charts: line, area, bar, pie, financial, color mapping, pyramid and stacked
- Light and dark mode and a selectable theme color, saved in local storage
- Panels for cart, chat, notifications and user profile

## Built with

React, React Router, Syncfusion EJ2 React components, Tailwind CSS, react-icons, Create React App, ESLint with the Airbnb configuration

## Project structure

```
src/App.js        Layout and routes
src/components/   Navbar, sidebar, theme settings, panels and chart components
src/contexts/     Theme, menu and panel state
src/data/         Sample data and images
src/pages/        Dashboard, table, app and chart pages
```

## Getting started

```
npm install
npm start
```

The app opens on `http://localhost:3000`. If npm reports peer dependency conflicts, run `npm install --legacy-peer-deps`.

## Environment variables

| Name | Purpose |
| --- | --- |
| `ESLINT_NO_DEV_ERRORS` | Shows ESLint errors as warnings during development |

## Credits

Based on the Syncfusion dashboard project by JavaScript Mastery (Adrian Hajdin), whose funding file is still included in this repository.

## Status and limitations

Learning project from 2022. It uses older library versions. Syncfusion components are commercial and have their own license terms.
