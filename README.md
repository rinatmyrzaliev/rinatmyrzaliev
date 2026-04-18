# Hi, I'm Rinat 👋

**DevOps Engineer focused on Kubernetes platforms for high-traffic e-commerce.**

6+ years in infrastructure and reliability engineering, most recently on the Reliability org at a large-scale sports e-commerce platform handling unpredictable traffic events — jersey drops, flash sales, Super Bowl spikes — on systems that cannot go down.

---

## What I care about

- **Platform engineering** — building paved roads so product teams ship safely and fast
- **Reliability under spikes** — autoscaling, capacity planning, progressive delivery
- **Cost-aware infrastructure** — right-sizing, Spot, Karpenter, FinOps instincts
- **Security as a default** — OIDC everywhere, short-lived credentials, secret hygiene
- **Observability that informs action** — SLOs, burn-rate alerts, useful runbooks

## Tech I work with daily

`AWS` · `EKS` · `Terraform` · `Helm` · `ArgoCD` · `GitHub Actions` · `Prometheus` · `Grafana` · `Loki` · `Vault` · `External Secrets Operator` · `Karpenter` · `KEDA` · `Argo Rollouts` · `Python` · `Go (reading)` · `Node.js`

---

## Portfolio

A connected set of labs — each project builds on the last to form one coherent platform. Architecture decisions, trade-offs, and breakage logs are documented in each repo.

| Repo | What it demonstrates |
|------|----------------------|
| [`platform-foundation`](https://github.com/rinatmyrzaliev/platform-foundation) | Terraform-provisioned EKS with IRSA, GitHub Actions OIDC federation, cost-optimized VPC layout. Documented ADRs on every cost-vs-production trade-off. |
| [`platform-golden-path`](https://github.com/rinatmyrzaliev/platform-golden-path) | Internal developer platform — Helm library chart, ArgoCD ApplicationSets, baked-in ESO. New services onboard via a single values file. |
| [`platform-observability`](https://github.com/rinatmyrzaliev/platform-observability) | SLO platform with multi-window multi-burn-rate alerts (Google SRE pattern), recording rules, dashboards-as-code, runbook-linked alerts. |
| [`platform-delivery`](https://github.com/rinatmyrzaliev/platform-delivery) | Progressive delivery via Argo Rollouts with Prometheus AnalysisTemplates driving canary promotion and auto-rollback. |
| [`platform-autoscaling`](https://github.com/rinatmyrzaliev/platform-autoscaling) | Karpenter + KEDA for spike workloads, with a k6 harness that replays synthetic "jersey drop" traffic patterns against SLOs. |
| [`platform-alert-copilot`](https://github.com/rinatmyrzaliev/platform-alert-copilot) | LLM-powered alert triage — enriches Prometheus alerts with ArgoCD deploy context and log correlation, posted to Slack with hypotheses. |

---

## Get in touch

- Open to DevOps / Platform Engineer / SRE roles
- 📫 Rinat.myrz@gmail.com · 💼 linkedin.com/in/rinat-myrz · 🌐 rinat-devops-engineer.online
