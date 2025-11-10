🌦️ Live Weather Dashboard

A responsive web application that displays real-time weather information for any city using OpenWeatherMap API.
Built with HTML, CSS, and JavaScript (or React, if applicable).

🚀 Features

🌍 Search weather by city name

📅 Shows current date & time

🌡️ Displays temperature, humidity, wind speed, and weather description

🖼️ Dynamic weather icons based on real-time conditions

📱 Responsive design for desktop and mobile devices

☁️ Real-time data fetched using OpenWeatherMap API

🧰 Tech Stack
Frontend	API	Styling	Hosting
HTML5 / CSS3 / JavaScript	OpenWeatherMap API	CSS / Bootstrap / Tailwind	GitHub Pages / Netlify
📦 Installation

Clone this repository

git clone https://github.com/your-username/live-weather-dashboard.git
cd live-weather-dashboard


Open the project

If it’s a basic HTML project:
👉 Just open index.html in your browser.

If it’s React-based:

npm install
npm start


Set up API Key

Go to OpenWeatherMap

Sign up and get your API Key

Open your script.js (or .env file if React)

Replace:

const apiKey = "YOUR_API_KEY_HERE";

🖼️ Screenshots
<img width="1168" height="692" alt="image" src="https://github.com/user-attachments/assets/c96505ad-ab54-4178-bf32-d49148dc0780" />


	
⚙️ Project Structure
📂 live-weather-dashboard
 ┣ 📜 index.html
 ┣ 📜 style.css
 ┣ 📜 script.js
 ┣ 📂 assets/
 ┃ ┗ 📂 icons/
 ┣ 📂 screenshots/
 ┗ 📜 README.md

📡 API Reference

Base URL:

https://api.openweathermap.org/data/2.5/weather?q={city name}&appid={API key}


Example:

https://api.openweathermap.org/data/2.5/weather?q=Chennai&appid=YOUR_API_KEY

💡 Future Enhancements

5-Day Weather Forecast

Dark/Light Theme Mode

User Location Auto-Detection

Add Air Quality Index (AQI) data

🧑‍💻 Author

[Abinesh A]
