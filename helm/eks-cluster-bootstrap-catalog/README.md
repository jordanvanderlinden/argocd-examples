# EKS Cluster Bootstrap Catalog

This Helm chart serves as a centralized catalog for deploying essential applications and components to bootstrap an EKS cluster. It acts as a parent application that manages multiple child ArgoCD applications, allowing you to configure and deploy various cluster components through a single values file.

## Overview

The `eks-cluster-bootstrap-catalog` is designed to simplify the process of setting up a new EKS cluster with commonly required components. Instead of managing multiple individual ArgoCD applications, you can configure all desired applications through a single Helm chart deployment.

## Architecture

This chart follows a parent-child pattern where:
- The parent chart (this one) generates ArgoCD Application manifests
- Each child application is deployed as a separate ArgoCD Application
- All applications share common cluster configuration values
- Individual applications can be enabled/disabled as needed

## Available Applications

### 1. AWS Load Balancer Controller
Deploys the AWS Load Balancer Controller for managing Application Load Balancers (ALBs) and Network Load Balancers (NLBs) in EKS.

**Configuration:**
```yaml
alb_controller:
  enabled: true
  version: "1.13.4"
  sa_role_arn: "arn:aws:iam::ACCOUNT:role/aws-load-balancer-controller-role"
```

### 2. Karpenter
Deploys Karpenter for automatic node provisioning and scaling in EKS clusters.

**Configuration:**
```yaml
karpenter:
  enabled: true
  version: 1.6.1
  sa_role_arn: "arn:aws:iam::ACCOUNT:role/karpenter-controller-role"
  interruption_queue: "https://sqs.REGION.amazonaws.com/ACCOUNT/karpenter-interruption-queue"
  karpenter_node_role_name: "KarpenterNodeRole-{{ .Values.cluster_name }}"
```

### 3. Custom Application Template
A flexible template for deploying any custom Helm chart or application. Starting point for possible future apps. Not all fields need to be used.

**Configuration:**
```yaml
app_template:
  enabled: true
  version: "1.0.0"
  repoURL: "https://charts.example.com"
  path: "my-app"
  chart: "my-app"
  releaseName: "my-app"
  namespace: "my-app"
  automated_sync: true
```

## Required Cluster Configuration

The following values are required for all applications:

```yaml
# Cluster-wide values
cluster_name: "my-eks-cluster"
cluster_endpoint: "https://CLUSTER_ID.gr7.REGION.eks.amazonaws.com"
destination_server: "https://kubernetes.default.svc"  # or use destination_server_name
destination_server_name: "in-cluster"  # or use destination_server
project: "default"
region: "us-west-2"
vpc_id: "vpc-12345678"
```

## Example ArgoCD Application Manifest

Here's an example of how to deploy this bootstrap catalog using ArgoCD:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cluster-bootstrap-catalog
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  destination:
    name: in-cluster
    namespace: argocd
  sources:
    - repoURL: "https://github.com/your-org/argocd-examples"
      path: "helm/eks-cluster-bootstrap-catalog"
      targetRevision: HEAD
      helm:
        valuesObject:
          # Cluster configuration
          cluster_name: "production-eks-cluster"
          cluster_endpoint: "https://ABCDEF123456.gr7.us-west-2.eks.amazonaws.com"
          destination_server_name: "in-cluster"
          project: "default"
          region: "us-west-2"
          vpc_id: "vpc-12345678"
          
          # Enable AWS Load Balancer Controller
          alb_controller:
            enabled: true
            version: "1.13.4"
            sa_role_arn: "arn:aws:iam::123456789012:role/aws-load-balancer-controller-role"
          
          # Enable Karpenter
          karpenter:
            enabled: true
            version: "1.6.1"
            sa_role_arn: "arn:aws:iam::123456789012:role/karpenter-controller-role"
            interruption_queue: "https://sqs.us-west-2.amazonaws.com/123456789012/karpenter-interruption-queue"
            karpenter_node_role_name: "KarpenterNodeRole-production-eks-cluster"
          
  project: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

## Usage

1. **Prepare your cluster**: Ensure ArgoCD is installed and configured in your EKS cluster
2. **Configure values**: Update the values in the ArgoCD Application manifest with your specific cluster details
3. **Deploy**: Apply the ArgoCD Application manifest to deploy the bootstrap catalog
4. **Monitor**: Check the ArgoCD UI to monitor the deployment of all child applications

## Benefits

- **Centralized Management**: Configure all cluster components from a single location
- **Consistent Configuration**: Share common cluster values across all applications
- **Selective Deployment**: Enable only the applications you need
- **Version Control**: Manage all application versions in one place
- **Easy Scaling**: Add new applications by extending the chart templates

## Prerequisites

- EKS cluster with ArgoCD installed
- Appropriate IAM roles configured for AWS Load Balancer Controller and Karpenter
- SQS queue configured for Karpenter interruption handling (if using Karpenter)
- VPC and networking properly configured

## Contributing

To add new applications to this catalog:

1. Create a new template file in the `templates/` directory
2. Add corresponding configuration values to `values.yaml`
3. Update this README with documentation for the new application
4. Test the deployment with your specific use case
