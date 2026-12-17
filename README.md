<div align="center">
<h1>  Infrastructure portfolio </h1> 
   <h2> Technology Stack </h2>
</div>
<div align="center"><img src="static/neon_fintech.png" alt="Production Cluster" width="220"></div>

<div align="center">

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)

![License](https://img.shields.io/github/license/alexmaksimov-dev/infrastructure-portfolio)
![Last Commit](https://img.shields.io/github/last-commit/alexmaksimov-dev/infrastructure-portfolio)
</div>


Every trading day begins long before the opening bell.

Applications need to be deployed, services need to be available, data needs to flow, and infrastructure needs to be ready. When the market is open, there isn't much room for surprises.
Behind the scenes, there is an entire world of systems that most people never see.

This repository explores one part of that world: the infrastructure behind applications and services in a financial organization.

Built around practical experience at Moscow Exchange, it covers Kubernetes, networking, GitOps, monitoring, centralized logging, and backup automation.From preparing virtual machines to deploying applications across multiple environments, the idea is to show not just which technologies were used, but how the pieces fit together.

Because when the market opens, infrastructure should already be doing its job.

## Infrastructure Overview
### Production Environment

### How it works? 

<p align="center">
  <img src="static/k8s_infra_prod.drawio.png" alt="Production Cluster">
</p>
The infrastructure is built around a distributed, highly available distributed Proxmox VE cluster spanning three geographically separate data centers. The data centers are interconnected through a VXLAN overlay network, providing Layer 2 connectivity across the distributed environment. The cluster provides the virtualization foundation for Kubernetes, which serves as the primary application platform.

External requests enter the infrastructure through DNS Round Robin, which distributes incoming connections across the HAProxy entry points.

The HAProxy layer consists of three nodes operating in a high-availability configuration with a shared virtual IP concept. TLS termination takes place at this layer.

After processing the incoming connection, HAProxy forwards traffic to the NodePort endpoints exposed by the nginx Ingress Controller across the Kubernetes worker nodes.


### Development Environment

<p align="center">
  <img src="static/k8s_infra_dev.drawio.png" alt="Dev Cluster">
</p>

The development environment follows the same underlying infrastructure architecture as the primary Kubernetes environment, providing a consistent platform for application development and testing.

Unlike the primary environment, the development cluster uses a dedicated pfSense gateway as its network perimeter and central traffic management point.

The gateway provides several key functions:

- **HAProxy** — handles incoming traffic and distributes requests to the development environment.
- **WireGuard VPN** — provides secure remote connectivity through an encrypted tunnel.
- **Firewall** — enforces network access policies and filters incoming and outgoing traffic.

The pfSense gateway serves as a centralized entry and security point for the development environment. While the Kubernetes infrastructure follows the same architectural principles as the primary cluster, the network perimeter is implemented as a standalone gateway rather than a high-availability setup.

## GitOps & Application Delivery



### How it works? 

<p align="center">
  <img src="static/gitOpsFlow.drawio.png" alt="Dev Cluster">
</p>


Application delivery was built around a Git-driven workflow, combining automated container image builds with continuous deployment to Kubernetes.

The process began with a developer pushing changes to the `dev`(for example) branch of the application repository. This triggered a CI pipeline responsible for building a new container image and publishing it to the container registry.

Instead of generating a unique image tag for every release, the pipeline consistently used the branch name as the image tag. As a result, each new build overwrote the previously published image under the `dev` tag.

The deployment process was automated through Argo CD Image Updater, which monitored the container registry for changes in the image digest. Once a new image was detected, it initiated the update process, allowing Argo CD to reconcile the application state and deploy the updated version to Kubernetes.

### **Image Tagging Strategy**

One of the notable characteristics of this delivery model was the use of mutable image tags.

Rather than assigning a unique tag to every build, the pipeline used the source branch name as the image tag. This meant that multiple builds from the same branch shared a single tag, with each new build replacing its previous reference in the registry.

For example:

| Build        | Git branch | Image tag | Image digest    |
| ------------ | ---------- | --------- | --------------- |
| First build  | dev        | `dev`     | `sha256:aaa...` |
| Second build | dev        | `dev`     | `sha256:bbb...` |
| Third build  | dev        | `dev`     | `sha256:ccc...` |

Although the image tag remained unchanged, its underlying digest changed with every new build and *CI pipeline independent from the Helm charts repository*.