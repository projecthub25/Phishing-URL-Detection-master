Requirements

Recommended Python version: 3.10.x (best compatibility with ML libraries and pickled models used here)
Minimum: Python 3.8+ (but pickles can break across versions)

Required Python packages (exact names used by pip):

flask

numpy

pandas

scikit-learn==1.1.3 (recommended if you want to load the distributed model.pkl without compatibility patches)

beautifulsoup4

requests

google (used for the from googlesearch import search import — see note)

python-whois

joblib (optional, for saving/loading models)

lxml (optional if BeautifulSoup uses it)

(See the requirements.txt section below for a ready-to-copy block.)

Files in this repo (typical)

app.py — Flask web app (loads model.pkl, handles web requests).

feature.py — feature extraction helpers for URLs (uses bs4, requests, whois, googlesearch).

model.pkl — pre-trained scikit-learn model (pickle).

templates/ — HTML templates (e.g., index.html).

static/styles.css — CSS for the UI.

compat_fix.py (optional) — small compatibility shim for loading older pickles on newer sklearn installs.

requirements.txt — list of Python packages (you'll create or update this).

Step-by-step setup (Windows)

Follow these steps exactly for the most reliable result.

1) Install Python 3.10 (recommended)

Download Python 3.10.x from python.org and install it.

During install, check “Add Python 3.10 to PATH”.

2) Upgrade pip, setuptools, wheel
python -m pip install --upgrade pip setuptools wheel

3) Install dependencies

From the project folder (with the venv active):

pip install -r requirements.txt


If you don't have requirements.txt yet, use the example file content provided later or copy this single-line install:

pip install flask numpy==1.24.4 pandas scikit-learn==1.1.3 beautifulsoup4 requests google python-whois joblib lxml


Note: google is the package name commonly used when code does from googlesearch import search. If from googlesearch import search still fails after installing google, try pip install googlesearch-python or inspect feature.py and adapt accordingly.

4) Ensure model and templates exist

Make sure model.pkl is present in the path app.py expects (same folder or a pickle/ folder). Ensure templates/index.html or your main HTML file and static/styles.css are present.

5) Run the app
python app.py


Open http://127.0.0.1:5000 (or the address printed by Flask) in your browser.