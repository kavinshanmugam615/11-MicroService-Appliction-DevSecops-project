#  Online shopping E-commerce Website and 11-MicroService-Appliction-DevSecops-project

## This project Forked from the https://github.com/GoogleCloudPlatform/microservices-demo (Org source)

## For more projects, check out  

**Online Boutique** is a cloud-first microservices demo application.  The application is a
web-based e-commerce app where users can browse items, add them to the cart, and purchase them.


## Architecture

[![Architecture of
microservices](/docs/img/architecture-diagram.png)](https://youtu.be/KNH_qe1vJAg)


| Service                                              | Language      | Description                                                                                                                       |
| ---------------------------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| [frontend](/src/frontend)                           | Go            | Exposes an HTTP server to serve the website. Does not require signup/login and generates session IDs for all users automatically. |
| [productcatalogservice](/src/productcatalogservice) | Go            | Provides the list of products from a JSON file and ability to search products and get individual products.                        |
| [shippingservice](/src/shippingservice)             | Go            | Gives shipping cost estimates based on the shopping cart. Ships items to the given address (mock)                                 |
| [checkoutservice](/src/checkoutservice)             | Go            | Retrieves user cart, prepares order and orchestrates the payment, shipping and the email notification.                            |
| [cartservice](/src/cartservice)                     | C#            | Stores the items in the user's shopping cart in Redis and retrieves it.                                                           |
| [currencyservice](/src/currencyservice)             | Node.js       | Converts one money amount to another currency. Uses real values fetched from European Central Bank. It's the highest QPS service. |
| [paymentservice](/src/paymentservice)               | Node.js       | Charges the given credit card info (mock) with the given amount and returns a transaction ID.                                     |
| [emailservice](/src/emailservice)                   | Python        | Sends users an order confirmation email (mock).                                                                                   |
| [recommendationservice](/src/recommendationservice) | Python        | Recommends other products based on what's given in the cart.                                                                      |
| [loadgenerator](/src/loadgenerator)                 | Python/Locust | Continuously sends requests imitating realistic user shopping flows to the frontend.                                              |
| [adservice](/src/adservice)                         | Java          | Provides text ads based on given context words.                                                                                   |

## Screenshots

| Home Page                                                                                                         | Checkout Screen                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| [![Screenshot of store homepage](/docs/img/online-boutique-frontend-1.png)](/docs/img/online-boutique-frontend-1.png) | [![Screenshot of checkout screen](/docs/img/online-boutique-frontend-2.png)](/docs/img/online-boutique-frontend-2.png) |


## Table of Contents

- [Prerequisites](#prerequisites)
- [System Update & Common Packages](#system-update--common-packages)
- [Java](#java)
- [Jenkins](#jenkins)
- [Docker](#docker)
- [Trivy](#trivy-vulnerability-scanner)
- [Jenkins Plugins to Install](#jenkins-plugins-to-install)
- [Jenkins Credentials to Store](#jenkins-credentials-to-store)
- [Jenkins Tools Configuration](#jenkins-tools-configuration)
- [Jenkins System Configuration](#jenkins-system-configuration)
- [EKS ALB Ingress Kubernetes Setup Guide](#eks-alb-ingress-kubernetes-setup-guide)
- [Monitor Kubernetes with Prometheus](#monitor-kubernetes-with-prometheus)
- [Installing Argo CD](#installing-argo-cd)
- [Notes and Recommendations](#notes-and-recommendations)

---


## Ports to Enable in Security Group

| Service         | Port  |
|-----------------|-------|
| HTTP            | 80    |
| HTTPS           | 443   |
| SSH             | 22    |
| Jenkins         | 8080  |
| SonarQube       | 9000  |


## Jenkins Plugins to Install

- Eclipse Temurin installer Plugin
- NodeJS
- Email Extension Plugin
- OWASP Dependency-Check Plugin
- Pipeline: Stage View Plugin
- SonarQube Scanner for Jenkins
- Go
- .NET SDK Support

This project demonstrates the end-to-end implementation of a production-ready Online Shopping E-commerce platform using 11 microservices, each built with different programming languages (Java, Python, Golang, Node.js, .NET). The architecture leverages Kubernetes, Helm, GitOps, and DevSecOps practices to ensure scalability, security, and continuous delivery.

## Key Highlights

Microservices Architecture

Designed and implemented 11 microservices, each responsible for a core domain (e.g., User, Catalog, Cart, Payment, Order, Notification).

Multi-language support to reflect real-world polyglot microservices environments.

CI/CD Automation

Configured Jenkins pipelines to automate build, test, and deployment workflows.

Integrated unit and integration testing to ensure code stability.

Code Quality & Security

Integrated SonarQube for static code analysis, code quality, and security vulnerabilities.

Applied Trivy, Bandit, and Dependency-Track for container and dependency vulnerability scanning.

Containerization & Secure Image Management

Built and published Docker images securely to container registries.

Enforced best practices for image security and versioning.

Kubernetes Deployment with GitOps

Managed deployments using Helm charts and GitOps workflows.

Automated environment provisioning and application updates via Git repositories.

Networking & DNS Management

Configured AWS Route 53 for DNS management.

Applied secure networking principles for service communication within the Kubernetes cluster.

Monitoring & Observability

Monitored application health and infrastructure using Kubernetes-native monitoring tools.

Implemented logging and alerting for proactive incident response.

DevSecOps Practices

Security embedded at every stage of the CI/CD pipeline.

Policies for least privilege, secrets management, and vulnerability scanning applied consistently across microservices.

## Outcome

This project provides a real-world, hands-on demonstration of modern DevSecOps practices. It showcases how an enterprise-grade e-commerce platform can be developed, tested, secured, and deployed in a scalable and automated Kubernetes environment.

## Skills Demonstrated:

Microservices architecture (polyglot)

CI/CD automation (Jenkins)

Static & dynamic security testing (SonarQube, Trivy, Bandit)

Containerization & Kubernetes orchestration

GitOps for automated deployments

Cloud networking and DNS (AWS Route 53)

DevSecOps best practices in a full lifecycle

Python Pyenv
