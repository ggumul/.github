![Ggumul Engineering](https://raw.githubusercontent.com/ggumul/.github/main/assets/banner.svg)

# Ggumul — Backend, Full-Stack & Kubernetes Platform Engineering

Production backend, web/mobile, and Kubernetes GitOps engineering based in South Korea (UTC+9).

**Core stack:** Kotlin, Spring Boot, NestJS, Node.js, TypeScript, React, Next.js, PostgreSQL, Redis, Docker, Kubernetes (K3s, AWS EKS), Argo CD, GitLab CI, Jenkins, Flutter, Playwright, and Python (automation & static analysis).

## Featured Open-Source Repositories

| Repository | Focus | CI |
| --- | --- | --- |
| [csv-order-reconciler](https://github.com/ggumul/csv-order-reconciler) | Zero-dependency Node.js CLI & library for EN/KO payment vs. order CSV checks | [![CI](https://github.com/ggumul/csv-order-reconciler/actions/workflows/ci.yml/badge.svg)](https://github.com/ggumul/csv-order-reconciler/actions/workflows/ci.yml) |
| [arch-guard-lite](https://github.com/ggumul/arch-guard-lite) | Zero-dependency Python static boundary analyzer (TS/JS, Kotlin/Java, baseline, SARIF/JUnit) | [![CI](https://github.com/ggumul/arch-guard-lite/actions/workflows/ci.yml/badge.svg)](https://github.com/ggumul/arch-guard-lite/actions/workflows/ci.yml) |
| [k3s-gitops-security-starter](https://github.com/ggumul/k3s-gitops-security-starter) | Hardened K3s & Argo CD Kustomize baseline (PSS restricted, NetworkPolicy, CVE gate) | [![CI](https://github.com/ggumul/k3s-gitops-security-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/ggumul/k3s-gitops-security-starter/actions/workflows/ci.yml) |

## Selected Engineering Case Studies

| Case Study | Stack | Key Outcome |
| --- | --- | --- |
| [Multi-Environment K3s GitOps & Monitoring](https://ggumul.com/en/work/k3s-gitops) | K3s · Argo CD · GitLab CI · Docker · Redis | Unified scattered deployments into GitOps and cut web builds from 525s to 53.6s with MinIO cache. |
| [Unified Commerce Backend & AWS EKS GitOps](https://ggumul.com/en/work/subscription-backend) | Kotlin · Spring Boot · PostgreSQL · AWS EKS | Built NHN KCP one-time, recurring, and refund flows with idempotency checks and cancel recovery. |
| [Architecture Checker & Central Security CI](https://ggumul.com/en/work/code-guard-ci) | Python · GitLab CI · Kotlin · TypeScript | Built a dependency-free static analyzer (275 tests, 4 adoption modes) and enforced central CVE gates. |
| [Cloud Provisioning & Usage-Based Billing](https://ggumul.com/en/work/own-cloud) | Kotlin · Spring Boot · Kubernetes · Toss Billing | Automated async app provisioning with failure rollback, KST invoicing, and overdue restrictions. |
| [Real-Time Chat App, Server & Deployment](https://ggumul.com/en/work/realtime-chat-system) | Flutter · React · Node.js · Socket.IO · Redis | Moved read receipts from DB joins to Redis/socket events and hardened external admin access. |
| [Order & Settlement System and Backups](https://ggumul.com/en/work/order-settlement-system) | Kotlin · Spring Boot · React · PostgreSQL | Added failed/unstarted batch alerts, periodic PostgreSQL restore checks, and Playwright E2E tests. |
| [B2B SaaS Modules & Incident Fixes](https://ggumul.com/en/work/b2b-saas-backend) | Kotlin · NestJS · TypeScript · PostgreSQL · Redis | Fixed concurrency races, IDOR, batch N+1, connection saturation, and migrated to Redis Sentinel. |

## Free Browser-Based Engineering Tools

Client-side tools (no sign-in required, data stays in your browser):

- [Vibe-coded app audit](https://lab.ggumul.com/en/tools/vibe-audit) — Free 15-point check before you launch an AI-built web app
- [Payment and order CSV reconciler](https://lab.ggumul.com/en/tools/csv-reconcile) — Compare order and payment CSVs for missing, duplicated, or mismatched rows
- [Project estimate](https://lab.ggumul.com/en/tools/quote-scope) — Estimate fixed-scope work and delivery windows
- [Admin demo](https://lab.ggumul.com/en/tools/demo-backoffice) — Try booking and operations admin workflows

## Links & Contact

- Portfolio: https://ggumul.com/en
- Email: ggumul.dev@gmail.com
