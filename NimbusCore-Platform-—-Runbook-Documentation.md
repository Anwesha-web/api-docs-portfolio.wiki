# NimbusCore Platform — Runbook Documentation

## 📘 Overview
**Product Name:** NimbusCore Platform  
**What it does:** NimbusCore Platform is a cloud-native system for deploying, managing, and monitoring microservices and AI/ML workloads on Kubernetes. It enables automated CI/CD, intelligent autoscaling, secure API exposure, and full-stack observability for production-grade applications.

**Runbook Goal:**  
Provide standardized, production-ready procedures for operating, troubleshooting, and recovering the platform with minimal downtime.

---

## 🏗️ System Architecture

### Core Stack
- Kubernetes (EKS / On-Prem)
- API Gateway (NGINX / Kong)
- Microservices (Spring Boot / Python / Node)
- CI/CD (Jenkins + GitHub Actions)
- Monitoring (Prometheus + Grafana)
- Logging (ELK Stack)
- Tracing (Jaeger)
- Database (PostgreSQL)
- Cache (Redis)
- Secrets (HashiCorp Vault)

### Request Flow
Client → API Gateway → Service → DB/Cache → Metrics/Logs → Observability

---

## 📊 SLI / SLO / SLA

| Metric | SLI | Target (SLO) | SLA |
|--------|-----|--------------|-----|
| Availability | Success rate | 99.9% | 99.5% |
| Latency | p95 latency | < 300ms | < 500ms |
| Error Rate | 5xx errors | < 1% | < 2% |

---

## 🚀 Day-to-Day Operations

### Cluster Health
```bash
kubectl get nodes
kubectl get pods -A
kubectl top nodes
kubectl top pods -A
```

### Deployment Health
```bash
kubectl rollout status deployment <name> -n <ns>
```

### Restart Workload
```bash
kubectl rollout restart deployment <name> -n <ns>
```

### Logs (Debugging)
```bash
kubectl logs -f <pod> -n <ns>
```

---

## 🚨 Incident Management

### Severity Levels
| Level | Impact | Action |
|-------|--------|--------|
| P0 | Full outage | Immediate response |
| P1 | Major degradation | < 15 min |
| P2 | Partial issue | < 1 hr |
| P3 | Minor | Next business day |

---

## ⚠️ Incident Playbooks

### 🔴 App Down (P0)
1. Check pods
```bash
kubectl get pods -n app
```

2. Describe pod
```bash
kubectl describe pod <pod>
```

3. Check logs
```bash
kubectl logs <pod>
```

4. Restart deployment
```bash
kubectl rollout restart deployment <name>
```

5. Validate service and ingress

---

### 🟠 High CPU (P1)
1. Check metrics in Grafana  
2. Identify high-usage pods  
```bash
kubectl top pods
```

3. Scale deployment  
```bash
kubectl scale deployment <name> --replicas=5
```

4. Enable HPA if needed

---

### 🟡 Database Issues (P1)
- Check database pod status  
- Validate DB connections  
- Inspect slow queries  
- Restart DB if required  

---

### 🔵 CI/CD Pipeline Failure (P2)
- Check Jenkins logs  
- Validate credentials  
- Re-run pipeline  
- Verify Docker image push  

---

### 🟣 Pod CrashLoopBackOff
```bash
kubectl describe pod <pod>
kubectl logs <pod>
```

**Common Causes:**
- Configuration issues  
- Missing secrets  
- Application crash  

---

## 🔐 Security & Access
- RBAC-based Kubernetes access  
- Secrets managed via Vault  
- TLS enabled at ingress  
- IAM roles for service accounts  

---

## 📊 Monitoring & Alerts

### Tools
- Prometheus (metrics)
- Grafana (dashboards)
- Alertmanager (notifications)

### Critical Alerts
- CPU usage > 80%  
- Memory pressure  
- Pod restarts  
- Latency spikes  

---

## 🔄 Backup & Recovery

### Database Backup
```bash
pg_dump -U user db > backup.sql
```

### Restore
```bash
psql -U user db < backup.sql
```

### Kubernetes Backup
- Use Velero for cluster snapshots  

---

## 🔁 Deployment Workflow
1. Developer pushes code  
2. CI pipeline runs tests  
3. Docker image is built and pushed  
4. Deployment updated in Kubernetes  
5. Health checks and rollout verification  

---

## 🧠 Troubleshooting Guide

**Service Down**  
→ Check ingress → service → pods → logs → restart  

**Slow Performance**  
→ Check Grafana → CPU/memory → database → scale  

---

## 📞 Escalation Matrix

| Level | Team |
|-------|------|
| L1 | Support |
| L2 | DevOps |
| L3 | Backend Engineering |
| L4 | Platform Team |

---

## ✅ Best Practices
- Always check logs before restarting services  
- Avoid manual changes in production  
- Use version-controlled configurations  
- Conduct post-incident reviews  

---

## 🏁 Conclusion
This runbook ensures high availability, faster incident resolution, and reliable operations for NimbusCore Platform.