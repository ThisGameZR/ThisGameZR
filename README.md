## Sahatham Promthongpan

Platform & Cloud Engineer in Thailand. I design, ship and run production systems on Kubernetes, with Go, GitOps and proper monitoring.

By day I'm a Solution Architect at Notus IT Solution, building systems for Thai energy, finance and industrial clients. My latest design is a high-availability streaming platform for PTT: leader-elected gateways, a 3-node Kafka cluster, and PostgreSQL failover on Patroni and etcd. I'm sitting the CKA in December 2026 and the CKS in February 2027.

Portfolio and resume: [thisgamezr-website.vercel.app](https://thisgamezr-website.vercel.app)

### NostalgiaGuesser

[![NostalgiaGuesser reveal screen](https://raw.githubusercontent.com/ThisGameZR/nostalgia-guesser/main/docs/screenshots/desktop-reveal.png)](https://github.com/ThisGameZR/nostalgia-guesser)

A guess-the-year photo game that runs on a K3s cluster I built and operate myself. Under the hood:
- Terraform for the server, firewall and DNS
- Kustomize overlays, with an Argo CD Application as the GitOps option
- cert-manager TLS, default-deny NetworkPolicies and hardened pods
- secrets from Vault through External Secrets
- SLO burn-rate alerts with runbooks
- CI that runs kubeconform, Trivy, govulncheck and cosign signing

[Repo](https://github.com/ThisGameZR/nostalgia-guesser) · [Architecture and decisions](https://github.com/ThisGameZR/nostalgia-guesser/blob/main/docs/architecture.md)

### Other projects

| Project | What it is |
| --- | --- |
| [US Stock & Options Tax Tracker](https://github.com/ThisGameZR/us-stock-tax-tracker) | A Docker Compose tool for Thai tax residents. It OCRs broker screenshots, works out FIFO gains, and matches them to money brought into Thailand. Runs entirely on your own machine, with daily PostgreSQL backups. |
| [Harngun](https://github.com/ThisGameZR/HarnGun) | A bill splitter for Thai group dinners: receipt OCR in the browser, a PromptPay QR for each person's share, and Supabase RLS behind short links. Runs on free tiers. |
| [Robolingo](https://github.com/ThisGameZR/robolingo) | An operator inbox for a LINE Official Account, built with Next.js and Drizzle. |

### Tools I use most

**Platform:** Kubernetes (K3s), Helm, Argo CD, Kustomize, Terraform, Docker, Vault, Linux, AWS, Azure, GCP<br>
**Observability:** Prometheus, Grafana, Loki, OpenTelemetry<br>
**Languages:** Go, Java / Spring Boot, TypeScript (NestJS, Next.js), Python (FastAPI)<br>
**Data:** PostgreSQL (Patroni), etcd, Kafka, RabbitMQ, Redis, Oracle

[sahatham.pr@gmail.com](mailto:sahatham.pr@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sahatham-promthongpan-784381274/)
