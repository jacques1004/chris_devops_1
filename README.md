# Simple Web Application

This is a simple web application built with HTML, CSS, and JavaScript. It runs on localhost using Python's HTTP server.

## Features

- Responsive design
- Interactive button that changes text dynamically
- Served via Docker or directly with Python

## Running the Application

### Locally
```bash
cd simple-web-app
python -m http.server 8000
```
Then open http://localhost:8000 in your browser.

### With Docker
```bash
cd simple-web-app
docker build -t simple-web-app .
docker run -d -p 8000:8000 simple-web-app
```
Then open http://localhost:8000 in your browser.

## Files

- `index.html`: Main HTML page
- `styles.css`: CSS styles
- `script.js`: JavaScript functionality
- `Dockerfile`: Docker configuration
- `docker-compose.yml`: Docker Compose setup
- `.dockerignore`: Files to ignore in Docker build
