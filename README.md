# Weather Dashboard

A web-based Weather Dashboard built using Python and Flask that provides real-time weather information for a user-specified city through the OpenWeatherMap API.

The application features a simple and interactive user interface with a weather-themed background and a translucent dashboard for displaying current weather conditions.

## Features

- Real-time weather data using the OpenWeatherMap API.
- City-based weather search.
- Current temperature in Celsius (°C).
- Feels-like temperature in Celsius (°C).
- Humidity percentage.
- Current weather condition and description.
- Weather-themed graphical user interface.
- Server-side API response handling.
- Separate API key configuration.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| OpenWeatherMap API | Real-time weather data |
| Requests | HTTP requests and API integration |
| HTML5 | Frontend structure |
| CSS3 | User interface styling |
| Bootstrap 5 | Frontend components |
| Jinja2 | Dynamic HTML rendering |

## System Architecture

```text
User
  |
  v
Weather Dashboard (Frontend)
  |
  v
Flask Backend
  |
  v
OpenWeatherMap API
  |
  v
JSON Weather Response
  |
  v
Data Extraction and Processing
  |
  v
Weather Dashboard (Results)
```

## How It Works

1. The user enters a city name in the weather dashboard.
2. The frontend sends a POST request to the Flask backend.
3. The backend requests weather information from the OpenWeatherMap API.
4. The API returns weather data in JSON format.
5. The backend extracts the temperature, feels-like temperature, humidity and weather description.
6. The processed information is rendered dynamically using Jinja2 templates.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/shahriyarali89-spec/weather-dashboard.git
```

### 2. Navigate to the project directory

```bash
cd weather-dashboard/CODES/Flask-Weather-Dashboard-main
```

### 3. Create a virtual environment

```bash
python3 -m venv env
```

Activate the virtual environment on Linux:

```bash
source env/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the API key

Create an account on [OpenWeatherMap](https://openweathermap.org/) and obtain an API key.

Create a file named `api_key.py` inside the application directory.

```python
API_KEY = "YOUR_OPENWEATHERMAP_API_KEY"
```

The API key file is intended for local use and should not be committed to GitHub.

### 6. Run the application

```bash
python app.py
```

Open the following URL in your browser:

```text
http://127.0.0.1:5000
```

## Usage

- Enter a city name in the search field.
- Click the **Get Weather** button.
- View the current weather conditions, temperature, feels-like temperature and humidity.

## API Integration

The application uses the OpenWeatherMap Current Weather API.

```text
https://api.openweathermap.org/data/2.5/weather
```

Request parameters:

| Parameter | Description |
|---|---|
| `q` | City name |
| `units` | Metric units |
| `appid` | OpenWeatherMap API key |

## Future Enhancements

- Multi-day weather forecasts.
- Dynamic backgrounds based on weather conditions.
- Automatic location detection.
- Wind speed and atmospheric pressure information.
- Improved error handling.
- Mobile-friendly interface improvements.
- Celsius and Fahrenheit conversion.

## Author

**Shahriyar Ali**

GitHub: [shahriyarali89-spec](https://github.com/shahriyarali89-spec)