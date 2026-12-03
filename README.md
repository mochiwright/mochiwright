# Hi, I'm mochiwright 🍡

**Platform & backend engineer.** I build and run the infrastructure behind cloud platforms: Kubernetes clusters, Helm charts, VM and container image pipelines, registries, and the Go services that tie them together. I like systems that are boring to operate because they were built carefully.

- 🧱 **Day to day:** Kubernetes workloads and Helm charts, image pipelines and registries, message queues and Postgres operations, Go microservices
- 🔭 **Working with:** KubeVirt, Headlamp, Prometheus and Grafana, RabbitMQ, Redis, Postgres, GitHub Actions
- 📚 **Going deep on:** Kubernetes security (CKA → CKS), AWS, networking and Linux internals, DevSecOps pipelines

## 🛠 Stack

**Infrastructure**
![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/helm-%230F1689.svg?style=for-the-badge&logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![KubeVirt](https://img.shields.io/badge/kubevirt-%2300A9CE.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/linux-%23FCC624.svg?style=for-the-badge&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)

**Observability & Data**
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white)
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/rabbitmq-%23FF6600.svg?style=for-the-badge&logo=rabbitmq&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-%23C72E49.svg?style=for-the-badge&logo=minio&logoColor=white)

**Languages & Backend**
![Go](https://img.shields.io/badge/go-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Bash](https://img.shields.io/badge/bash-%23121011.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Django](https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Keycloak](https://img.shields.io/badge/keycloak-%234D4D4D.svg?style=for-the-badge&logo=keycloak&logoColor=white)

## 📂 Things I've built

| Project | What it is |
|---|---|
| [**can-i-lose-data**](https://github.com/mochiwright/can-i-lose-data) | Finds Kubernetes credentials that can destroy data beyond recovery. Joins RBAC, identity hops, PV reclaim policies, snapshots and Velero backups, with a proof path for every finding. Go, 100% test coverage, checked against a real API server; ships as a kubectl plugin, Homebrew formula, container image and GitHub Action |
| [todo-saas-django-tenants](https://github.com/mochiwright/todo-saas-django-tenants) | Multi-tenant SaaS with schema-per-tenant Postgres isolation, Keycloak identity, and Prefect background workflows |
| [galleryapp-miniio](https://github.com/mochiwright/galleryapp-miniio) | Gallery app with per-user S3-compatible buckets on MinIO and Keycloak-backed auth |

## 🤝 Open source

- **[Headlamp](https://github.com/kubernetes-sigs/headlamp)** (Kubernetes SIG UI): fixes to how pod, PVC, PV and PodDisruptionBudget status is shown — [#7765](https://github.com/kubernetes-sigs/headlamp/pull/7765) merged, more in review
- **[KubeVirt](https://github.com/kubevirt/kubevirt)**: a virt-handler fix for socket path comparison — [#19178](https://github.com/kubevirt/kubevirt/pull/19178) in review

![Profile views](https://komarev.com/ghpvc/?username=mochiwright&style=flat&color=326ce5)
