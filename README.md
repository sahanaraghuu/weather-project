# Weather App (Console Version)

This Python project fetches real-time weather data for any city using the OpenWeatherMap API.

## Features
- Get current weather conditions
- Temperature in Celsius
- Humidity and wind speed
- Error handling for invalid cities

## Requirements
- Python 3.x
- `requests` and `python-dotenv` libraries

## Installation & Setup
1. Clone or download this project.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Get a free API key from [OpenWeatherMap](https://home.openweathermap.org/users/sign_up)
4. Create a `.env` file in the project root and add:
   ```
   WEATHER_API_KEY=your_api_key_here
   ```
5. Run the app:
   ```bash
   python weather.py
   ```

## Example Output
```
Enter city name: Chennai
Weather in Chennai: Clear sky
Temperature: 32°C
Humidity: 60%
Wind Speed: 4.1 m/s
```

---
**Author**: Sahana R  
