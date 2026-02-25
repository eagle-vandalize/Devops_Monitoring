# Complete Loki and Promtail Setup Guide

This guide provides step-by-step instructions to set up Grafana Loki (log aggregation system) and Promtail (log collector) in the same Kubernetes cluster and namespace.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Architecture Overview](#architecture-overview)
3. [Step-by-Step Setup](#step-by-step-setup)
4. [Verification](#verification)
5. [Troubleshooting](#troubleshooting)
6. [Maintenance](#maintenance)

---

## Prerequisites

Before starting, ensure you have:

- ✅ AWS Account with appropriate permissions
- ✅ EKS Cluster with OIDC provider enabled
- ✅ `kubectl` configured and connected to your cluster
- ✅ `helm` version 3.x installed
- ✅ `aws` CLI configured with appropriate credentials
- ✅ Access to AWS Console (for manual steps)

### Verify Prerequisites

```bash
# Check kubectl connection
kubectl cluster-info
kubectl get nodes

# Check helm version
helm version

# Check AWS CLI
aws --version
aws sts get-caller-identity
```

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                   │
│                                                          │
│  ┌──────────────────────────────────────────────────┐  │
│  │           monitoring namespace                    │  │
│  │                                                   │  │
│  │  ┌──────────────┐         ┌──────────────┐      │  │
│  │  │     Loki     │◄─────────│  Promtail    │      │  │
│  │  │  (Stateful)  │         │ (DaemonSet)  │      │  │
│  │  │              │         │              │      │  │
│  │  │ Port: 3100   │         │ Port: 3101   │      │  │
│  │  └──────┬───────┘         └──────────────┘      │  │
│  │         │                                         │  │
│  │         │ (IRSA)                                  │  │
│  └─────────┼─────────────────────────────────────────┘  │
│            │                                            │
└────────────┼────────────────────────────────────────────┘
             │
             ▼
    ┌─────────────────┐
    │   AWS S3 Bucket  │
    │  (Log Storage)   │
    └─────────────────┘
```

**Key Components:**
- **Loki**: Log aggregation system that stores logs in S3
- **Promtail**: Log collector that runs on each node and sends logs to Loki
- **IAM Role (IRSA)**: Allows Loki to access S3 bucket securely
- **S3 Bucket**: Stores all log data

---

## Step-by-Step Setup

### Step 1: Create S3 Bucket

**Action:** Create an S3 bucket to store Loki logs.

1. Go to **AWS Console** → **S3**
2. Click **Create bucket**
3. Configure:
   - **Bucket name**: `loki-logs-storage-your-project` (replace with your project name)
   - **AWS Region**: `us-east-1` (or your preferred region)
   - **Block Public Access**: Keep all settings enabled (default)
   - **Bucket Versioning**: Optional (not required)
   - **Default encryption**: Enabled (recommended)
4. Click **Create bucket**

**Note:** Write down your bucket name - you'll need it in later steps.

---

### Step 2: Create IAM Policy for S3 Access

**Action:** Create an IAM policy that grants Loki permission to access the S3 bucket.

#### 2.1: Create Policy File

Create a file named `loki-s3-policy.json` with the following content:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "LokiS3BucketAccess",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket",
                "s3:GetBucketLocation",
                "s3:GetBucketVersioning",
                "s3:GetBucketNotification",
                "s3:GetBucketPolicy"
            ],
            "Resource": "arn:aws:s3:::loki-logs-storage-your-project"
        },
        {
            "Sid": "LokiS3ObjectAccess",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:GetObjectVersion",
                "s3:DeleteObjectVersion",
                "s3:GetObjectAcl",
                "s3:PutObjectAcl"
            ],
            "Resource": "arn:aws:s3:::loki-logs-storage-your-project/*"
        },
        {
            "Sid": "LokiS3ListObjects",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucketMultipartUploads",
                "s3:AbortMultipartUpload",
                "s3:ListMultipartUploadParts"
            ],
            "Resource": [
                "arn:aws:s3:::loki-logs-storage-your-project",
                "arn:aws:s3:::loki-logs-storage-your-project/*"
            ]
        }
    ]
}
```

**Important:** Replace `loki-logs-storage-your-project` with your actual bucket name in all three places.

#### 2.2: Create Policy in AWS Console

1. Go to **AWS Console** → **IAM** → **Policies**
2. Click **Create policy**
3. Click **JSON** tab
4. Paste the content from `loki-s3-policy.json`
5. Click **Next**
6. **Policy name**: `eks-loki-s3-policy`
7. **Description**: `Policy for Loki to access S3 bucket for log storage`
8. Click **Create policy**
9. **Copy the Policy ARN** (e.g., `arn:aws:iam::123456789012:policy/eks-loki-s3-policy`)

---

### Step 3: Get EKS Cluster OIDC Issuer URL

**Action:** Get the OIDC issuer URL from your EKS cluster.

1. Go to **AWS Console** → **EKS** → **Clusters**
2. Click on your cluster name
3. Go to **Configuration** tab
4. Scroll to **Details** section
5. Find **OpenID Connect provider URL**
6. Copy the URL (e.g., `https://oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B716D304`)
7. Remove `https://` to get the issuer ID (e.g., `oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B716D304`)

**Note:** Write down the issuer ID - you'll need it in the next step.

**Alternative (using AWS CLI):**
```bash
aws eks describe-cluster \
    --name your-cluster-name \
    --region us-east-1 \
    --query "cluster.identity.oidc.issuer" \
    --output text | sed 's|https://||'
```

---

### Step 4: Get AWS Account ID

**Action:** Get your AWS account ID.

**Option 1: AWS Console**
- Look at the top-right corner of AWS Console
- Your account ID is displayed there

**Option 2: AWS CLI**
```bash
aws sts get-caller-identity --query Account --output text
```

**Note:** Write down your account ID.

---

### Step 5: Create IAM Role Trust Policy

**Action:** Create a trust policy file for the IAM role.

Create a file named `loki-trust-policy.json` with the following content:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Federated": "arn:aws:iam::YOUR_ACCOUNT_ID:oidc-provider/OIDC_ISSUER_ID"
            },
            "Action": "sts:AssumeRoleWithWebIdentity",
            "Condition": {
                "StringEquals": {
                    "OIDC_ISSUER_ID:sub": "system:serviceaccount:monitoring:loki",
                    "OIDC_ISSUER_ID:aud": "sts.amazonaws.com"
                }
            }
        }
    ]
}
```

**Replace:**
- `YOUR_ACCOUNT_ID` with your AWS account ID (from Step 4)
- `OIDC_ISSUER_ID` with the issuer ID (from Step 3)

**Example:**
If your account ID is `123456789012` and issuer ID is `oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B716D304`, the file should look like:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B716D304"
            },
            "Action": "sts:AssumeRoleWithWebIdentity",
            "Condition": {
                "StringEquals": {
                    "oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B716D304:sub": "system:serviceaccount:monitoring:loki",
                    "oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B716D304:aud": "sts.amazonaws.com"
                }
            }
        }
    ]
}
```

---

### Step 6: Create IAM Role

**Action:** Create an IAM role that Loki will use to access S3.

1. Go to **AWS Console** → **IAM** → **Roles**
2. Click **Create role**
3. **Trusted entity type**: Select **Web identity**
4. **Identity provider**: 
   - If your OIDC provider is listed, select it
   - Otherwise, click **Add provider** and enter your OIDC issuer URL
5. **Audience**: `sts.amazonaws.com`
6. Click **Next**
7. **Add condition** (if not automatically added):
   - **Condition key**: `StringEquals`
   - **Key**: `oidc.eks.REGION.amazonaws.com/id/ISSUER_ID:sub`
   - **Value**: `system:serviceaccount:monitoring:loki`
   - Click **Add condition**
   - **Key**: `oidc.eks.REGION.amazonaws.com/id/ISSUER_ID:aud`
   - **Value**: `sts.amazonaws.com`
8. Click **Next**
9. **Permissions**: Search for and select `eks-loki-s3-policy` (the policy created in Step 2)
10. Click **Next**
11. **Role name**: `LokiS3Role`
12. **Description**: `IAM role for Loki to access S3 bucket`
13. Click **Create role**
14. **Copy the Role ARN** (e.g., `arn:aws:iam::123456789012:role/LokiS3Role`)

---

### Step 7: Create Helm Values File

**Action:** Create a Helm values file that configures both Loki and Promtail.

Create a file named `loki-promtail-values.yaml` with the following content:

```yaml
loki:
  image:
    repository: grafana/loki
    tag: 2.9.3
    pullPolicy: IfNotPresent
  
  serviceAccount:
    create: true
    name: "loki"
    namespace: "monitoring"
    annotations:
      eks.amazonaws.com/role-arn: arn:aws:iam::YOUR_ACCOUNT_ID:role/LokiS3Role
      
  env:
    - name: AWS_REGION
      value: "us-east-1"
  
  config:
    auth_enabled: true
    
    chunk_store_config:
      max_look_back_period: 720h
    
    common:
      instance_addr: 127.0.0.1
      path_prefix: /tmp/loki
      replication_factor: 1
      ring:
        kvstore:
          store: inmemory
    
    ingester:
      lifecycler:
        ring:
          kvstore:
            store: inmemory
          replication_factor: 1
      chunk_block_size: 262144
      chunk_idle_period: 1m
      chunk_retain_period: 10s
      chunk_target_size: 1572864
      max_transfer_retries: 0
      max_chunk_age: 1m
      wal:
        checkpoint_duration: 5m
        dir: /tmp/loki/wal
        enabled: true
    
    schema_config:
      configs:
      - from: "2020-10-24"
        index:
          period: 24h
          prefix: loki_index_
        object_store: aws 
        schema: v11
        store: boltdb-shipper
    
    server:
      grpc_listen_port: 9095
      http_listen_port: 3100
      log_level: info
    
    storage_config:
      aws:  
        s3: s3://us-east-1/loki-logs-storage-your-project
        region: us-east-1
        bucketnames: loki-logs-storage-your-project
        endpoint: ""  
        s3forcepathstyle: false
        insecure: false
        backoff_config:
          max_period: 10s
          max_retries: 10
          min_period: 100ms
      
      boltdb_shipper:
        active_index_directory: /tmp/loki/boltdb-shipper-active
        cache_location: /tmp/loki/boltdb-shipper-cache
        cache_ttl: 24h
        shared_store: aws  
    
    limits_config:
      enforce_metric_name: false
      reject_old_samples: false
      ingestion_rate_mb: 10
      ingestion_burst_size_mb: 20
      per_stream_rate_limit: 5MB
      per_stream_rate_limit_burst: 20MB
      retention_period: 720h
      max_query_length: 12000h
    
    table_manager:
      retention_deletes_enabled: false
      retention_period: 720h
  
  persistence:
    enabled: false
  
  resources:
    requests:
      cpu: 500m
      memory: 2Gi
    limits:
      cpu: 2
      memory: 4Gi
  
  service:
    type: ClusterIP
    port: 3100

promtail:
  enabled: true

  config:
    logLevel: info
    serverPort: 3101

    clients:
      - url: http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/push
        tenant_id: your-environment

        backoff_config:
          min_period: 500ms
          max_period: 5m
          max_retries: 10

        batchsize: 1048576
        batchwait: 1s
        timeout: 10s

    positions:
      filename: /run/promtail/positions.yaml

    scrapeConfigs: |
      - job_name: kubernetes-pods
        pipeline_stages:
          - cri: {}
        kubernetes_sd_configs:
          - role: pod
        relabel_configs:
          - source_labels:
              - __meta_kubernetes_pod_node_name
            target_label: node_name
          - source_labels:
              - __meta_kubernetes_namespace
            target_label: namespace
          - source_labels:
              - __meta_kubernetes_pod_name
            target_label: pod
          - source_labels:
              - __meta_kubernetes_pod_container_name
            target_label: container
          - replacement: your-environment
            target_label: environment
          - replacement: your-cluster-name
            target_label: cluster
          - action: labelmap
            regex: __meta_kubernetes_pod_label_(.+)
          - source_labels:
              - __meta_kubernetes_pod_uid
              - __meta_kubernetes_pod_container_name
            target_label: __path__
            separator: /
            replacement: /var/log/pods/*$1/*.log

  resources:
    limits:
      cpu: 200m
      memory: 256Mi
    requests:
      cpu: 100m
      memory: 128Mi

fluent-bit:
  enabled: false

grafana:
  enabled: false
```

**Replace the following values:**

1. `YOUR_ACCOUNT_ID` → Your AWS account ID (from Step 4)
   - Location: Line 12 in `eks.amazonaws.com/role-arn`

2. `loki-logs-storage-your-project` → Your S3 bucket name (from Step 1)
   - Locations: 
     - Line 66: `s3: s3://us-east-1/loki-logs-storage-your-project`
     - Line 68: `bucketnames: loki-logs-storage-your-project`

3. `us-east-1` → Your AWS region (if different)
   - Locations:
     - Line 16: `value: "us-east-1"`
     - Line 66: `s3: s3://us-east-1/...`
     - Line 67: `region: us-east-1`

4. `your-environment` → Your environment name (e.g., staging, production, development)
   - Location: Line 100: `tenant_id: your-environment`
   - Location: Line 130: `replacement: your-environment`

5. `your-cluster-name` → Your EKS cluster name
   - Location: Line 133: `replacement: your-cluster-name`

**Verification Command:**
```bash
# Check if all replacements are done
grep -i "YOUR_ACCOUNT_ID\|loki-logs-storage-your-project\|your-environment\|your-cluster-name" loki-promtail-values.yaml
```

If this command returns any results, you still have placeholders to replace.

---

### Step 8: Create Kubernetes Namespace

**Action:** Create the `monitoring` namespace where Loki and Promtail will be deployed.

```bash
kubectl create namespace monitoring
```

**Verify:**
```bash
kubectl get namespace monitoring
```

Expected output:
```
NAME         STATUS   AGE
monitoring   Active   1s
```

---

### Step 9: Add Grafana Helm Repository

**Action:** Add the Grafana Helm repository which contains the Loki stack chart.

```bash
helm repo add grafana https://grafana.github.io/helm-charts
```

**Update repository:**
```bash
helm repo update
```

**Verify:**
```bash
helm repo list
```

Expected output should include:
```
NAME    	URL                                    
grafana 	https://grafana.github.io/helm-charts
```

**Search for Loki chart:**
```bash
helm search repo grafana/loki-stack
```

---

### Step 10: Install Loki and Promtail

**Action:** Install both Loki and Promtail using Helm.

```bash
helm install loki-stack grafana/loki-stack \
    --namespace monitoring \
    --create-namespace \
    --values loki-promtail-values.yaml \
    --timeout 10m \
    --wait
```

**Expected output:**
```
NAME: loki-stack
LAST DEPLOYED: [timestamp]
NAMESPACE: monitoring
STATUS: deployed
REVISION: 1
TEST SUITE: None
```

**If installation fails:**
- Check the error message
- Verify all values in `loki-promtail-values.yaml` are correct
- See [Troubleshooting](#troubleshooting) section

---

## Verification

### Step 11: Verify Pods are Running

**Check all pods:**
```bash
kubectl get pods -n monitoring
```

**Expected output:**
```
NAME                    READY   STATUS    RESTARTS   AGE
loki-xxxxxxxxxx-xxxxx   1/1     Running   0          2m
promtail-xxxxxxxxxx     1/1     Running   0          2m
```

**If pods are not running:**
- Check pod status: `kubectl get pods -n monitoring`
- Describe pod: `kubectl describe pod -n monitoring <pod-name>`
- Check logs: `kubectl logs -n monitoring <pod-name>`

### Step 12: Verify Services

**Check services:**
```bash
kubectl get svc -n monitoring
```

**Expected output:**
```
NAME    TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
loki    ClusterIP   10.100.x.x      <none>        3100/TCP   2m
```

### Step 13: Check Loki Logs

**View Loki logs:**
```bash
kubectl logs -n monitoring -l app=loki --tail=50
```

**Look for:**
- No error messages
- Messages like "Loki started" or "server listening"

### Step 14: Check Promtail Logs

**View Promtail logs:**
```bash
kubectl logs -n monitoring -l app=promtail --tail=50
```

**Look for:**
- No error messages
- Messages indicating successful log collection
- Messages like "Pushing data" or "sending batch"

### Step 15: Test Loki Endpoint

**Port forward to Loki:**
```bash
kubectl port-forward -n monitoring svc/loki 3100:3100
```

**In another terminal, test readiness:**
```bash
curl http://localhost:3100/ready
```

**Expected output:**
```
ready
```

**Test metrics endpoint:**
```bash
curl http://localhost:3100/metrics
```

**Test labels endpoint:**
```bash
curl http://localhost:3100/loki/api/v1/labels
```

### Step 16: Verify ServiceAccount Annotation

**Check ServiceAccount:**
```bash
kubectl get serviceaccount loki -n monitoring -o yaml
```

**Verify the annotation exists:**
```yaml
annotations:
  eks.amazonaws.com/role-arn: arn:aws:iam::YOUR_ACCOUNT_ID:role/LokiS3Role
```

**Alternative command:**
```bash
kubectl get sa loki -n monitoring -o jsonpath='{.metadata.annotations.eks\.amazonaws\.com/role-arn}'
```

### Step 17: Verify Promtail is Sending Logs

**Check Promtail logs for successful pushes:**
```bash
kubectl logs -n monitoring -l app=promtail --tail=100 | grep -i "push\|error\|success"
```

**Look for successful push messages.**

---

## Troubleshooting

### Issue 1: Pods Not Starting

**Symptoms:**
- Pods stuck in `Pending` or `CrashLoopBackOff` state

**Diagnosis:**
```bash
# Describe the pod
kubectl describe pod -n monitoring <pod-name>

# Check events
kubectl get events -n monitoring --sort-by='.lastTimestamp'

# Check logs
kubectl logs -n monitoring <pod-name>
```

**Common Causes:**
1. **Insufficient resources**: Check node resources
2. **Image pull errors**: Verify image repository is accessible
3. **Configuration errors**: Check values file syntax

**Solution:**
- Verify values file is valid YAML
- Check resource limits are appropriate
- Ensure image repository is accessible

---

### Issue 2: Loki Cannot Access S3

**Symptoms:**
- Loki logs show S3 access denied errors
- Loki pod restarts frequently

**Diagnosis:**
```bash
# Check ServiceAccount annotation
kubectl get sa loki -n monitoring -o yaml

# Check Loki logs
kubectl logs -n monitoring -l app=loki | grep -i "s3\|error\|denied"
```

**Common Causes:**
1. **Missing IAM role annotation**: ServiceAccount doesn't have the role ARN
2. **Incorrect IAM role**: Role doesn't have S3 permissions
3. **Wrong bucket name**: Bucket name in config doesn't match actual bucket

**Solution:**
1. Verify ServiceAccount has the correct annotation:
   ```bash
   kubectl annotate serviceaccount loki -n monitoring \
       eks.amazonaws.com/role-arn=arn:aws:iam::YOUR_ACCOUNT_ID:role/LokiS3Role \
       --overwrite
   ```
2. Delete and recreate Loki pod:
   ```bash
   kubectl delete pod -n monitoring -l app=loki
   ```
3. Verify IAM role has the S3 policy attached
4. Verify bucket name in values file matches actual bucket

---

### Issue 3: Promtail Cannot Connect to Loki

**Symptoms:**
- Promtail logs show connection errors
- Promtail cannot push logs to Loki

**Diagnosis:**
```bash
# Check Promtail logs
kubectl logs -n monitoring -l app=promtail | grep -i "error\|connection\|refused"

# Check if Loki service exists
kubectl get svc loki -n monitoring

# Test connectivity from Promtail pod
kubectl exec -n monitoring -it <promtail-pod-name> -- \
    wget -O- http://loki.monitoring.svc.cluster.local:3100/ready
```

**Common Causes:**
1. **Loki service not running**: Loki pod is not healthy
2. **Wrong service URL**: Promtail config has incorrect Loki URL
3. **Network policy**: Network policies blocking traffic

**Solution:**
1. Verify Loki pod is running:
   ```bash
   kubectl get pods -n monitoring -l app=loki
   ```
2. Verify Loki service exists:
   ```bash
   kubectl get svc loki -n monitoring
   ```
3. Check Promtail config has correct URL:
   ```yaml
   url: http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/push
   ```
4. Restart Promtail:
   ```bash
   kubectl delete pod -n monitoring -l app=promtail
   ```

---

### Issue 4: High Memory Usage

**Symptoms:**
- Pods being killed due to OOM (Out of Memory)
- High memory consumption

**Diagnosis:**
```bash
# Check pod resource usage
kubectl top pods -n monitoring

# Check pod status
kubectl get pods -n monitoring
```

**Solution:**
Increase resource limits in `loki-promtail-values.yaml`:

```yaml
loki:
  resources:
    requests:
      cpu: 1000m
      memory: 4Gi
    limits:
      cpu: 4
      memory: 8Gi
```

Then upgrade:
```bash
helm upgrade loki-stack grafana/loki-stack \
    --namespace monitoring \
    --values loki-promtail-values.yaml
```

---

### Issue 5: Helm Installation Fails

**Symptoms:**
- Helm install command fails with error

**Diagnosis:**
```bash
# Check Helm release status
helm status loki-stack -n monitoring

# Check Helm release history
helm history loki-stack -n monitoring
```

**Common Causes:**
1. **Invalid YAML**: Values file has syntax errors
2. **Missing values**: Required values not provided
3. **Chart version**: Chart version incompatible

**Solution:**
1. Validate YAML syntax:
   ```bash
   yamllint loki-promtail-values.yaml
   # or
   python3 -c "import yaml; yaml.safe_load(open('loki-promtail-values.yaml'))"
   ```
2. Check for missing values:
   ```bash
   grep -i "YOUR_ACCOUNT_ID\|your-project\|your-environment\|your-cluster" loki-promtail-values.yaml
   ```
3. Try with different chart version:
   ```bash
   helm install loki-stack grafana/loki-stack \
       --namespace monitoring \
       --values loki-promtail-values.yaml \
       --version 0.41.0
   ```

---

## Maintenance

### Upgrade Loki and Promtail

**Check current version:**
```bash
helm list -n monitoring
```

**Upgrade to new version:**
```bash
# Update Helm repository
helm repo update

# Upgrade release
helm upgrade loki-stack grafana/loki-stack \
    --namespace monitoring \
    --values loki-promtail-values.yaml \
    --timeout 10m \
    --wait
```

### Backup Configuration

**Export current values:**
```bash
helm get values loki-stack -n monitoring > loki-promtail-values-backup.yaml
```

### Uninstall

**Uninstall Loki and Promtail:**
```bash
helm uninstall loki-stack -n monitoring
```

**Delete namespace (optional):**
```bash
kubectl delete namespace monitoring
```

**Note:** This will delete all resources in the monitoring namespace. Make sure you have backups if needed.

### Monitor Log Storage

**Check S3 bucket usage:**
- Go to AWS Console → S3 → Your bucket
- Check storage metrics
- Monitor costs

**Check Loki metrics:**
```bash
kubectl port-forward -n monitoring svc/loki 3100:3100
curl http://localhost:3100/metrics | grep loki
```

---

## Configuration Reference

### Loki Configuration Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `loki.config.storage_config.aws.bucketnames` | S3 bucket name | Required |
| `loki.config.storage_config.aws.region` | AWS region | `us-east-1` |
| `loki.config.limits_config.retention_period` | Log retention period | `720h` (30 days) |
| `loki.resources.requests.memory` | Memory request | `2Gi` |
| `loki.resources.limits.memory` | Memory limit | `4Gi` |

### Promtail Configuration Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `promtail.config.clients[0].url` | Loki endpoint URL | Required |
| `promtail.config.clients[0].tenant_id` | Tenant ID | Required |
| `promtail.resources.requests.memory` | Memory request | `128Mi` |
| `promtail.resources.limits.memory` | Memory limit | `256Mi` |

---

## Quick Reference Commands

```bash
# Check pods
kubectl get pods -n monitoring

# Check services
kubectl get svc -n monitoring

# View Loki logs
kubectl logs -n monitoring -l app=loki --tail=50

# View Promtail logs
kubectl logs -n monitoring -l app=promtail --tail=50

# Port forward to Loki
kubectl port-forward -n monitoring svc/loki 3100:3100

# Test Loki endpoint
curl http://localhost:3100/ready

# Check ServiceAccount
kubectl get sa loki -n monitoring -o yaml

# Upgrade Helm release
helm upgrade loki-stack grafana/loki-stack \
    --namespace monitoring \
    --values loki-promtail-values.yaml

# Uninstall
helm uninstall loki-stack -n monitoring
```

---

## Additional Resources

- [Grafana Loki Documentation](https://grafana.com/docs/loki/latest/)
- [Promtail Documentation](https://grafana.com/docs/loki/latest/clients/promtail/)
- [Loki Helm Chart](https://github.com/grafana/helm-charts/tree/main/charts/loki-stack)
- [AWS IAM Roles for Service Accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)

---

## Support

If you encounter issues not covered in this guide:

1. Check the [Troubleshooting](#troubleshooting) section
2. Review Loki and Promtail logs
3. Check AWS CloudWatch logs (if enabled)
4. Review Helm release status
5. Consult Grafana Loki documentation

---

**Document Version:** 1.0  
**Last Updated:** 2025-02-22  
**Author:** Infrastructure Team
