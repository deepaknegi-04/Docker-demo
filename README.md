# 🐳 Docker Learning Project

This repository is a personal playground to **learn and test Docker concepts** — including building images, running containers, creating custom networks, and working with Docker Compose.  
It also demonstrates how to connect an **application container** with a **MongoDB container** for a simple full-stack setup.

---

## 🚀 Overview

The purpose of this project is to understand and experiment with:

- **Dockerfile basics** – building custom images  
- **`docker build`** – building images from Dockerfiles  
- **`docker run`** – running containers from images  
- **`docker network`** – linking multiple containers  
- **`docker-compose`** – managing multi-container applications easily  
- **MongoDB container** – connecting your app to a MongoDB service running in another container  

---

## ⚙️ Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/deepaknegi-04/Docker-demo.git
```
### 2. Build the Docker Image
```
docker build -t my-docker-app .

```

This command reads your Dockerfile and creates an image named my-docker-app


### 3: Create a Custom Docker Network
```
docker network create network_name
```

This network allows your Node.js app container and MongoDB container to communicate with each other.


### 4: Create a Docker Volume for MongoDB
```
docker volume create volume_name
```

A volume stores MongoDB data persistently, even if the container stops or is removed.


### 5: Run MongoDB Container

⚠️ Always start the database container first before starting your application container.

```
docker run -d -v volume_name:/data/db --name mongo-container --network network_name -p 27017:27017 mongo
```
🔑 Important Flags


--name mongo-container → Assigns a name to the MongoDB container.


--network network_name → Ensures both containers share the same network.


-v volume_name:/data/db → Mounts a volume to persist MongoDB data.


### 6: Update MongoDB Connection URL in Your App
Before starting your app, update your MongoDB connection string (for example, in index.js or .env):
```
const mongoUrl = 'mongodb://mongo-container:27017/myDatabase';
```


Replace mongo-container with the name you provided in the --name flag when creating your MongoDB container.

If you change the container name in the command, make sure to update it here as well.

### 7: Rebuild the Application Image
After updating your MongoDB URL, rebuild your image so that the new configuration is included:
docker build -t my-docker-app .


### 8: Run the Application Container
Run your application and connect it to the same Docker network as MongoDB:

```
docker run -d --name app-container --network networkForWeek15-2MongoAppConnection -p 3000:3000 my-docker-app

```

###  9: Verify the Setup
Check if both containers are running:

```
RUN ->  docker ps
```

### 🧩 Useful Docker Commands
| Purpose           | Command                                 |
| ----------------- | --------------------------------------- |
| Build image       | `docker build -t my-docker-app .`       |
| Run app container | `docker run -p 3000:3000 my-docker-app` |
| List containers   | `docker ps -a`                          |
| Stop container    | `docker stop <container-name>`          |
| Remove container  | `docker rm <container-name>`            |
| View logs         | `docker logs <container-name>`          |
| List networks     | `docker network ls`                     |
| Inspect network   | `docker network inspect <network-name>` |
| List volumes      | `docker volume ls`                      |
| Remove volume     | `docker volume rm <volume-name>`        |


## 🧾 Notes


### ✅ Always start the MongoDB container first before your application.

### 🛠️ Update the DB URL in your code before rebuilding the app image.

### 🌐 Make sure both containers use the same Docker network.

### 💾 Use volumes to persist MongoDB data even if containers are removed.


