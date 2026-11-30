# devops-ci-app

Flask приложение ПР10 → ПР11 → КР3.

CI: Pylint → pytest → Docker build → smoke-test → GHCR → Ansible deploy.
Публикация SHA и latest только из `main`.

- `/health`: `{"status":"ok"}`;
- образ: `ghcr.io/zhorikbla/devops-ci-app`;
- CI: `.github/workflows/ci.yml`;
- Ansible после ПР11: `ansible/`.
