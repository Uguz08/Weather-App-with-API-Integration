Skycast — Weather App with API Integration

A responsive weather web app built with HTML, CSS and vanilla JavaScript. No frameworks, no API keys.

Features
🔍 City search with autocomplete suggestions
📍 My location — weather for your current position (browser Geolocation)
🗺️ Search on map — click anywhere on an interactive map to get the weather there
🖼️ City image — photo of the city loaded from Wikipedia
👕 What to wear / umbrella hint — advice based on feels-like temperature, rain chance and wind
⚖️ City comparison — compare current weather of two cities side by side
📅 7-day forecast
📱 Responsive design (desktop, tablet, mobile)
APIs used
API	Purpose
Open-Meteo Forecast	current weather + 7-day forecast
Open-Meteo Geocoding	city name → coordinates
Nominatim (OpenStreetMap)	coordinates → city name
Wikipedia REST API	city image
Leaflet + OpenStreetMap tiles	interactive map
Installation
bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

No dependencies to install.

Launch

Option 1 — just open index.html in your browser.

Option 2 — local server (recommended, needed for geolocation in some browsers):

bash
# Python
python -m http.server 8000
# then open http://localhost:8000
Project structure
├── index.html   # page markup
├── style.css    # styles
├── script.js    # logic + API calls
└── README.md
How it works
The city is converted to coordinates (Geocoding API).
Coordinates are sent to Open-Meteo to get current weather and the daily forecast.
The app builds clothing/umbrella advice from the data and shows a city photo from Wikipedia.
Map clicks and "My location" use reverse geocoding to find the place name.
Deploy on GitHub Pages

Repo → Settings → Pages → Deploy from a branch → main / root. Your site will be live at https://<your-username>.github.io/<your-repo>/.

Author

<your name> — Web Programming and Design, Frontend, Week 10
