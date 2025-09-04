# Project 4: Build & Publish Docker Image with Dependency Caching (GitHub Actions)

This project demonstrates how to containerize a simple **Flask application**, and automate the **build & publish** process to **DockerHub** using **GitHub Actions** — with **workflow caching for dependencies** to speed up CI runs.

---

## 🚀 Features
- Flask web app (`app.py`)
- Dockerized with a lightweight `Dockerfile`
- GitHub Actions workflow:
  - Checks out repo
  - Caches **pip dependencies** for faster builds
  - Builds Docker image
  - Pushes image to DockerHub

---

## 📂 Project Structure
project4-workflow-caching/
│── app.py
│── requirements.txt
│── Dockerfile
│── .github/
│ └── workflows/
│ └── docker-image.yml


---

## 🐳 Docker Image
The image is automatically built & pushed to DockerHub:  

```bash
docker pull Docker-user-name/flask-docker-cache:latest

Run it locally:
docker run -p 5000:5000 Docker-user-name/flask-docker-cache:latest
Visit 👉 http://localhost:5000

⚙️ GitHub Actions Workflow Highlights

- name: Cache pip
  uses: actions/cache@v3
  with:
    path: ~/.cache/pip
    key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
    restore-keys: |
      ${{ runner.os }}-pip-

✅ First run → installs dependencies normally
✅ Subsequent runs → reuses cached dependencies → much faster builds

🔑 Secrets Required

Add the following secrets in GitHub repo → Settings > Secrets and variables > Actions:

DOCKER_USERNAME → your DockerHub username
DOCKER_PASSWORD → your DockerHub Personal Access Token

📸 Demo
Push code → GitHub Actions builds the app
Dependencies restored from cache (faster builds)
Image published automatically to DockerHub 🎉

📚 Learning Outcomes

Using GitHub Actions cache for dependencies
Automating Docker builds & pushes
Setting up secure credentials with GitHub Secrets





