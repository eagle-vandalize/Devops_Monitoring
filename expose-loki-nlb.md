# Exposing Loki via Network Load Balancer (NLB) for Amazon Grafana

## Overview
This guide explains how to expose a Loki service running in Kubernetes (currently using ClusterIP) via an AWS Network Load Balancer (NLB) so it can be accessed from Amazon Grafana as a data source.

## Prerequisites
- Kubernetes cluster with Loki deployed
- AWS Load Balancer Controller installed in the cluster
- `kubectl` configured to access your cluster
- AWS CLI configured (optional, for verification)
- Appropriate IAM permissions for creating load balancers

## Step 1: Check Current Loki Service

First, verify your current Loki service configuration:

```bash
# List all services in monitoring namespace
kubectl get svc -n monitoring | grep loki

# Get detailed service information
kubectl get svc loki -n monitoring -o yaml
```

Note the following:
- Service name
- Port number (typically 3100)
- Selector labels used by the service

## Step 2: Identify Loki Pod Labels

You need to identify the correct selector labels for your Loki pods to ensure the NLB service targets the right pods:

```bash
# Option 1: Get labels from Loki pods
kubectl get pods -n monitoring -l app=loki --show-labels

# Option 2: Get labels from a specific pod
kubectl get pods -n monitoring | grep loki
kubectl get pod <loki-pod-name> -n monitoring -o yaml | grep -A 5 labels
```

Common label selectors:
- `app: loki`
- `app.kubernetes.io/name: loki`
- `release: loki`

## Step 3: Create NLB Service Configuration

Create a YAML file `loki-nlb-service.yaml` with the following configuration:

### For Internal NLB (Recommended for Security)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: loki-nlb
  namespace: monitoring
  annotations:
    # Use Network Load Balancer
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    # Internal NLB (only accessible within VPC)
    service.beta.kubernetes.io/aws-load-balancer-internal: "true"
    # Enable cross-zone load balancing
    service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
    # Target type (ip mode works better with NLB)
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: "ip"
    # Health check settings
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-interval: "30"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-timeout: "5"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-healthy-threshold: "2"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-unhealthy-threshold: "2"
spec:
  type: LoadBalancer
  ports:
    - name: http
      port: 3100
      targetPort: 3100
      protocol: TCP
  selector:
    # UPDATE THESE LABELS TO MATCH YOUR LOKI PODS
    app: loki
    # Alternative common selectors:
    # app.kubernetes.io/name: loki
    # release: loki
```

### For External NLB (Public Access)

If you need external access (not recommended for production), remove the `internal: "true"` annotation:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: loki-nlb
  namespace: monitoring
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    # Remove the internal annotation for external access
    service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: "ip"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-interval: "30"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-timeout: "5"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-healthy-threshold: "2"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-unhealthy-threshold: "2"
spec:
  type: LoadBalancer
  ports:
    - name: http
      port: 3100
      targetPort: 3100
      protocol: TCP
  selector:
    app: loki
```

**Important:** Update the `selector` section to match your actual Loki pod labels from Step 2.

## Step 4: Apply the Service

Apply the service configuration:

```bash
kubectl apply -f loki-nlb-service.yaml
```

## Step 5: Wait for NLB Creation

The NLB creation may take 2-5 minutes. Monitor the service status:

```bash
# Watch the service until it gets an EXTERNAL-IP
kubectl get svc loki-nlb -n monitoring -w
```

Or check periodically:

```bash
kubectl get svc loki-nlb -n monitoring
```

Once ready, you'll see output like:

```
NAME       TYPE           CLUSTER-IP      EXTERNAL-IP                                                              PORT(S)          AGE
loki-nlb   LoadBalancer   10.100.x.x      k8s-monitoring-loki-nlb-xxxxxxxxxx-xxxxxxxxxxxx.elb.us-east-1.amazonaws.com   3100:xxxxx/TCP   2m
```

## Step 6: Get the NLB Endpoint

