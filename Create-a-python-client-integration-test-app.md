Follow these steps...

```
mkdir python-client-integration-test-app
cd python-client-integration-test-app/
python3.7 -m venv venv
. venv/bin/activate
pip install Flask
pip install featureflagtech
vi hello.py
export FLASK_APP=hello.py
flask run
```

Use this as the contents for `hello.py`...

```
from flask import Flask
from featureflagtech import FeatureFlag

app = Flask(__name__)


@app.route('/')
def hello_world():
    fft = FeatureFlag({"apiKey": "__API_KEY__"})
    if fft.get("test"):
        return "test flag is ENABLED"
    else:
        return "test flag is DISABLED"
```