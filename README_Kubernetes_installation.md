# Kubernetes Setup Guide (Windows)

1. Install Kubernetes in windows 
🔹 A. Install Docker Desktop for Windows
Download & install from https://www.docker.com/products/docker-desktop
Enable WSL 2 integration (recommended)
Start Docker and ensure it’s running
docker version
🔹 B. Install kubectl (Kubernetes CLI)
Using winget: powershell
winget install -e --id Kubernetes.kubectl

Check version:
kubectl version –client

🔹 C. Install Minikube
Using winget:
winget install -e --id Kubernetes.Minikube

Check version:
minikube version

2. Start Minikube Cluster
Use Docker as the driver (Docker Desktop must be running):

minikube start --driver=docker

 3. Verify Minikube is Running
      ->  minikube status
    Expected: output –
     host: Running
     kubelet: Running
     apiserver: Running
     kubeconfig: Configured
 4. Use kubectl to Check Cluster
-> kubectl get nodes
-> kubectl get pods -A

5. Enable and Access Kubernetes Dashboard (Admin UI)
-> minikube addons enable dashboard
-> minikube dashboard
Stop or Delete Minikube (when done)
To stop:
minikube stop
To delete the entire cluster:
minikube delete

Daily Startup Steps (Windows)
Step 1: Open PowerShell (as Administrator)
⬅️ You can also use Command Prompt (CMD), but PowerShell is recommended.
 Step 2: Start Minikube :- 
minikube start

This will start your Minikube cluster (VM). It automatically starts Kubernetes components like kubelet, apiserver, and scheduler.

Step 3: Check Minikube Status (Optional)

minikube status

Output should say: host: Running, kubelet: Running, apiserver: Running, etc.

Step 4: Access the Kubernetes Dashboard (Optional)
Enable it if not already:
minikube addons enable dashboard
Then launch it:
minikube dashboard
This will open a browser window with the Kubernetes Admin UI (Dashboard).