Extract the NLB DNS name:

```bash
# Get the full DNS name
kubectl get svc loki-nlb -n monitoring -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
echo

# Or get all service details
kubectl get svc loki-nlb -n monitoring -o yaml
```

The endpoint URL will be: `http://<NLB-DNS-NAME>:3100`

Example: `http://k8s-monitoring-loki-nlb-abc123def-1234567890.elb.us-east-1.amazonaws.com:3100`

## Step 7: Verify Loki Accessibility

Test the connection to ensure Loki is accessible:

```bash
# Test from within the cluster
kubectl run -it --rm debug --image=curlimages/curl --restart=Never -- \
  curl http://<NLB-DNS-NAME>:3100/ready

# Test the Loki API
kubectl run -it --rm debug --image=curlimages/curl --restart=Never -- \
  curl http://<NLB-DNS-NAME>:3100/loki/api/v1/labels

# Test from an EC2 instance in the same VPC (for internal NLB)
curl http://<NLB-DNS-NAME>:3100/ready
```

Expected response for `/ready` endpoint: `ready`

## Step 8: Configure Amazon Grafana

### For Internal NLB

If you used an internal NLB, ensure Amazon Grafana is in the same VPC or connected via:
- VPC peering
- Transit Gateway
- VPN/Direct Connect

1. Navigate to Amazon Grafana console
2. Go to **Configuration** → **Data Sources**
3. Click **Add data source**
4. Select **Loki**
5. Configure:
   - **Name**: `Loki (Staging)` or similar
   - **URL**: `http://<NLB-DNS-NAME>:3100`
   - **Access**: Server (default)
   - **HTTP Method**: GET (default)
6. Click **Save & Test**

### For External NLB

1. Use the public DNS name from Step 6
2. Configure the same way as above with the public DNS name
3. **Security Note**: Consider restricting access via Security Groups or AWS WAF

## Step 9: Security Configuration

### Internal NLB Security

For internal NLBs, ensure proper network connectivity:
- Verify VPC routing tables
- Check security groups allow traffic on port 3100
- Ensure Amazon Grafana can reach the NLB subnet

### External NLB Security

If using an external NLB, restrict access:

1. **Get the NLB Security Group:**
   ```bash
   aws elbv2 describe-load-balancers \
     --query 'LoadBalancers[?contains(LoadBalancerName, `loki`)].{Name:LoadBalancerName,SecurityGroups:SecurityGroups}' \
     --output table
   ```

2. **Update Security Group Rules:**
   - Allow inbound traffic on port 3100 only from:
     - Amazon Grafana IP addresses
     - Specific CIDR blocks
     - Or use AWS WAF for more advanced filtering

3. **Example Security Group Rule:**
   ```bash
   aws ec2 authorize-security-group-ingress \
     --group-id <NLB-SECURITY-GROUP-ID> \
     --protocol tcp \
     --port 3100 \
     --cidr <GRAFANA-CIDR-BLOCK>
   ```

## Troubleshooting

### NLB Not Getting an External IP

**Symptoms:** Service remains in `<pending>` state

**Solutions:**
```bash
# Check service events
kubectl describe svc loki-nlb -n monitoring

# Verify AWS Load Balancer Controller is installed
kubectl get deployment -n kube-system aws-load-balancer-controller

# Check controller logs
kubectl logs -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller --tail=50
```

**Common Issues:**
- AWS Load Balancer Controller not installed
- Insufficient IAM permissions
- Subnet tags missing (for internal NLB)

### Cannot Connect from Grafana

**Symptoms:** Connection timeout or refused

**Solutions:**
1. **Verify Network Connectivity:**
   ```bash
   # Test from EC2 instance in same VPC
   curl -v http://<NLB-DNS-NAME>:3100/ready
   ```

2. **Check Security Groups:**
   - Ensure NLB security group allows inbound on port 3100
   - Ensure target security group allows traffic from NLB

