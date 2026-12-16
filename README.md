# RR# Option Chain Analyzer

Streamlit ऐप जो NIFTY/BANKNIFTY की option chain और analysis दिखाता है।

## Features
- Live option chain (CE/PE, OI, IV, LTP)
- PCR, Max Pain, OI change चार्ट
- Greeks (Delta, Gamma, Theta, Vega)

## Setup
1. `git clone <repo-url>`
2. `pip install -r requirements.txt`
3. `.streamlit/secrets.toml` बनाओ:
   API_KEY = "your_key"
   ACCESS_TOKEN = "your_token"
4. `streamlit run app.py`

## Deploy
share.streamlit.io पर repo जोड़ो और Secrets में keys paste करो।

## Disclaimer
यह सिर्फ़ शैक्षिक उद्देश्य के लिए है, निवेश सलाह नहीं।
