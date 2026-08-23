# DevOpsML

**DevOpsML** is a hands-on progression through the core DevOps and MLOps toolchain — version control, automated testing, CI orchestration, static code quality, containerization, and reproducible ML pipelines — built as a series of seven labs (*travaux pratiques*) for a DevOps/MLOps course.

Each lab (`tp1` through `tp7`) is self-contained and introduces one tool at a time: starting from a first `git` commit, moving through pytest suites and Jenkins pipelines, into SonarQube static analysis, a containerized Flask CRUD app, a Kubernetes specification, and finishing with a DVC + MLflow pipeline that trains a model on the UCI Adult Income dataset. A single GitHub Actions workflow ties the testable labs (`tp2`, `tp4`) together with a syntax-check pass over the rest.

## Quick Links

- [Getting Started](Getting-Started) — prerequisites, install steps, how to run each lab
- [Architecture](Architecture) — the seven-lab structure and toolchain in detail
- [FAQ](FAQ) — common questions about the labs and CI setup
