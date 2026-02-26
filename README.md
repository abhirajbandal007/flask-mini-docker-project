# 🚀 Docker Image Optimization using Multi-Stage Builds & Distroless

This project demonstrates how to significantly reduce Docker image size and improve container security using **Multi-Stage Builds** and **Distroless images**.

---

## 📌 Problem

The initial Docker image size was:

> **~1.13 GB**

Large images cause:

- Slower deployments  
- Higher registry storage usage  
- Increased network transfer time  
- Larger security attack surface  

---

## 🛠 Solution

### 1️⃣ Multi-Stage Build

Used `python:3.14-slim` as a **builder stage** to install dependencies separately.

- Dependencies installed into `/app/libraries`
- Build tools kept only in the builder stage
- Clean separation of build-time and runtime layers

### 2️⃣ Distroless Runtime Image

Final stage uses:

```
gcr.io/distroless/python3-debian12
```

Distroless images contain only the runtime essentials:

- No shell  
- No package manager  
- No unnecessary OS tools  
- Minimal attack surface  

---

## 📉 Result

| Before Optimization | After Optimization |
|---------------------|-------------------|
| 1.13 GB             | 63.2 MB           |

✅ ~94% size reduction  
✅ Faster push/pull time  
✅ Improved security posture  
✅ Production-ready container design  

---

## 📂 Project Structure

```
.
├── Dockerfile.multistage
├── requirements.txt
├── run.py
└── ...
```

---

## 🐳 Build & Run

### Build the image

```bash
docker build -f Dockerfile.multistage -t optimized-python-app .
```

### Run the container

```bash
docker run -p 80:80 optimized-python-app
```

---

## 🔐 Why Distroless?

Distroless images are recommended for production because they:

- Reduce CVE exposure  
- Enforce minimalism  
- Improve container security  
- Prevent shell access inside containers  

---

## 🎯 Key Learnings

- Always separate build and runtime stages  
- Keep containers minimal  
- Avoid shipping unnecessary tools in production images  
- Optimize for both performance and security  

---

## 📸 Screenshots

- Image size comparison  
- Multi-stage Dockerfile  
- Running application  

---

## 📚 Tech Stack

- Python 3.14  
- Docker  
- Multi-Stage Builds  
- Distroless Images  

---

## 🤝 Credits

This project was initially cloned from another repository for learning purposes and later modified and optimized independently.
