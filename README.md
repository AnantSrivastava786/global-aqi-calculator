# 🌍 Global Real-Time AQI Tracker

**Live Demo:** https://anantsrivastava786.github.io/global-aqi-calculator/

## 📌 Project Overview
The Global Real-Time AQI Tracker is a dynamic, front-end web application that allows users to monitor the Air Quality Index (AQI) of any location worldwide. Built with a focus on user experience and reliable data retrieval, the application dynamically adjusts its UI based on real-time environmental health metrics.

## 🚀 Key Features
* **Real-Time Data Retrieval:** Fetches live air quality data, including the dominant pollutant and last updated timestamp.
* **Smart Radius Expansion Engine:** Implements a custom fallback algorithm. If a specific city lacks an active sensor, the app uses reverse-geocoding to intelligently expand the search radius (Neighborhood -> City -> District -> State) to guarantee the nearest available data point.
* **Geolocation Integration:** Allows users to fetch local AQI data using their device's built-in GPS.
* **Dynamic Autocomplete:** Features a debounced search bar that suggests available sensor stations globally as the user types.
* **Responsive UI/UX:** The interface dynamically changes color codes (Good, Moderate, Unhealthy, Hazardous) based on standard AQI health parameters.

## 💻 Tech Stack
* **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
* **Architecture:** Single Page Application (SPA) logic using the `Fetch API` for asynchronous data handling.

## 🔌 APIs Integrated
1. **World Air Quality Index (WAQI) API:** Provides the core air quality metrics, station data, and health parameters.
2. **OpenStreetMap Nominatim API:** Handles forward and reverse geocoding to translate user search terms and GPS coordinates into actionable map data.

## 🧠 Technical Highlights for Reviewers
* **Error Handling:** Designed to fail gracefully. If API limits are reached or sensors are offline, the user is alerted with clean UI prompts rather than console errors.
* **Debouncing:** The search autocomplete implements a `setTimeout` debounce function to limit API calls, optimizing performance and reducing unnecessary network requests.
