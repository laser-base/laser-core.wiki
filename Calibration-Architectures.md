# LASER Calibration Architecture

## Technical Choices
- Optuna
- Docker
- Kubernetes
- Azure

![image](https://github.com/user-attachments/assets/3a6f5ea0-4971-4fee-b45b-1fe6f1659634)

## Summary of Your Design
1. Local Development & Testing
-	The controller runs natively on your machine.
-	The model (laser.py) and objective function run in transient Docker containers (one per worker).
-	A single database instance runs in a long-lived temporary container, backed by persistent storage.
2.	Scaling to Kubernetes in Azure
-	The controller runs inside a Kubernetes pod instead of natively.
-	The model (laser.py) and objective function continue to run in transient worker containers, managed by Kubernetes.
-	The database runs as a persistent service in the cluster, backed by an Azure-managed storage solution (e.g., Azure Disk, Azure Database for PostgreSQL/MySQL).

We don't foresee needing to use Ray.