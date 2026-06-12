# OpenTelemetry DevOps Demo on AWS EKS

A hands-on DevOps portfolio project adapting the OpenTelemetry demo into a cloud-native delivery platform using AWS EKS, Terraform, GitHub Actions, Argo CD, Kustomize, Traefik and Ansible.

## Overview

This project demonstrates an end-to-end DevOps workflow covering infrastructure provisioning, container image build/versioning, and GitOps deployment to Kubernetes.

The project is split into three repositories:



| Repository | Purpose |
|---|---|
| [Infrastructure](https://github.com/felixngwhuk/opentelemetry-devops-demo-infra) | AWS EKS, VPC, IAM, load balancing and Terraform provisioning |
| [Application / CI](https://github.com/felixngwhuk/opentelemetry-devops-demo) | Docker image build, tagging and GitHub Actions workflows |
| [GitOps Deployment](https://github.com/felixngwhuk/opentelemetry-devops-demo-gitops) | Argo CD, Kustomize overlays and environment-specific deployment |

## Architecture

```mermaid
flowchart LR
    U[End user browser] --> D[Route 53 hosted zone\n*.devopsbyfelix.shop]
    D --> NLB[Internet-facing AWS NLB\nACM TLS termination]
    NLB -->|HTTP forwarded after TLS termination| T["Traefik on EKS\n(by Bootstrap scripts)"]

    T --> A1[Application 1]
    T --> A2[Application 2]
    T --> A3[Application N]
    T --> ARGO["Argo CD\n(by Bootstrap scripts)"]

    ADDONS_LB_CTL["Cluster add-ons :\nAWS Load Balancer Controller\n(by Bootstrap scripts)"] --> NLB
    ADDONS_EBS_CSI["Cluster add-ons :\nEBS CSI\n(by Bootstrap scripts)"]
    ADDONS_METRICS["Cluster add-ons :\nmetrics-server\n(by Bootstrap scripts)"]

    ADMIN[Administrator] --> BASTION
    BASTION["EC2 bastion (provisioned manually)\nAnsible-configured toolchain"] -->|kubectl / AWS IAM access| EKSCP["EKS control plane\n(Terraform-managed)"]
    EKSCP --> EKS

    subgraph AWS
      direction LR

      subgraph OPS_VPC["VPC (provisioned manually)"]
        direction TB
        subgraph OPS_PUBLIC["Public Subnet"]
          BASTION
        end
      end

      subgraph AWS_MANAGED["AWS-managed services outside VPC"]
        direction TB
        D
        EKSCP
      end

      subgraph EKS_VPC["EKS VPC (Terraform-managed)"]
        direction TB
        subgraph PUBLIC["Public Subnets"]
          NLB
          NAT[NAT Gateways]
        end

        subgraph PRIVATE["Private Subnets"]
          EKS["EKS managed node group\n(Terraform-managed)"]
          ADDONS_LB_CTL
          ADDONS_EBS_CSI
          ADDONS_METRICS
          T
          A1
          A2
          A3
          ARGO
        end
      end
    end

    OPS_VPC ~~~ AWS_MANAGED
    AWS_MANAGED ~~~ EKS_VPC
```

## What I Built

- Provisioned AWS infrastructure using **Terraform**.
- Deployed the OpenTelemetry demo to **AWS EKS**.
- Built **GitHub Actions** workflows for PR validation and release promotion.
- Published versioned **Docker** images.
- Implemented GitOps deployment using **Argo CD** and Kustomize.
- Configured environment-specific routing with **Route 53**, **AWS load balancing** and **Traefik**.
- Automated EC2 bastion/admin host setup with **Ansible**.
- Recreated the platform in around **15 minutes** using repeatable infrastructure and bootstrap automation.

## Technology Stack

- **AWS**: EKS, EC2, VPC, IAM, Route 53, ACM, S3, load balancing
- **Kubernetes**: EKS, kubectl, Helm, Kustomize
- **CI/CD**: GitHub Actions, Docker, release promotion
- **Infrastructure as Code**: Terraform
- **GitOps**: Argo CD
- **Automation**: Ansible, Bash, Linux
- **Routing**: Traefik, Route 53

## DevOps Skills Demonstrated

- CI/CD pipeline design
- Infrastructure as Code
- Kubernetes deployment
- GitOps release workflow
- Environment separation for dev, staging and production
- Linux automation
- Cloud infrastructure troubleshooting
- Repeatable platform rebuilds

## Screenshots

### GitHub Actions workflow

> Provision AWS Infrastrusture and initialise EKS Cluster 
>
> ![github-workflow1](docs/images/github-workflow1.png)

> Web Application Deployment for Production environment 
>
> ![github-workflow2](docs/images/github-workflow2.png)

### Argo CD application status

> Deploy the Opentelemetry for Dev, Stating and Prod environment 
>
> ![argocd1](docs/images/argocd1.png)

### EKS cluster/resources

> AWS EKS cluster provisioned with Terraform
> 
> ![eks-cluster1](docs/images/eks-cluster1.png)

> Managed node group configured to run the workloads on EKS.
> 
> ![eks-cluster2](docs/images/eks-cluster2.png)

> Environment-specific routing configured with Route 53
> 
> ![eks-cluster3](docs/images/eks-cluster3.png)

### Running application

> Demo Opentelemetry for Prod environment 
>
> ![web-app](docs/images/web-app.png)

### Branch and workflow trigger diagram

```mermaid
%%{init: {"theme": "base", "gitGraph": {"mainBranchOrder": 2, "showCommitLabel": true, "rotateCommitLabel": true}} }%%
gitGraph LR:
  commit id: "main starts"

  branch "feature/add-cart-observability" order: 1
  checkout "feature/add-cart-observability"
  commit id: "feature work 1"
  commit id: "feature work 2"
  commit id: "feature work 3 (PR Check)"


  checkout main
  merge "feature/add-cart-observability" id: "feature merge main (deploy DEV)"

  commit id: "new version branch (deploy STAGING)"

  branch "version/0.1" order: 4
  checkout "version/0.1"
  commit id: "tag v.0.1.0 (Deploy PROD)" tag: "v.0.1.0"

  checkout main
  branch "bugfix/fix-frontend-routing" order: 3
  checkout "bugfix/fix-frontend-routing"
  commit id: "bug fix"

  checkout main
  merge "bugfix/fix-frontend-routing" id: "bugfix merge main (deploy DEV)"

  checkout "version/0.1"
  merge "bugfix/fix-frontend-routing" id: "bugfix cherry pick (deploy STAGING)"
  commit id: "tag v.0.1.1 (Deploy PROD)" tag: "v.0.1.1"

  checkout main
  commit id: "next trunk change"
```

