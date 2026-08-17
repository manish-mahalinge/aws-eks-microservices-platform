# AWS EKS Microservices Platform

A containerized microservices application deployed on **Amazon EKS**, demonstrating Kubernetes orchestration, AWS load balancing, Helm-based deployments, and application monitoring.

## Tech Stack

* **Cloud:** AWS, Amazon EKS
* **Containers:** Docker
* **Orchestration:** Kubernetes
* **Deployment:** Helm
* **Load Balancing:** AWS Load Balancer Controller, ALB
* **Databases:** MongoDB, MySQL
* **Monitoring:** Prometheus
* **CI/CD:** GitHub Actions

## Architecture

```text
                    Internet
                       |
                       v
              AWS Application Load Balancer
                       |
                       v
                  Amazon EKS
                       |
        +--------------+--------------+
        |              |              |
       Web        Microservices    Databases
                     |
       +------+------+------+------+
       |      |      |      |      |
     Cart   User  Payment Shipping Catalogue
```

## Microservices

* Web
* Catalogue
* Cart
* User
* Payment
* Shipping
* Dispatch
* Ratings

## Deployment

Connect to the EKS cluster:

```bash
aws eks update-kubeconfig \
  --region us-east-1 \
  --name <cluster-name>
```

Deploy the application:

```bash
kubectl apply -f EKS/
```

Verify:

```bash
kubectl get pods
kubectl get svc
kubectl get ingress
```

## Key Highlights

* Deployed a multi-service application on Amazon EKS
* Containerized services using Docker
* Configured Kubernetes networking and service discovery
* Integrated AWS Application Load Balancer
* Used Helm for Kubernetes application management
* Added Prometheus-compatible application metrics
* Included load-generation support for testing

## License

Apache 2.0
