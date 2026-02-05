# Deployment (Azure)

ForgeBlade is deployed using Azure cloud services.

The project uses:

- Azure Container Registry (ACR)
- Azure Container Apps

---

## 🏗 Azure Container Registry (ACR)

ACR stores Docker images securely.

The CI/CD pipeline pushes new versions of ForgeBlade into ACR automatically.

---

## 🚀 Azure Container Apps

Azure Container Apps hosts the running ForgeBlade API container.

Benefits include:

- managed container hosting
- automatic scaling
- simplified deployment model
- container revision history

---

## 🔁 Automated Deployment

When a new Docker image is pushed to ACR:

- Azure Container Apps automatically pulls the latest image
- a new deployment is created

This ensures continuous delivery.

---

## 🌍 Live API Access

Once deployed, ForgeBlade is accessible via a public API URL.

Swagger UI is also accessible for testing.

---

## 🏁 Conclusion

Azure deployment ensures ForgeBlade is not just a local demo project — it is a real hosted backend system that can be accessed and validated by employers.