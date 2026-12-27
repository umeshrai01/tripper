# Smart Travel Planner

Travel itinerary planner built with LangGraph, Gemini, Tavily search, OpenWeatherMap, and Streamlit.

![Agent Workflow](https://github.com/user-attachments/assets/a3a2f537-2d8e-408f-82f7-39e27687a486)

Demo recording: https://github.com/user-attachments/assets/14219582-fc02-44ba-bb86-a9bd89bd9854

## Workflow

1. `Trip Attractions` (`src/workflow.py`, `src/node.py`): Uses `gemini-2.5-pro` bound to Tavily tools (`Search_attraction`, `Search_key_restaurant`, `Search_possible_transportation` in `src/tool_aggregator.py`) to gather destination information.
2. `Analyze_Weather` (`src/tools/weather_analysis.py`): Fetches current weather conditions and temperature via `pyowm`.
3. `Finalize Plan` (`src/prompt.py`): Parses gathered context into a structured Pydantic `FinalPlanner` JSON response rendered in `app.py` across attractions, lodging, local transport, weather advice, and a daily itinerary.

## Setup

```bash
git clone https://github.com/umeshrai01/tripper.git
cd tripper
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file with the required keys:

```env
GOOGLE_API_KEY=your_google_api_key
TAVILY_API_KEY=your_tavily_api_key
OWM_API_KEY=your_openweathermap_api_key
```

You can verify API connectivity with `python test_api_keys.py`, then start the app:

```bash
streamlit run app.py
```
