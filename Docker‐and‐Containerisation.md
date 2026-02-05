# Docker and Containerisation

ForgeBlade is fully containerised using Docker.

This ensures consistent execution across:

- local development
- CI pipelines
- cloud deployments

---

## 🐳 Why Docker?

Docker ensures:

- the application runs the same everywhere
- dependencies are packaged properly
- deployment is clean and repeatable

---

## 📦 Container Workflow

ForgeBlade uses a Dockerfile to:

- build the .NET project
- publish the compiled output
- run the API inside a lightweight runtime image

---

## 🚀 Benefits

| Benefit | Explanation |
|--------|-------------|
| portability | run anywhere with Docker |
| consistency | avoids “works on my machine” |
| deployment simplicity | cloud deployment is easier |
| isolation | environment dependencies controlled |

---

## 🏁 Conclusion

Containerisation is essential for modern cloud APIs, and ForgeBlade treats Docker as a core part of the project infrastructure.