# CI/CD Pipeline

ForgeBlade uses a professional CI/CD workflow using **GitHub Actions**.

This pipeline ensures automated quality checks and automated cloud deployment.

---

## 🚀 Pipeline Summary

On every commit to the `main` branch:

1. Restore dependencies
2. Build the solution
3. Run unit tests
4. Build Docker image
5. Push image to Azure Container Registry (ACR)
6. Azure Container Apps pulls latest image and deploys

---

## 🧪 Unit Testing Enforcement

The pipeline ensures:

- no code can be deployed unless tests pass
- the main branch remains stable

This reflects real-world development standards.

---

## 🐳 Docker Image Build

The pipeline builds the API into a Docker image.

This ensures:
- consistent environments
- reproducible deployments
- platform independence

---

## ☁ Azure Deployment

The final stage publishes the container image to ACR.

Azure Container Apps automatically redeploys the latest image.

---

## 📌 Why CI/CD Matters

CI/CD ensures:

- faster development cycles
- reduced human deployment errors
- confidence that code works before release
- production-ready engineering workflow

---

## 🏁 Conclusion

The ForgeBlade pipeline reflects a modern professional backend workflow where code is continuously validated, built, and deployed.