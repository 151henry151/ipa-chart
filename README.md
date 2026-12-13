# IPA chart

Version 0.1.1. An interactive phonetic alphabet chart with pronunciation audio, reference pages, and an English-to-IPA endpoint. The deployed hromp.com site serves the chart at `/ipa/` (also linked as `/phonetic-alphabet/`) and proxies its API under `/ipa/api/`.

## Run

Use Python 3 and a virtual environment:

```sh
python3 -m venv .venv
. .venv/bin/activate
pip install Flask flask-cors 'gruut[en]'
python server.py
```

Open http://127.0.0.1:5000/. The backend accepts JSON such as `{"text":"hello"}` at `POST /ipa` and returns an `ipa` string. The standalone chart pages and audio can also be served with a static HTTP server.

## Production

The deployed startup uses `debug=False` and binds to `127.0.0.1:5000`, behind the existing nginx proxy. Keep the API private to that proxy. This release records those existing startup settings; it does not require a service restart when synchronizing the repository.

The audio and teaching materials retain their original credits in the reference pages.
