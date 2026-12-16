# GitHub Pages deployment

The static dashboard files are `index.html`, `styles.css`, and `app.js` in this folder. In the repository settings, choose **Pages → Deploy from a branch**, select the default branch, and choose `/docs` as the folder.

GitHub Pages serves static files only; it does not run the Flask API or the SQLite database. The dashboard's filters and live trip data require the Flask backend to be deployed separately. Once you have a public backend URL, change `API_ROOT` near the top of `app.js` to that backend's `/api/` URL and configure the backend to allow requests from your Pages site. Without that backend, the page can load but its data requests will show an API unavailable message.

For local full-stack use, continue to run Flask from the project root with `python backend/app.py` (or the existing project instructions) and open its local URL. The original Flask-served frontend remains in `../frontend/`.