3. **Verify DNS Resolution:**
   ```bash
   nslookup <NLB-DNS-NAME>
   dig <NLB-DNS-NAME>
   ```

4. **Check VPC Routing:**
   - Verify route tables allow traffic between Grafana and NLB subnets

### Health Checks Failing

**Symptoms:** NLB shows targets as unhealthy

**Solutions:**
```bash
# Check Loki pod health
kubectl get pods -n monitoring -l app=loki

# Check Loki logs
kubectl logs -n monitoring -l app=loki --tail=50

# Verify Loki is listening on port 3100
kubectl exec -n monitoring <loki-pod-name> -- netstat -tlnp | grep 3100

# Test health endpoint directly
kubectl exec -n monitoring <loki-pod-name> -- curl localhost:3100/ready
```

**Common Issues:**
- Loki pod not running
- Wrong target port in service configuration
- Security group blocking health check traffic

### Service Selector Mismatch

**Symptoms:** NLB created but no targets registered

**Solutions:**
```bash
# Verify pod labels match service selector
kubectl get pods -n monitoring --show-labels | grep loki
kubectl get svc loki-nlb -n monitoring -o yaml | grep -A 5 selector

# Update service if labels don't match
kubectl edit svc loki-nlb -n monitoring
```

## Quick Reference Commands

```bash
# Create the service
kubectl apply -f loki-nlb-service.yaml

# Check service status
kubectl get svc loki-nlb -n monitoring

# Get NLB endpoint
kubectl get svc loki-nlb -n monitoring -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'

# Test connectivity
curl http://<NLB-DNS-NAME>:3100/ready

# View service details
kubectl describe svc loki-nlb -n monitoring

# View service YAML
kubectl get svc loki-nlb -n monitoring -o yaml

# Check NLB targets (via AWS CLI)
aws elbv2 describe-target-health \
  --target-group-arn <TARGET-GROUP-ARN>

# Delete service (if needed)
kubectl delete svc loki-nlb -n monitoring
```

## Additional Configuration Options

### Custom Health Check Path

If Loki uses a custom health check endpoint:

```yaml
annotations:
  service.beta.kubernetes.io/aws-load-balancer-healthcheck-path: "/loki/ready"
```

### SSL/TLS Termination

For HTTPS access, you can add SSL certificate:

```yaml
annotations:
  service.beta.kubernetes.io/aws-load-balancer-ssl-cert: "arn:aws:acm:region:account:certificate/cert-id"
  service.beta.kubernetes.io/aws-load-balancer-backend-protocol: "http"
  service.beta.kubernetes.io/aws-load-balancer-ssl-ports: "3100"
```

### Custom Subnets

To specify specific subnets for the NLB:

```yaml
annotations:
  service.beta.kubernetes.io/aws-load-balancer-subnets: "subnet-12345,subnet-67890"
```

## Best Practices

1. **Use Internal NLB**: For production environments, always use internal NLBs unless external access is specifically required.

2. **Security Groups**: Implement least-privilege security group rules, allowing access only from necessary sources.

3. **Health Checks**: Configure appropriate health check intervals and thresholds based on your Loki deployment.

4. **Monitoring**: Set up CloudWatch alarms for NLB health and target health metrics.

5. **Cost Optimization**: Use cross-zone load balancing only if needed, as it may incur additional data transfer costs.

6. **Documentation**: Keep track of NLB endpoints and update documentation when changes occur.

## Related Documentation

- [AWS Load Balancer Controller Documentation](https://kubernetes-sigs.github.io/aws-load-balancer-controller/)
- [Amazon EKS User Guide - Network Load Balancer](https://docs.aws.amazon.com/eks/latest/userguide/network-load-balancing.html)
- [Grafana Loki Documentation](https://grafana.com/docs/loki/latest/)

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Review AWS Load Balancer Controller logs
3. Verify Loki pod logs for application-level issues
4. Check AWS CloudWatch logs for NLB-related errors
