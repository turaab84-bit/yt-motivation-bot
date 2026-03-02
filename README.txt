
YT Motivation Shorts Bot
=========================

1) Install system packages:
   sudo apt install ffmpeg python3-venv

2) Create venv:
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt

3) Copy config.example.json to config.json and edit paths.

4) Add:
   - Piper voice model (.onnx + .json)
   - Anton font file
   - YouTube OAuth client_secret.json

5) Run:
   streamlit run app.py
