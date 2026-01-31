# Weather App

A simple and elegant weather application that provides real-time weather information for any city in the world.

## Features

- 🔍 **City Search** - Search for weather information by entering any city name
- 🌡️ **Temperature Display** - Shows current temperature in Celsius
- 💧 **Humidity** - Displays humidity percentage
- 💨 **Wind Speed** - Shows wind speed in km/hr
- 🎨 **Dynamic Weather Icons** - Icons change based on weather conditions (Clouds, Clear, Rain, Drizzle, Mist)
- ⚠️ **Error Handling** - User-friendly error message for invalid city names
- 📱 **Responsive Design** - Works on all device sizes

## Technologies Used

- **HTML5** - Semantic markup structure
- **CSS3** - Styling and layout
- **JavaScript (ES6+)** - Async/await, Fetch API
- **OpenWeatherMap API** - Real-time weather data

## Project Structure

```
weather-app/
├── index.html
├── style.css
├── images/
│   ├── search.png
│   ├── clouds.png
│   ├── clear.png
│   ├── rain.png
│   ├── drizzle.png
│   ├── mist.png
│   ├── humidity.png
│   └── wind.png
└── README.md
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection for API calls

### Installation

1. Clone the repository
```bash
git clone https://github.com/your-username/weather-app.git
cd weather-app
```

2. Open the application
```bash
# Simply open index.html in your web browser
# Or use a local server (recommended)
python -m http.server 8000
# or
npx http-server
```

3. Visit `http://localhost:8000` in your browser

## Usage

1. Enter a city name in the search input field
2. Click the search button or press Enter
3. View the current weather information displayed
4. The app will show:
   - City name
   - Current temperature
   - Humidity level
   - Wind speed
   - Appropriate weather icon

## API Information

This application uses the **OpenWeatherMap API**

- **API Key:** `d48036e9a69fa4edbd5977f40860c8a9`
- **Endpoint:** `https://api.openweathermap.org/data/2.5/weather`
- **Units:** Metric (Celsius, km/hr)

## Weather Conditions Supported

- ☁️ Clouds
- ☀️ Clear
- 🌧️ Rain
- 🌦️ Drizzle
- 🌫️ Mist

## Features in Detail

### Real-time Search
The app provides instant weather data as soon as you search for a city. The search button is conveniently positioned next to the input field.

### Error Handling
If an invalid city name is entered, the app displays a helpful error message: "Invalid city name"

### Visual Feedback
- Weather icons change based on current conditions
- Temperature, humidity, and wind speed are clearly displayed
- Responsive layout adapts to different screen sizes

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Future Enhancements

- [ ] 5-day weather forecast
- [ ] Multiple unit options (Fahrenheit, mph)
- [ ] Geolocation support
- [ ] Saved favorite cities
- [ ] Weather alerts
- [ ] Dark mode theme
- [ ] Local storage for search history

## Known Issues

- API key is exposed in the client-side code (for development only)
- Limited to 60 API calls per minute

## Security Note

For production deployment, the API key should be:
- Moved to a backend server
- Protected with environment variables
- Managed through a secure API gateway

## License

This project is open source and available under the MIT License.

## Author

Created as a learning project for weather API integration and JavaScript fundamentals.

## Support

For issues or suggestions, please open an issue on the repository.

---

**Happy Weather Checking!** ⛅
