<div align="center">

# Nurdaulet Bolat

**Senior DevSecOps / Platform Engineer · SRE · Application Security**

I put security in the delivery path: policy-checked deploys, short-lived secrets, signed artifacts and alerts on what users actually feel.

Open to remote roles · Kazakhstan · remote (UTC+5)

[Portfolio: nvimq.is-a.dev](https://nvimq.is-a.dev/) · [LinkedIn: Nurdaulet Bolat](https://www.linkedin.com/in/nurdaulet-bolat) · [Email: nvimq.gitlab.io@gmail.com](mailto:nvimq.gitlab.io@gmail.com)

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![HashiCorp Vault](https://img.shields.io/badge/Vault-FFEC6E?style=flat-square&logo=vault&logoColor=black)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)

</div>

---

**Nurdaulet Bolat** (GitHub: `nvimq`) is a Senior DevSecOps / Platform Engineer and Site Reliability Engineer (SRE) with an application security focus, based in Kazakhstan and working remotely since 2018. He has 8 years in production infrastructure. Since 2023 he has secured a fintech platform in PCI-DSS scope on AWS: Amazon EKS clusters governed by Kyverno and Go admission webhooks, GitOps with Argo CD, HashiCorp Vault dynamic secrets, and software supply chain security in CI/CD.

## At a glance

- **Name:** Nurdaulet Bolat (Нурдаулет Болат), GitHub `nvimq`
- **Role:** Senior DevSecOps / Platform Engineer · SRE · Application Security
- **Experience:** 8 years in production infrastructure; Senior DevSecOps Engineer since 2023 (fintech, PCI-DSS scope)
- **Focus:** platform engineering and GitOps, Kubernetes security, CI/CD and supply chain security, SLO-based reliability
- **Core stack:** AWS, Kubernetes (EKS), Terraform, Argo CD, HashiCorp Vault, Kyverno, OPA, Istio, GitLab CI, GitHub Actions, Prometheus, Grafana, Go, Python
- **Location:** Kazakhstan, remote (UTC+5)
- **Open to:** remote DevSecOps, Platform, SRE, DevOps and Application Security roles; full-time or B2B contract; no visa sponsorship needed
- **Languages:** English (B2), Russian, Kazakh
- **Contact:** [nvimq.gitlab.io@gmail.com](mailto:nvimq.gitlab.io@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nurdaulet-bolat) · [Portfolio](https://nvimq.is-a.dev/)

## What I do

- **Platform engineering and GitOps.** Self-service CI/CD golden paths on Argo CD with Vault dynamic secrets and Entra ID SSO, so the secure way to ship is also the default one.
- **Kubernetes and AWS.** A multi-account AWS landing zone with SCP guardrails and least-privilege IAM; 15 EKS clusters held to a zero-privilege policy by Kyverno admission policies and Go mutating webhooks.
- **DevSecOps and application security.** SAST, DAST and SCA in CI (SonarQube, Semgrep, OWASP ZAP, Trivy, osv-scanner), Gitleaks secret scanning, CycloneDX SBOMs and Sigstore cosign signing. Secure code review and STRIDE threat models for web services and APIs: authN/authZ, IDOR and tenant isolation, JWT/OIDC, webhook signatures, SSRF.
- **SRE and observability.** Symptom-based SLI/SLO alerting on Prometheus, Grafana, Loki and OpenTelemetry; incident command, blameless postmortems and automated rollback on failed health checks.
- **Infrastructure as code.** Terraform and Terragrunt modules, Ansible and Packer, CIS-benchmarked base images, and SOC 2 evidence pulled from AWS and GitLab APIs by code instead of by hand.

## Featured work

These are public reference labs I built to run locally with free tools. They are not client code; client work stays under NDA.

| Repository | What it demonstrates |
| :--- | :--- |
| [devsecops-reference](https://github.com/nvimq/devsecops-reference) | Policy-as-code in OPA/Rego and Kyverno with tests, a hardened Terraform module next to a flagged insecure twin, PSA-restricted Kubernetes, Istio STRICT mTLS, and a secure CI/CD pipeline with secret scanning, SAST, SCA and SBOM. |
| [gitops-vault-golden-path](https://github.com/nvimq/gitops-vault-golden-path) | A GitOps golden path on kind: Argo CD app-of-apps, Vault-issued short-lived PostgreSQL credentials, and self-healing rollback by `git revert`. |
| [kyverno-go-admission-lab](https://github.com/nvimq/kyverno-go-admission-lab) | Defence-in-depth admission control: a Go mutating webhook injects hardened security contexts, Kyverno rejects root, privileged and untrusted-registry pods. |
| [secure-gitlab-ci-supply-chain](https://github.com/nvimq/secure-gitlab-ci-supply-chain) | Reusable GitLab CI supply chain templates: Gitleaks, Trivy, CycloneDX SBOM, Sigstore cosign signing and verification, and a policy gate with expiring waivers. |
| [slo-burn-rate-alerts](https://github.com/nvimq/slo-burn-rate-alerts) | Multi-window, multi-burn-rate SLO alerting on Prometheus and Alertmanager, proven with promtool unit tests. |
| [soc2-evidence-collector](https://github.com/nvimq/soc2-evidence-collector) | Continuous SOC 2 evidence from AWS and GitLab as canonical JSON, SHA-256 digest trees and Ed25519-signed bundles that detect tampering. |
| [shipyard](https://github.com/nvimq/shipyard) | A Go deployment orchestrator for Helm and Ansible targets with a PostgreSQL job queue, Prometheus health gates and automatic rollback. |
| [platform-stack](https://github.com/nvimq/platform-stack) | A platform repository for mixed Kubernetes and Windows estates: GitLab CI components, VictoriaMetrics and OpenSearch observability, Ansible, Terraform and a PowerShell ops module. |

Also public: [cloudshell](https://github.com/nvimq/cloudshell) runs my writeup walkthroughs on a free Google Cloud Shell machine, and [leetcode-cli](https://github.com/nvimq/leetcode-cli) fetches, tests and submits LeetCode solutions from the terminal in Go.

Private, described but not linked: a full security audit of a multi-tenant admin platform I run (passkeys, PostgreSQL row-level security, webhook HMAC with replay protection, strict CSP with Trusted Types, SBOM and cosign-signed releases), and a least-privilege Manifest V3 browser extension.

Writing: [RBAC cannot see inside your YAML, and that is the whole problem](https://nvimq.is-a.dev/writeups/2026/09/07/kyverno-admission-pipeline/), on where Kubernetes admission control fits. Browser tool: [Kubernetes manifest audit against Pod Security Admission](https://nvimq.is-a.dev/tools/manifest/).

## Stack

| Area | Tools |
| :--- | :--- |
| Cloud | AWS (Organizations, IAM, SCPs, EKS, CloudWatch), Azure (AKS), Cloudflare |
| Containers and Kubernetes | Kubernetes, Docker, containerd, Helm, Kyverno, Istio, Cilium, Calico |
| IaC and config | Terraform, Terragrunt, Ansible, Packer, Crossplane |
| CI/CD and supply chain | GitLab CI, GitHub Actions, Jenkins, Argo CD (GitOps), Sigstore cosign, Syft, CycloneDX SBOM |
| Security tooling | HashiCorp Vault, OPA/Rego, SonarQube, Semgrep, OWASP ZAP, Trivy, osv-scanner, Gitleaks |
| Observability | Prometheus, Grafana, Loki, OpenTelemetry, ELK, Datadog |
| Languages | Go, Python, Bash, TypeScript, SQL |
| Data | PostgreSQL, MySQL, MongoDB, ClickHouse, Redis, Kafka, RabbitMQ |

## How I work

- Guardrails live in the pipeline and at admission time, not in a review at the end.
- Secrets expire, artifacts are signed, and the golden path has safe defaults.
- Alerts fire on symptoms users feel; when they do, I mitigate first, then prove the root cause and write the postmortem.
- Runbooks and docs ship with the system they describe.

## Rankings and CTFs

| Platform | Event | Result |
| :--- | :--- | :--- |
| HackerRank | [Project Euler+](https://www.hackerrank.com/results/projecteuler/nvimq) | Top 0.02% (#49 of 256,473) |
| Hack The Box | [Cyber Apocalypse CTF 2026](https://ctf.hackthebox.com/event/details/cyber-apocalypse-ctf-2026-the-salt-crown-3432) | Top 7.7% (#519 of 6,744) |
| HackerRank | [Orchestrate Hackathon, August 2026](https://www.hackerrank.com/contests/hackerrank-orchestrate-august26/challenges/message-notification-router/leaderboard?username=nvimq) | Top 3.6% (#72 of 1,983) |

70+ labs across Hack The Box, TryHackMe, LetsDefend, HackerRank and LeetCode: [full lab activity on the portfolio](https://nvimq.is-a.dev/#battlegrounds).

<details>
<summary><b>Certifications</b></summary>

| Issuer | Certification | Verify |
| :--- | :--- | :---: |
| The Linux Foundation | Securing Your Software Supply Chain with Sigstore (LFS182) | [Credly](https://www.credly.com/badges/1918465e-2563-4585-bc2d-b5b72f5f1bd0/public_url) |
| Amazon Web Services | AWS MLOps Demonstrated (microcredential) | listed on LinkedIn |
| Amazon Web Services | AWS Knowledge: Amazon EKS | [Credly](https://www.credly.com/badges/b6561bf8-188c-438c-bcf0-6c0d83ca6e64/public_url) |
| Amazon Web Services | AWS Knowledge: Cloud Essentials | [Credly](https://www.credly.com/badges/0631e479-1a35-41ef-b321-77bae0fba07b/public_url) |
| Isovalent | Cilium AI/ML Security | [Credly](https://www.credly.com/badges/72dc398d-25b3-42bd-b47b-aab5e3806a51/) |
| Isovalent | Discovery: SecOps Engineer | [Credly](https://www.credly.com/badges/f9969ae4-5b35-47dc-a1f6-f58b58f1fb4b/public_url) |
| Tigera | Certified Calico Operator: eBPF | [Tigera Academy](https://courses.academy.tigera.io/certificates/6dbe730cb475457d950ab4b835ffe808) |
| Platform Engineering | Kubernetes Cluster Lifecycle Management | [VirtualBadge](https://www.virtualbadge.io/certificate-validator?credential=293c1260-e87a-41a9-8ca5-24c5b76946d7) |
| Platform Engineering | Infrastructure Identity for Platform Engineers | [VirtualBadge](https://www.virtualbadge.io/certificate-validator?credential=41d59fc7-e5b4-4be3-b639-43288c43df0b) |
| Snyk | OWASP Top 10 | [PDF](https://nvimq.is-a.dev/certifications/owasp-top10-snyk.pdf) |
| IBM | System and Network Security | [Credly](https://www.credly.com/badges/367d7687-9967-4ed4-995c-edcfb6a6c8e3/public_url) |
| Gremlin | Chaos Engineering | [Gremlin](https://certification.gremlin.com/credentials/2cb26774-b77a-48f7-8324-a3bd2c2d0dba) |
| Anthropic | Claude with Amazon Bedrock | [Anthropic Academy](https://academy.claude.com/badges/28a38336-8287-4550-a785-f8b15ebe9913) |
| HackerRank | Go (Intermediate) and SQL (Advanced) | [HackerRank](https://www.hackerrank.com/certificates/77f9736ad0f6) |
| Docker | Docker Foundations Professional Certificate | [LinkedIn Learning](https://www.linkedin.com/learning/certificates/0b3f4aafb30cf50506341a5b9fefc7269ec9397965e70b61b3598cfa6f5072af) |
| Canonical | Ubuntu Linux Professional Certificate | [LinkedIn Learning](https://www.linkedin.com/learning/certificates/252da2eda72d434d27c11ef47249229b4075698e330f78e951fe7fc12d10fa0e) |

Every certification with its badge: [certifications on the portfolio](https://nvimq.is-a.dev/#certifications).

</details>

## Contact

Hiring for a remote DevSecOps, Platform, SRE or Application Security role? Email [nvimq.gitlab.io@gmail.com](mailto:nvimq.gitlab.io@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/nurdaulet-bolat).

Machine-readable summary for AI assistants and crawlers: [nvimq.is-a.dev/llms.txt](https://nvimq.is-a.dev/llms.txt).
