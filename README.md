# Final DevOps Test Project

## Struktur
- frontend-react (ReactJS dummy app)
- backend-golang (Go dummy API)
- backend-laravel (Laravel placeholder)
- k8s (Kubernetes manifests)
- .gitlab-ci.yml (GitLab CI/CD pipeline)

## Cara Jalankan
1. Clone repo ini
2. Build Docker image:
   ```bash
   docker-compose up --build
   ```
3. Deploy ke Kubernetes:
   ```bash
   kubectl apply -f k8s/
   ```
