# Command to Create an docker Image

# Command to Create a Network 
docker network create app-status-net

# expected output
1fd6dac1a9ea3dc5a0377bbe6944f8bc05f1945194b0fbb9e9b7a1a6d350ae1

# Connecting Containers to the Network

# Connecting the backend container
docker run -d \
--name service-status-backend \
--network app-status-net \
-v backend-data:/app/data \
--env-file backend/.env \
-p 5000:5000 \
aviddean/service-status-dashboard-backend:v1.0.0
 

# expected output
1a253e92a54eeecb3a169a3660eb30e6f0e4951e48fd4b7e3f53b1d9845ce91d

# Connecting the frontend container
docker run -d --name frontend-service --network app-status-net -p 8080:80 aviddean/service-status-dashboard-frontend:v1.0.0

# expected output
05d8e24f8afb42371ad6397c2de5c0b1e469e6cc7fbf86455350899f478c73ae

# verify running container
docker ps

# expected outcome
CONTAINER ID   IMAGE                                              COMMAND                  CREATED       STATUS       PORTS                                         NAMES
1a253e92a54e   aviddean/service-status-dashboard-backend:v1.0.0   "docker-entrypoint.s…"   5 hours ago   Up 5 hours   0.0.0.0:5000->5000/tcp, [::]:5000->5000/tcp   backend-service

# to see all containers both active and stopped
docker ps -a

# to see why it exited
docker logs frontend-service

### **Useful Network Commands**

* **List all networks:**

```
docker network ls
``` [2]

```

* **Inspect network settings &amp; see connected containers:**

```
docker network inspect status-net
``` [2]

```

* **Connect an already running container to the network:**

```
docker network connect status-net

docker run -d \
--name service-status-frontend \
--network app-status-net \
-p 3000:80 \
aviddean/service-status-dashboard-frontend:v1.0.0


\# 1\. Stage all updated files git add . # 2\. Commit your changes git commit -m "Configured Docker containers, custom network, and named volumes" # 3\. Push to your GitHub repository git push origin main