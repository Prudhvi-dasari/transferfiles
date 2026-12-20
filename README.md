# transferfiles

A multi-page file-transfer web app modeled on TransferNow. The frontend includes upload, download, account and dashboard pages. Its browser code uses Firebase Authentication, Firestore and Storage.

The repository lists a deployment at https://transferfiles.vercel.app.

## Local development

Prerequisites: Node.js and npm. From a terminal:

    git clone https://github.com/Prudhvi-dasari/transferfiles.git
    cd transferfiles
    npm ci
    npm run dev

Open the local URL printed by Vite. The configuration binds the development server to the local network and proxies /api to port 3000.

## Firebase configuration

The client configuration is currently in src/firebase.js. For isolated testing, use your own Firebase project and configure Authentication, Firestore and Storage with appropriate rules. The .env.example file documents server-side Firebase settings; never commit service-account private keys or other secrets.

## Backend status

The start and server scripts in package.json and the API entry point in api/index.js refer to a root server.js file that is not present in this checkout. Restore or provide the backend before relying on those scripts or API routes. The setup has not been tested here.

## Build and preview

Run npm run build to create the Vite build, then npm run preview to preview it locally. The build configuration lists the individual HTML pages as entry points.

## Project layout

The root HTML files provide the main, pricing, features, contact, FAQ, download, login, registration and dashboard pages. src/main.js contains client interactions; src/style.css contains styles; src/firebase.js initializes Firebase services. api/index.js is the API entry point.

## Contributing

Discuss substantial changes in an issue first. Fork the repository, make a focused change on a branch, test it and open a pull request describing the change. Please do not include credentials or private data.

## License

No LICENSE file was present at the repository root when this README was added. Contact the maintainer about reuse terms.

## Continuous integration

GitHub Actions runs npm ci and npm run build on pushes and pull requests. This checks the frontend build only; it does not test uploads, downloads, or the deployed backend.
