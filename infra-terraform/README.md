# 🚀 Deploy a Three-Tier Application on AWS EKS using Terraform
Ce projet illustre comment créer, conteneuriser et déployer une architecture de type production dans le cloud en suivant les meilleures pratiques DevOps.

# 
## 📁 [Project structure](#Project-structure)

```text
3-tier-app-Deployment/
├── backend/              # Node.js backend code
├── frontend/             # React frontend code
├── mongo/                # MongoDB Kubernetes manifests
├── k8s_manifests/        # K8s manifests for frontend, backend, ingress
└── terra-config/         # Terraform files to provision AWS infrastructure
```

#
## ⚙️ [Technologies Used](#technologies-used)
                        
- Terraform (Infrastructure as Code)
- Amazon EKS (Kubernetes Cluster)
- Amazon ECR (Docker image registry)
- Amazon S3 (Terraform remote state storage)
- Kubernetes (App deployment & orchestration)
- Helm (Load Balancer controller installation)
- React + Node.js + MongoDB (Application stack)

#
## 📦 [Prerequisites](#prerequisites)

Make sure you have the following installed and configured:

- [ ] AWS Account + IAM user with AdministratorAccess
- [ ] AWS CLI
- [ ] Docker
- [ ] Terraform
- [ ] kubectl
- [ ] eksctl
- [ ] helm
