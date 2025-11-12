# 🧪 Lab 7 — Persistent Storage with Kubernetes (PostgreSQL + Web App)

## 📘 Project Overview

This lab demonstrates a **Node.js web application** connected to a **PostgreSQL database** deployed on Kubernetes, using a **PersistentVolumeClaim (PVC)** to ensure data persistence even if the pod is deleted or restarted.

### 🏗️ Architecture Diagram

+-------------------+
| Node.js Web App |
| (web-deployment) |
+--------+----------+
|
| HTTP (3000)
v
+--------+----------+
| PostgreSQL DB |
| (db-deployment) |
| Persistent Volume |
+-------------------+

yaml
Copier le code

---

## 🗂️ Project Structure

lab7/
├── k8s/
│ ├── db-deployment-with-pvc.yaml # PostgreSQL Deployment + PVC mount
│ ├── postgres-pvc.yaml # PersistentVolumeClaim (PVC)
│ ├── docs/ # Screenshots and evidence
│ └── README.md # Documentation (this file)

---

## ⚙️ Kubernetes Manifests Description

| File | Description |
|------|--------------|
| `postgres-pvc.yaml` | Defines a 2Gi PersistentVolumeClaim using the `local-path` storage class. |
| `db-deployment-with-pvc.yaml` | Deploys PostgreSQL with environment variables (user, password, db) and mounts the PVC to `/var/lib/postgresql/data`. |

---

## 🚀 Deployment Steps

1️⃣ **Apply all manifests**

cd lab7/k8s/
kubectl apply -f postgres-pvc.yaml
kubectl apply -f db-deployment-with-pvc.yaml
2️⃣ Verify pods, PVC and services


kubectl get pods -o wide
kubectl get pvc
kubectl get svc
✅ Ensure that:

The DB pod is Running

The PVC is Bound

The service has a ClusterIP

3️⃣ Port-forward the web app (if included)

kubectl port-forward deployment/web-deployment 3000:3000
Then open 👉 http://localhost:3000

🧠 Testing Persistence
Insert some data using the web form.

Delete the DB pod:

kubectl delete pod -l app=postgres
Wait until Kubernetes recreates the pod.

Refresh your web app — ✅ Your data should still be there!

🧾 Evidence of Success

![Web app running](docs/web-app-running.png)
![DB Pod Running](docs/db-pod-running.png)
![postgres-pvc Bound](docs/postgres-pvc.png)




🧹 Cleanup
To delete all resources:


kubectl delete -f .
📄 Author
Name: Wajdi Tech
Course: Master 2 — Kubernetes Labs
Lab: #7 — Persistent Storage
Date: November 2025


---

### 💡 Étapes pour l’ajouter à GitHub :

Depuis ton dossier `lab7/k8s/` :

# 1. Crée le fichier
nano README.md
# (colle le contenu ci-dessus puis Ctrl+O, Enter, Ctrl+X pour enregistrer)

# 2. Vérifie qu’il est là
ls

# 3. Ajoute, commit et pousse sur GitHub
git add README.md
git commit -m "Add detailed README for Lab7 Persistent Storage"
git push