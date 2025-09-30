# Projeto Node.js Deploy

Este projeto demonstra como criar uma aplicação Node.js e realizar deploy em dois cenários:
- **Branch `docker-deploy`** → Deploy em container Docker.
- **Branch `k8s-deploy`** → Deploy em cluster Kubernetes no GCP.

## Estrutura
- `app/` → Aplicação Node.js + Dockerfile
- `k8s/` → Manifests para Kubernetes
- `.gitlab-ci.yml` → Pipeline GitLab CI/CD

## Como rodar localmente
```bash
cd app
npm install
npm start
```

## Como rodar com Docker
```bash
docker build -t nodejs-deploy .
docker run -p 3000:3000 nodejs-deploy
```
