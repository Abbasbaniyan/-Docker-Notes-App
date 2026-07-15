# 🐳 Docker Notes App

A simple Dockerized Flask application demonstrating Docker Images, Containers, Networking, Volumes, and Port Mapping.

---

## 📌 Project Overview

This project demonstrates how to containerize a Flask application using Docker. The application is built into a custom Docker image and deployed inside a Docker container with networking and persistent storage.

<img width="1918" height="1013" alt="Screenshot 2026-07-13 205222" src="https://github.com/user-attachments/assets/ce425f40-07c2-4ceb-9599-15c7968fc5ff" />



---

## 🛠️ Technologies Used

- Docker
- Python
- Flask
- HTML
- CSS

---

## 📂 Project Structure

```
docker-notes-app/
│
├── app/
│   ├── app.py
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── static/
│   └── templates/
└── README.md
```

![Project Structure](images/project-directory.png)

---

## ⚙️ Build Docker Image

Build the Docker image using the Dockerfile.

```bash
docker build -t docker-notes-app:v1 .
```

<img width="1907" height="858" alt="Screenshot 2026-07-13 204954" src="https://github.com/user-attachments/assets/87640023-5736-49f8-951c-1c9d6700094b" />


---

## ▶️ Run Docker Container

Run the application inside a Docker container.

```bash
docker run -d -p 8080:5000 --name docker-notes-app docker-notes-app:v1
```

<img width="1917" height="273" alt="Screenshot 2026-07-13 205232" src="https://github.com/user-attachments/assets/98331156-dcf1-4e80-90bf-05285e5205e8" />


---

## 🐳 Docker Images

Verify the created Docker image.

```bash
docker images
```

<img width="1918" height="333" alt="Screenshot 2026-07-13 205006" src="https://github.com/user-attachments/assets/37731e42-b917-4e34-99ab-f88f00dbfa9c" />


---

## 🌍 Docker Network

List and inspect the Docker network.

```bash
docker network ls
docker network inspect notes-network
```

<img width="1080" height="251" alt="Screenshot 2026-07-13 212008" src="https://github.com/user-attachments/assets/44068fd1-cba3-408b-beb7-27b3e194cad6" />


<img width="1917" height="273" alt="Screenshot 2026-07-13 205232" src="https://github.com/user-attachments/assets/30f24166-3601-428b-a6df-de42c2cc8ec0" />


---

## 💾 Docker Volume

Inspect the Docker volume used by the application.

```bash
docker volume inspect notes-data
```

<img width="1080" height="251" alt="Screenshot 2026-07-13 212008" src="https://github.com/user-attachments/assets/7e294e51-90fd-46d2-96c1-d0fd6c4da6c3" />


---

## 🌐 Application Output

Open the application in your browser.

```
http://localhost:8080
```

<img width="1918" height="1013" alt="Screenshot 2026-07-13 205222" src="https://github.com/user-attachments/assets/fd2e66d8-7218-46b0-ac5f-c424731f7a61" />


---

## 👨‍💻 Author

**Abbas Baniyan**

AWS Cloud & DevOps Engineer
