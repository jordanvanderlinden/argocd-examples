# ArgoCD Examples

This repository contains practical examples and templates for using ArgoCD (Argo Continuous Delivery) in various scenarios. These examples demonstrate best practices, common patterns, and real-world use cases for GitOps deployments with ArgoCD.

## Overview

ArgoCD is a declarative, GitOps continuous delivery tool for Kubernetes. This repository serves as a collection of working examples that you can use as starting points for your own ArgoCD implementations.

## Repository Structure

```
argocd-examples/
├── helm/                           # Helm chart examples
│   └── eks-cluster-bootstrap-catalog/  # EKS cluster bootstrap catalog
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── README.md
│       └── templates/
│           ├── alb_controller.yaml
│           ├── karpenter.yaml
│           └── app_template.yaml
└── README.md                       # This file
```

## Available Examples

### 1. EKS Cluster Bootstrap Catalog

**Location**: `helm/eks-cluster-bootstrap-catalog/`

A comprehensive Helm chart that demonstrates how to create a centralized catalog for bootstrapping EKS clusters with essential components. This example shows:

- **Parent-Child Pattern**: Using a parent Helm chart to generate multiple ArgoCD Application manifests
- **Centralized Configuration**: Managing multiple cluster components from a single values file
- **Selective Deployment**: Enabling/disabling individual applications as needed
- **Common Use Cases**: AWS Load Balancer Controller, Karpenter, and custom application templates

**Key Features**:
- Deploys AWS Load Balancer Controller for ALB/NLB management
- Configures Karpenter for automatic node provisioning
- Provides a flexible template for custom applications
- Shares common cluster configuration across all applications

**Use Case**: Perfect for teams that need to standardize their EKS cluster setup across multiple environments.

## Contributing

We welcome contributions! To add new examples:

1. Create a new directory for your example
2. Include a comprehensive README explaining the use case and configuration
3. Provide working ArgoCD Application manifests
4. Follow the existing structure and naming conventions
5. Test your example thoroughly before submitting

## Resources

- [ArgoCD Official Documentation](https://argo-cd.readthedocs.io/)
- [ArgoCD GitHub Repository](https://github.com/argoproj/argo-cd)
- [GitOps Best Practices](https://www.gitops.tech/)

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

If you have questions or need help with these examples:

1. Check the individual example README files for specific guidance
2. Review the ArgoCD documentation
3. Open an issue in this repository for bugs or improvements
4. Join the ArgoCD community discussions

---

**Note**: These examples are provided as-is for educational and reference purposes. Always review and customize them according to your specific requirements and security policies before using in production environments.