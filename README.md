# GitHub Actions Docker CI

Reusable workflow that builds and pushes a Docker image on every `main` push.

1. Save the file to `.github/workflows/docker-ci.yml`.
2. Add `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` to your repo secrets.
3. Commit—your image lands in Docker Hub automatically.
