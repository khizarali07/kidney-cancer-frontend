# KidneyCare Frontend

The KidneyCare frontend is a React app for account access, kidney risk forms, CT image screening, and prediction history. It uses Create React App.

## Run locally

Use Node.js and npm.

```bash
npm install
npm start
```

Create a production bundle with `npm run build`. Run `npm test` to start the React test runner.

## API configuration

Set `REACT_APP_API_BASE_URL` to the Node API and `REACT_APP_FLASK_API_URL` to the model service. The app uses the Node API for accounts and detection records. It sends training and CKD prediction requests to the model service. If the Node API uses an origin allowlist, set `REACT_APP_API_ORIGIN` to the frontend origin.

React embeds these values in the browser bundle. Keep private keys and database credentials on the server.
