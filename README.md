# Kubernetes Security & Networking Lab

Projekt demonstracyjny bezpieczeństwa, sieci oraz RBAC w Kubernetes z wykorzystaniem manifestów YAML.

## Cel projektu

Celem projektu było wdrożenie bezpiecznego środowiska Kubernetes z konfiguracją:

- RBAC
- Service Accounts
- Pod Security Admission (PSA)
- Network Policies
- Deploymentów aplikacji frontend/backend
- Service typu ClusterIP oraz NodePort

Projekt odwzorowuje podstawowe praktyki bezpieczeństwa stosowane w środowiskach produkcyjnych Kubernetes.

## Wykorzystane technologie

- Kubernetes
- Minikube
- Docker
- Nginx
- RBAC
- Service Accounts
- Pod Security Admission
- Network Policies

## Zakres projektu

Środowisko składa się z następujących komponentów:

- Namespace `app-dev`
- Namespace `app-prod`
- Service Account `cicd-bot`
- Role i ClusterRole
- RoleBinding i ClusterRoleBinding
- Deployment frontend
- Deployment backend
- Service ClusterIP
- Service NodePort
- ConfigMap dla konfiguracji nginx
- Network Policies
- Testy PSA restricted

## Architektura

- aplikacja została podzielona na frontend oraz backend
- frontend został udostępniony przez Service typu NodePort
- backend działa wewnątrz klastra jako ClusterIP
- komunikacja backendu została ograniczona przez NetworkPolicy
- namespace `app-prod` działa z restrykcyjnym poziomem PSA
- RBAC ogranicza dostęp użytkowników i service accountów do wybranych zasobów
- wdrożono zasadę „Zero Trust” poprzez domyślne blokowanie ruchu sieciowego

## Struktura projektu

```bash
k8s-lesson37-homework/
│
├── namespaces/
│   ├── app-dev.yaml
│   └── app-prod.yaml
│
├── rbac/
│   ├── cicd-bot.yaml
│   ├── deployment-manager-role.yaml
│   ├── deployment-manager-binding.yaml
│   ├── node-reader-clusterrole.yaml
│   └── node-reader-binding.yaml
│
├── configmaps/
│   └── custom-nginx-conf.yaml
│
├── deployments/
│   ├── frontend.yaml
│   ├── backend.yaml
│   ├── psa-violation.yaml
│   └── psa-fixed.yaml
│
├── services/
│   ├── frontend-service.yaml
│   └── backend-service.yaml
│
├── network-policies/
│   ├── default-deny-all.yaml
│   ├── allow-frontend-ingress.yaml
│   ├── allow-frontend-backend.yaml
│   └── allow-dns-egress.yaml
│
├── reports/
│   └── psa-report.md
│
└── README.md
```

## Komendy wdrożeniowe

```bash
kubectl apply -f namespaces/
kubectl apply -f rbac/
kubectl apply -f configmaps/
kubectl apply -f deployments/
kubectl apply -f services/
kubectl apply -f network-policies/
```

## Weryfikacja środowiska

```bash
kubectl get namespaces
kubectl get pods -n app-dev
kubectl get svc -n app-dev
kubectl get networkpolicy -n app-dev
```

## Rezultat projektu

Projekt demonstruje:

- konfigurację RBAC i Service Accounts
- wykorzystanie Pod Security Admission
- izolację ruchu sieciowego przy użyciu Network Policies
- wdrażanie aplikacji frontend/backend
- konfigurację polityki „Zero Trust”
- podstawowe praktyki bezpieczeństwa Kubernetes
