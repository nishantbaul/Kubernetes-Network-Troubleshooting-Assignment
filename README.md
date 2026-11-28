# Kubernetes-Network-Troubleshooting-Assignment

## Project Overview

This project demonstrates Kubernetes network troubleshooting using a local Kind cluster.

The application contains three workloads:

- Client
- Frontend
- Backend

The objective was to introduce a networking issue, investigate the problem, identify its root cause and resolve it.

## Architecture

Client → Frontend → Backend

## Tools Used

- Kubernetes
- Kind
- Docker
- kubectl
- Nginx
- BusyBox
- YAML
- Git and GitHub

## 1. Symptom

Initially, client-to-frontend and frontend-to-backend communication were working.

After introducing a networking issue, frontend-to-backend communication started failing.

## 2. Investigation

I used the following commands:

```bash
kubectl get pods -o wide
kubectl get svc
kubectl get endpoints
kubectl describe svc backend
kubectl describe pod -l app=backend
kubectl exec deployment/frontend -- nslookup backend
```

I also tested direct Pod connectivity and Service connectivity.

## 3. Observations

- All application Pods were running.
- Kubernetes Services were created successfully.
- Backend Service DNS resolution was working.
- The backend container was configured to listen on port 80.
- The backend Service was forwarding traffic to port 8081.

## 4. Root Cause

The issue was caused by an incorrect targetPort configuration in the backend Kubernetes Service.

The backend application was listening on port 80, but the Service was forwarding traffic to port 8081.

Because of this port mismatch, frontend-to-backend communication failed.

## 5. Resolution

I corrected the backend Service targetPort from 8081 to 80.

I applied the updated configuration using:

```bash
kubectl apply -f manifests/backend-service.yaml
```

## 6. Verification

After applying the fix, I tested the communication again.

Client to Frontend:

```bash
kubectl exec client -- wget -qO- http://frontend
```

Frontend to Backend:

```bash
kubectl exec deployment/frontend -- wget -qO- http://backend
```

Both connectivity tests were successful.

## Conclusion

This project helped me understand Kubernetes Services, Pods, Endpoints, DNS resolution and networking troubleshooting.

I followed a structured approach:

Observe → Investigate → Identify → Fix → Verify
