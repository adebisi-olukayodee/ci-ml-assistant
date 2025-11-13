# CI-ML-Assistant

**Intelligent CI/CD Pipeline Assistant (n8n + ML)**

CI-ML-Assistant is a proof-of-concept platform that uses machine learning to analyze CI/CD pipeline failures and automatically suggest or trigger remediation actions. Workflows are orchestrated via **n8n**, and the system includes an **inference service** for failure classification and a **trainer module** for model updates.

---

## Features

* Analyze CI/CD pipeline failures and classify them (transient, infra, or code-related).
* Automatically trigger re-runs or create tickets based on ML predictions.
* Orchestrate workflows with **n8n** (webhooks, triggers, notifications).
* CI/CD pipeline integration with GitHub Actions.
* Local Dockerized inference service for real-time predictions.
* Terraform modules to provision log store and Kubernetes inference deployment.

---

## Folder Structure

```
ci-assistant/
├─ infra/
│  ├─ terraform-logstore/      # Terraform for OpenSearch or S3 index
│  └─ terraform-k8s-inference/ # Terraform for k8s namespace + deployment
├─ inference_service/
│  ├─ app/
│  │  └─ main.py               # FastAPI inference endpoint
│  ├─ model/                   # Produced model artifact (gitignored)
│  └─ Dockerfile
├─ trainer/
│  ├─ train.py                 # ETL + training script
│  └─ requirements.txt
├─ n8n-workflows/
│  └─ ci_failure_router.json   # n8n exported workflow
├─ .github/
│  └─ workflows/
│     ├─ ci-build.yml          # CI pipeline building service
│     └─ on-failure-webhook.yml# workflow_run -> calls n8n webhook on failure
README.md
```
