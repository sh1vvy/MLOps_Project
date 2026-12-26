# Salary prediction, from model to container

A college MLOps exercise: train a tiny model, put it behind a web page, then package and deploy it. The point was the pipeline, not the prediction. The model is a linear regression fitted to eight rows.

## Run it

With Docker:

```bash
docker build -t salary-prediction .
docker run -p 3000:3000 salary-prediction
```

Or with Python 3.9:

```bash
pip install -r requirements.txt
python application.py
```

Then open http://localhost:3000 and enter years of experience, a test score and an interview score as whole numbers.

## What's where

| | |
|---|---|
| `model.py`, `hiring.csv` | Trains the model and saves `model.pkl` |
| `application.py`, `templates/`, `static/` | The Flask app and its page |
| `Dockerfile` | The container |
| `jenkins_script.txt` | A Jenkins pipeline that builds and runs the container |
| `deployment.yaml` | A Kubernetes deployment |

The page design is based on [this CodePen](https://codepen.io/frytyler/pen/EGdtg).
