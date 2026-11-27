# Lab 1: DevOps Foundations & Continuous Integration

A small Flask application demonstrating Git-based version control, automated testing, Docker image creation, and deployment through a Jenkins declarative pipeline.

## 1. Project structure

```text
lab1-devops-foundations/
├── app.py
├── requirements.txt
├── requirements-dev.txt
├── Dockerfile
├── Jenkinsfile
├── .gitignore
└── tests/
    └── test_app.py
```

## 2. Run the application locally

Requirements: Python 3.12+.

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
python app.py
```

Open `http://localhost:5000` or check `http://localhost:5000/health`.

## 3. Run tests

```bash
pip install -r requirements-dev.txt
pytest -q
```

## 4. Build and run with Docker

Requirements: Docker Engine/Desktop.

```bash
docker build -t lab1-devops-app:latest .
docker run -d --name lab1-devops-app -p 5000:5000 lab1-devops-app:latest
```

Test `http://localhost:5000/health`. To stop and remove the container:

```bash
docker rm -f lab1-devops-app
```

## 5. Push the project to GitHub

Create an empty GitHub repository named `lab1-devops-foundations` (do not add a README or license because this project already contains a README).

From this project folder, run:

```bash
git init
git add .
git commit -m "chore: initialize DevOps lab project"
git branch -M main
git remote add origin https://github.com//Jatinrawatt//lab1-devops-foundations.git
git push -u origin main
```

For a clean, understandable commit history, make future changes in small commits with descriptive messages, for example:

```bash
git add tests/
git commit -m "test: add application endpoint tests"
git add Jenkinsfile Dockerfile
git commit -m "ci: add Jenkins pipeline and Docker build"
git push
```

If you already made the initial commit with all files, do not create these example commits just to imitate the history; use them as a guide for future work.

## 6. Configure Jenkins

### Prerequisites

- A Jenkins controller and an agent capable of running the pipeline.
- Git installed and available to Jenkins.
- Docker installed on the agent, with permission for the Jenkins user to run Docker commands.
- Network access to pull the `python:3.12-slim` image the first time.

The pipeline runs Docker commands directly; it does not require the Jenkins Docker Pipeline plugin.

### Create the Jenkins job

1. In Jenkins, select **New Item**.
2. Enter `Lab1-DevOps-CI-CD` and select **Pipeline**.
3. Under **Pipeline**, choose **Pipeline script from SCM**.
4. Set SCM to **Git** and enter your GitHub repository URL.
5. Set the branch to `*/main`.
6. Set **Script Path** to `Jenkinsfile`.
7. Save, then select **Build Now**.

For a public repository, credentials are usually not required for read access. For a private repository, add a Jenkins credential with repository read access and select it in the Git configuration.

## 7. What the Jenkins pipeline does

1. **Checkout** — retrieves the source from Git.
2. **Install Dependencies and Test** — installs Python dependencies in a temporary container and runs `pytest`.
3. **Build Docker Image** — builds a version tagged with the Jenkins build number and also tags it as `latest`.
4. **Deploy** — replaces the previous sample container and starts the new version on port `5000`.

After a successful build, open `http://JENKINS-AGENT-HOST:5000/health` (or `http://localhost:5000/health` if testing on the same machine).

## 8. Reproducibility and notes

- Dependencies are pinned in the requirements files.
- The Docker base image uses the Python 3.12 slim tag.
- The Jenkins pipeline is stored in source control as a `Jenkinsfile`.
- The deployment target is the Docker host running the Jenkins agent. This is a learning/demo deployment, not a production deployment.
- The pipeline expects port 5000 to be available.
- Do not expose Jenkins or the demo application publicly without appropriate security controls.
- If Jenkins reports a Docker permission error, configure Docker access for the Jenkins agent according to your operating system and organization policy; do not run Jenkins as an unrestricted privileged user just to bypass the error.

## 9. Evidence to capture for your lab submission

Take screenshots of:
- GitHub repository showing the project files.
- Jenkins job configuration showing the repository and `Jenkinsfile` path.
- A successful Jenkins console output showing all stages.
- The application response at `/` or `/health`.

These screenshots demonstrate source control, CI testing, image build, and deployment.
