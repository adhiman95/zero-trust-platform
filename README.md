# Zero-Trust GitOps & FinOps Platform

A lightweight, production-pattern Kubernetes platform built on K3s.

## Core Capabilities

- GitOps continuous delivery with Argo CD
- Kubernetes security and policy enforcement with Kyverno
- Container image scanning, SBOM generation and signing
- Secrets management with Vault and External Secrets Operator
- Observability with Prometheus, Grafana and SLO monitoring
- Kubernetes cost visibility with OpenCost
- Infrastructure as Code with OpenTofu and Ansible

## Infrastructure

- OS: Linux Mint 22.3
- Kubernetes: K3s
- GitOps: Argo CD
- Package management: Helm

## Security Principles

- Never commit credentials, kubeconfigs or private keys.
- Avoid plaintext secrets in Git.
- Verify container images before deployment.
- Enforce security policies at admission time.
