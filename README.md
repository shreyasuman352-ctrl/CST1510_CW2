# AlertQuake

AlertQuake tracks recent earthquakes from an API and lets you ask questions about the data using AI.It is built for anyone who wants a quick,easy way to monitor seismic activity.

**Data:** The application uses the USGS Earthquake API
API LINK = https://earthquake.usgs.gov/fdsnws/event/1/query
## Run it

```
python -m pip install -r requirements.txt
python fetch_data.py        # get the data from the API
python load_data.py         # put it in the database
streamlit run main.py       # start the app
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and put your key in it (never upload that file).

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | gets the data from the API |
| `load_data.py` | copies it into the database |
| `main.py`, `pages/` | the Streamlit app |
| `app_model/` | the code: database, users, data, login state, AI |
````
