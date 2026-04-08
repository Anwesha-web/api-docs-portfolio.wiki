## 🟠 Troubleshooting: High CPU Usage

### 📌 Symptoms
- Increased response time / latency
- Alerts from Prometheus (CPU > 80%)
- Pods restarting or throttling
- Node CPU saturation

---

### 🔍 Step-by-Step Investigation

#### 1. Check Node-Level CPU Usage
```bash
kubectl top nodes
```
👉 Identify if one or multiple nodes are under pressure

---

#### 2. Check Pod-Level CPU Usage
```bash
kubectl top pods -A --sort-by=cpu
```
👉 Identify top CPU-consuming pods

---

#### 3. Inspect Problematic Pod
```bash
kubectl describe pod <pod-name> -n <namespace>
```
Check for:
- Resource limits/requests
- OOMKilled events
- Restart count

---

#### 4. Check Application Logs
```bash
kubectl logs <pod-name> -n <namespace>
```
Look for:
- Infinite loops
- Heavy processing tasks
- Errors causing retries

---

#### 5. Analyze Metrics in Grafana
- CPU usage trends
- Traffic spikes
- Correlate with deployments or releases

---

### ⚡ Immediate Mitigation

#### Option 1: Scale Horizontally
```bash
kubectl scale deployment <deployment-name> --replicas=5 -n <namespace>
```

#### Option 2: Enable/Adjust HPA
```bash
kubectl autoscale deployment <deployment-name> \
  --cpu-percent=70 --min=2 --max=10
```

#### Option 3: Restart Pods (Temporary Fix)
```bash
kubectl rollout restart deployment <deployment-name> -n <namespace>
```

---

### 🧠 Root Cause Analysis

Common causes:
- Sudden traffic spike
- Inefficient code (loops, memory leaks)
- Missing resource limits
- Background jobs consuming CPU
- Misconfigured autoscaling

---

### 🛠️ Long-Term Fixes

- Define proper CPU requests/limits in deployment YAML
- Optimize application code
- Implement caching (Redis)
- Tune autoscaling policies
- Add rate limiting at API Gateway

---

### ✅ Verification

After fix:
```bash
kubectl top pods -A
```

Check:
- CPU usage normalized
- No alerts firing
- Application latency reduced

---

### 📊 Prevention

- Set up alerts for CPU thresholds
- Use HPA for automatic scaling
- Perform load testing before release
- Monitor trends in Grafana dashboards