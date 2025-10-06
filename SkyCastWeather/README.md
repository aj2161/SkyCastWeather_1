# SkyCast Weather App

A Flask-based weather application with real-time weather data, 5-day forecasts, and AI-powered summaries.

## Features
- Real-time weather data for any city worldwide
- 5-day detailed forecasts
- AI-generated conversational weather summaries (Google Gemini)
- Animated backgrounds based on weather conditions
- Recent searches with local storage
- Responsive design

## Tech Stack
- **Backend:** Flask, Python 3.11, Gunicorn
- **Frontend:** Bootstrap 5, Vanilla JavaScript
- **APIs:** OpenWeather API, Google Gemini AI

## Deployment

### Environment Variables Required
- `OPENWEATHER_API_KEY` - Get from https://openweathermap.org/api
- `GEMINI_API_KEY` - Get from https://aistudio.google.com/apikey
- `SESSION_SECRET` - Any random secure string

### Deploy to Render
1. Connect your GitHub repository
2. Render will auto-detect the `render.yaml` file
3. Add the environment variables above
4. Deploy!

### Local Development
```bash
pip install -r requirements.txt
python app.py
```
Visit http://localhost:5000

## Files
- `app.py` - Main Flask application
- `requirements.txt` - Python dependencies
- `Procfile` - Render/Heroku deployment
- `render.yaml` - Render configuration
- `static/` - CSS and JavaScript
- `templates/` - HTML templates
