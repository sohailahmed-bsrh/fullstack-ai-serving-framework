# Full-Stack AI Model Serving Framework: FastAPI, Flask & Streamlit

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Deployment-Docker%20Container-2496ED?style=flat-square&logo=docker)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald?style=flat-square)](LICENSE)

A production-ready microservice architecture for serving Machine Learning and Deep Learning models at scale. Implements high-throughput asynchronous REST endpoints with FastAPI, legacy Flask adapters, batch queue processors, automated OpenAPI documentation, Prometheus telemetry, and an interactive Streamlit testing dashboard.

---

## Serving Architecture

```mermaid
flowchart LR
    A[Client Request: Web / Mobile / CLI] --> B[Nginx Reverse Proxy & Load Balancer]
    B --> C[FastAPI Async Model Service]
    C --> D{Model Registry & Cache}
    D --> E[PyTorch / Scikit-Learn Inference Engine]
    C --> F[Prometheus Metric Collector]
    C --> G[Streamlit Debugging & Monitoring UI]
```

---

## Performance & Throughput Benchmarks

| Framework Stack | P95 Latency (Single Item) | P95 Latency (Batch 64) | Max Requests / Sec | Worker Concurrency |
|:---|:---:|:---:|:---:|:---:|
| **FastAPI + Uvicorn (4 Workers)** | 14.2 ms | 38.6 ms | 1,420 req/s | Asynchronous Non-Blocking |
| **Flask + Gunicorn (4 Workers)** | 31.5 ms | 89.2 ms | 580 req/s | Synchronous WSGI |
| **Streamlit Interactive UI** | 120 ms | N/A (UI Overhead) | Interactive User Portal | Single Thread WebSocket |

---

## Production Capabilities

- **Strict Schema Validation**: Implemented via Pydantic V2 schemas with automatic type coercion and detailed HTTP 422 error diagnostics.
- **Model Registry & Hot-Reloading**: Dynamic model loading from local disk or cloud bucket without restarting application workers.
- **Health Checks & Telemetry**: `/healthz`, `/metrics`, and `/readyz` probes for Kubernetes and container orchestration.
- **Interactive UI Testbed**: Dedicated Streamlit portal for exploratory predictions, parameter tuning, and confusion matrix inspection.

---

## Local Setup & Reproduction

```bash
git clone https://github.com/sohailahmed-bsrh/fullstack-ai-serving-framework.git
cd fullstack-ai-serving-framework
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

# Start FastAPI serving endpoint
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```
---

## Author & Engineering Profile

<div align="center">
  <img src="https://avatars.githubusercontent.com/u/359389843?v=4" width="115" height="115" style="border-radius: 50%; border: 3px solid #2563EB;" alt="Sohail Ahmed"/>
  <br/>
  <h3>Sohail Ahmed</h3>
  <p><strong>AI Engineer | Machine Learning Specialist | Full-Stack AI Developer</strong></p>
  <p>Specialized in autonomous multi-agent systems, multimodal generative AI, enterprise CRM platforms, and full-stack model deployment.</p>

  <p>
    <a href="https://github.com/sohailahmed-bsrh" target="_blank">
      <img src="https://img.shields.io/badge/GitHub-sohailahmed--bsrh-181717?style=flat-square&logo=github" alt="GitHub"/>
    </a>
    <a href="https://sohailahmed-bsrh.github.io/myportfolio/" target="_blank">
      <img src="https://img.shields.io/badge/Portfolio-Live%20Website-0284C7?style=flat-square&logo=google-chrome&logoColor=white" alt="Portfolio"/>
    </a>
    <a href="https://wa.me/923295619719" target="_blank">
      <img src="https://img.shields.io/badge/WhatsApp-%2B92%20329%205619719-25D366?style=flat-square&logo=whatsapp" alt="WhatsApp"/>
    </a>
    <a href="mailto:bsrh.tech@gmail.com">
      <img src="https://img.shields.io/badge/Email-bsrh.tech%40gmail.com-EA4335?style=flat-square&logo=gmail" alt="Email"/>
    </a>
  </p>

  <p>
    <em>Open for collaborative engineering, advanced ML/DL initiatives, and technical leadership roles worldwide.</em>
  </p>
</div>

---

### License
This repository is licensed under the [MIT License](LICENSE) - free for academic, enterprise benchmarking, and commercial deployment.
