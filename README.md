# MicroK8s Labo

A hands-on laboratory for experimenting with **MicroK8s** and Kubernetes concepts.
* `Write_upL5.md` / `L5.md` – Lab notes and documentation
## Overview

This repository contains configuration files, manifests, and documentation used to practice and test Kubernetes features in a local **MicroK8s** environment.

The lab focuses on:

* Deploying applications
* Working with Ingress (NGINX)
* Using persistent storage (NFS)
* Scaling workloads
* Exploring Kubernetes tools and dashboards

##  Project Structure

* `nginx-ingress/` – NGINX Ingress configuration
* `ingress-to-the-rest/` – Ingress routing examples
* `nginx-nfs/` – NGINX with NFS persistent storage
* `Scaler/` – Scaling experiments
* `whoami.yaml` – Test application deployment
* `headlamp.yaml` – Kubernetes UI deployment
* `SK-Kubewall.yaml` – Cluster visualization tool
* `config.txt` – Environment configuration
* `LAB5-MISSION-KUBERNETES.pdf` – Lab assignment

##  Requirements

* Ubuntu or Linux environment
* MicroK8s installed
* kubectl (included with MicroK8s)
* Basic knowledge of Kubernetes

Install MicroK8s:

```bash
sudo snap install microk8s --classic
microk8s status --wait-ready
```

Enable useful add-ons:

```bash
microk8s enable dns ingress storage
```

## Lab Goals

* Understand Kubernetes resource deployment
* Configure Ingress and routing
* Work with persistent volumes
* Practice scaling and monitoring
* Explore Kubernetes dashboards and tools


