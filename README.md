# INAYA GHOST DETECTOR
A Flask horror-entertainment website with a larger optional webcam preview, animated red radar, occasional fictional red warning signals, and a faint shadow silhouette effect.

## Credits
- Created & presented by: জারিফ আয়মান সিয়াম
- Special credit: মারওয়া মাসুম মারিয়া

## Important
This is a fictional entertainment simulation. It does not detect real ghosts or paranormal activity. The shadow silhouette and red alerts are visual effects, and scan readings are randomly generated. Camera access is optional; the preview stays locally in the browser and is not uploaded or stored by this app.

## Run locally
1. Install Python 3.10+.
2. Run `pip install -r requirements.txt`.
3. Run `python app.py`.
4. Open `http://127.0.0.1:5000`.

## Deploy
For Railway: build command `pip install -r requirements.txt`; start command `gunicorn app:app`. Set `SECRET_KEY` to a long random environment variable. Use HTTPS for browser camera permission.
