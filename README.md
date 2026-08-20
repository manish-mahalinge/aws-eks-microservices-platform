# AWS EKS Microservices Platform

A production-style microservices platform deployed on **Amazon EKS**, built to demonstrate container orchestration, cloud-native networking, and scalable application deployment on AWS.

## Overview

The project consists of multiple independent microservices running as containers and orchestrated through Kubernetes on Amazon EKS.

The application includes services for the web frontend, catalogue, cart, user management, payments, shipping, dispatch, and ratings, along with MongoDB and MySQL databases.

## Architecture

**Users → AWS Application Load Balancer → Amazon EKS → Microservices → Databases**

![Architecture Diagram](./<img width="1408" height="703" alt="architecture-diagram" src="https://github.com/user-attachments/assets/f6c657b7-3ba7-42d5-8e38-10bc9ebf4937" />
)

The platform uses the **AWS Load Balancer Controller** to integrate Kubernetes Ingress with AWS Application Load Balancers.

## Technology Stack

**AWS · EKS · Kubernetes · Docker · Helm · AWS Load Balancer Controller · MongoDB · MySQL · Prometheus · GitHub Actions**

## Key Features

* Microservices-based application architecture
* Containerized workloads using Docker
* Kubernetes orchestration on Amazon EKS
* AWS Application Load Balancer integration
* Helm-based application management
* Prometheus-compatible application metrics
* Multiple backend services with independent deployments
* Load-generation support for performance testing

## Project Structure

The repository contains the application source code, Docker configurations, Kubernetes manifests, Helm charts, and deployment configurations for different Kubernetes environments.

## License

Apache 2.0
