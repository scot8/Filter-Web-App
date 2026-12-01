# Filter Web App

A Node.js and Express web app with a MySQL database that filters data and shows it in EJS pages.

## Files

| File | Purpose |
|---|---|
| `server.js` | Express server (port 3000) |
| `queries.js`, `config.js` | MySQL queries and connection settings |
| `index.ejs` | Page template |
| `script.js`, `styles.css` | Front-end behaviour and styling |
| `FilterApp.mp4` | Video demo |
| `Filter-WebApp.rar` | Archived copy of the project |

## Run it

1. Set your MySQL connection details in the config.
2. Install and start:
   ```bash
   npm install express ejs mysql
   node server.js
   ```
3. Open http://localhost:3000.
