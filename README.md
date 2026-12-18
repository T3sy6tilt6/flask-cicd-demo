![CI](https://github.com/T3sy6tilt6/flask-cicd-demo/actions/workflows/ci.yml/badge.svg)

# flask-cicd-demo

A small Flask web app with a full CI/CD pipeline. Every change is automatically checked, built and deployed.

**Live app:** https://ci-cd-pipeline-auto.onrender.com

## The app

`app.py` serves a single route (`/`) that returns "Hello from my CI/CD pipeline!". It runs with gunicorn inside a Docker container (`python:3.11-slim`).

## Pipeline stages

The GitHub Actions workflow (`.github/workflows/ci.yml`) runs on every push to `main` and on every pull request:

1. **Lint:** flake8 checks code style and catches errors such as unused imports.
2. **Test:** pytest runs `test_app.py` against the app.
3. **Build:** `docker build` confirms the Docker image builds.

Each stage needs the previous one to pass, so a failure in lint stops the test and build jobs.

## How to deploy

1. Create a branch and make your changes.
2. Open a pull request into `main` and wait for all three checks to pass.
3. Merge the pull request.
4. Render detects the new commit on `main` and redeploys automatically (Auto-Deploy: On Commit).

Check progress under **Events** on the Render dashboard.

## Run locally

    pip install -r requirements.txt
    python app.py

Then open http://127.0.0.1:5000.