<div align="center">

# Nurdaulet Bolat

**Senior DevSecOps / Platform Engineer · SRE · Application Security**

I build platforms where the secure path is also the fastest path to production.

Open to remote · full-time or B2B · Kazakhstan (UTC+5)

[Portfolio](https://nvimq.is-a.dev/) · [LinkedIn](https://www.linkedin.com/in/nurdaulet-bolat) · [Email](mailto:nvimq.gitlab.io@gmail.com)

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![HashiCorp Vault](https://img.shields.io/badge/Vault-000000?style=flat-square&logo=vault&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)

</div>

I'm Nurdaulet Bolat, a Senior DevSecOps / Platform Engineer and SRE with an application security focus and 8 years in production infrastructure. Since 2023 I have been securing a fintech platform in PCI-DSS scope on AWS: EKS clusters governed by Kyverno and Go admission webhooks, GitOps with Argo CD, and HashiCorp Vault dynamic secrets.

## What I do

- **Platform and GitOps.** Self-service CI/CD golden paths on Argo CD with Vault dynamic secrets and Entra ID SSO.
- **Kubernetes and AWS.** A multi-account landing zone with SCP guardrails and 15 EKS clusters held to a zero-privilege policy.
- **DevSecOps and AppSec.** SAST, DAST, SCA, secret scanning, SBOM and cosign signing in CI, plus secure code review and STRIDE threat models.
- **SRE and observability.** SLO-based alerting on Prometheus, Grafana and OpenTelemetry, incident command and automated rollback.
- **Infrastructure as code.** Terraform, Terragrunt, Ansible and Packer, with SOC 2 evidence collected by code instead of by hand.

## Featured work

Public reference labs that run locally with free tools. They are not client code; client work stays under NDA.

<table>
<tr><th align="left">Project</th><th align="left">What it shows</th><th align="left">Stack</th></tr>
<tr><td nowrap><a href="https://github.com/nvimq/devsecops-reference">devsecops-reference</a></td><td>Policy-as-code with tests, hardened Terraform and Kubernetes, Istio mTLS and a secure CI/CD pipeline.</td><td>OPA · Kyverno · Terraform · Istio</td></tr>
<tr><td nowrap><a href="https://github.com/nvimq/gitops-vault-golden-path">gitops-vault-golden-path</a></td><td>A golden path with short-lived database credentials and self-healing rollback by <code>git revert</code>.</td><td>Argo CD · Vault · Go · kind</td></tr>
<tr><td nowrap><a href="https://github.com/nvimq/kyverno-go-admission-lab">kyverno-go-admission-lab</a></td><td>Admission control that injects secure defaults and rejects root, privileged and untrusted pods.</td><td>Kyverno · Go · Kubernetes</td></tr>
<tr><td nowrap><a href="https://github.com/nvimq/secure-gitlab-ci-supply-chain">secure-gitlab-ci-supply-chain</a></td><td>Supply chain templates with SBOM, image signing and a policy gate with expiring waivers.</td><td>GitLab CI · Trivy · cosign · CycloneDX</td></tr>
<tr><td nowrap><a href="https://github.com/nvimq/slo-burn-rate-alerts">slo-burn-rate-alerts</a></td><td>Multi-window, multi-burn-rate SLO alerts proven with unit tests.</td><td>Prometheus · Alertmanager · promtool</td></tr>
<tr><td nowrap><a href="https://github.com/nvimq/soc2-evidence-collector">soc2-evidence-collector</a></td><td>SOC 2 evidence from AWS and GitLab in signed, tamper-evident bundles.</td><td>Python · AWS · GitLab · Ed25519</td></tr>
<tr><td nowrap><a href="https://github.com/nvimq/shipyard">shipyard</a></td><td>A deployment orchestrator with Prometheus health gates and automatic rollback.</td><td>Go · Helm · Ansible · PostgreSQL</td></tr>
<tr><td nowrap><a href="https://github.com/nvimq/platform-stack">platform-stack</a></td><td>A platform repo for mixed Kubernetes and Windows estates.</td><td>GitLab CI · VictoriaMetrics · Ansible · Terraform</td></tr>
</table>

Also public: [cloudshell](https://github.com/nvimq/cloudshell) (my writeup labs on a free Google Cloud Shell) · [leetcode-cli](https://github.com/nvimq/leetcode-cli) (LeetCode from the terminal, in Go).

## Stack

| Area | Tools |
| :--- | :--- |
| Cloud | AWS (Organizations, SCPs) · Microsoft Azure · Google Cloud (GCP) · Cloudflare |
| Containers & orchestration | Kubernetes · Amazon EKS · Azure AKS · Docker · containerd · Helm · Karpenter · kind |
| Service mesh & networking | Istio · Cilium (eBPF) · Calico · Nginx · HAProxy · iptables/nftables · TLS · DNS · TCP/IP · VPN |
| IaC & config management | Terraform · OpenTofu · Terragrunt · Ansible · Packer · Crossplane |
| GitOps & delivery | Argo CD · Flux · Backstage · blue-green and rolling deployments · automated rollback |
| CI/CD | GitLab CI · GitHub Actions · Jenkins · Git · GitLab |
| Supply chain security | Sigstore cosign · Syft · CycloneDX SBOM · SHA-pinned GitHub Actions |
| AppSec tooling (SAST/DAST/SCA/secrets) | SonarQube · Semgrep · OWASP ZAP · Trivy · osv-scanner · Gitleaks · Checkov · tfsec |
| Policy as code | Kyverno · OPA/Rego · Go admission webhooks · Pod Security Admission |
| Secrets & identity | HashiCorp Vault · AWS IAM · Microsoft Entra ID · Cloudflare Access · OAuth 2.0 · OIDC · JWT · WebAuthn (passkeys) |
| Observability & SRE | Prometheus · Grafana · Loki · OpenTelemetry · Alertmanager · VictoriaMetrics · OpenSearch · ELK Stack · Datadog · Splunk · Amazon CloudWatch |
| Data & messaging | PostgreSQL · MySQL · MongoDB · ClickHouse · Redis · Elasticsearch · Apache Kafka · Strimzi · RabbitMQ · Apache Airflow |
| Languages & frameworks | Go · Python · TypeScript · JavaScript · SQL · Rust · PHP · Kotlin · React · Node.js · FastAPI |
| OS & scripting | Linux · Bash · PowerShell · systemd · LVM · Proxmox VE · Ceph · Hyper-V |

<details>
<summary>More tools</summary>

| Area | Tools |
| :--- | :--- |
| Web & mobile | Vue.js · Fastify · Hono · Flutter · WebView · Pixi.js · HTML5/CSS3 |
| Data & AI | pandas · NumPy · SciPy · statsmodels · scikit-learn · PyTorch · Power BI · LLM APIs |
| APIs & testing | REST APIs · webhooks · S2S postbacks · Postman · Playwright · Chrome DevTools |
| Collaboration | Jira · Confluence |

</details>

## How I work

- Guardrails live in the pipeline and at admission time, not in a review at the end.
- Secrets expire, artifacts are signed, and the golden path has safe defaults.
- When an alert fires, I mitigate first, then prove the root cause and write the postmortem.
- Runbooks and docs ship with the system they describe.

## Contact

Hiring for a remote DevSecOps, Platform, SRE or AppSec role? Email [nvimq.gitlab.io@gmail.com](mailto:nvimq.gitlab.io@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/nurdaulet-bolat). I work in English (B2), Russian and Kazakh.

<details>
<summary>Certifications and competitive results</summary>

| Issuer | Certification | Verify |
| :--- | :--- | :--- |
| The Linux Foundation | Securing Your Software Supply Chain with Sigstore (LFS182) | [Credly](https://www.credly.com/badges/1918465e-2563-4585-bc2d-b5b72f5f1bd0/public_url) |
| Amazon Web Services | AWS Knowledge: Amazon EKS | [Credly](https://www.credly.com/badges/b6561bf8-188c-438c-bcf0-6c0d83ca6e64/public_url) |
| Amazon Web Services | AWS Knowledge: Cloud Essentials | [Credly](https://www.credly.com/badges/0631e479-1a35-41ef-b321-77bae0fba07b/public_url) |
| Isovalent | Cilium AI/ML Security | [Credly](https://www.credly.com/badges/72dc398d-25b3-42bd-b47b-aab5e3806a51/) |
| Isovalent | Discovery: SecOps Engineer | [Credly](https://www.credly.com/badges/f9969ae4-5b35-47dc-a1f6-f58b58f1fb4b/public_url) |
| Tigera | Certified Calico Operator: eBPF | [Tigera Academy](https://academy.tigera.io/certificates/6dbe730cb475457d950ab4b835ffe808) |
| Platform Engineering | Kubernetes Cluster Lifecycle Management | [VirtualBadge](https://www.virtualbadge.io/certificate-validator?credential=293c1260-e87a-41a9-8ca5-24c5b76946d7) |
| Platform Engineering | Infrastructure Identity for Platform Engineers | [VirtualBadge](https://www.virtualbadge.io/certificate-validator?credential=41d59fc7-e5b4-4be3-b639-43288c43df0b) |
| Snyk | OWASP Top 10 | [PDF](https://nvimq.is-a.dev/certifications/owasp-top10-snyk.pdf) |
| IBM | System and Network Security | [Credly](https://www.credly.com/badges/367d7687-9967-4ed4-995c-edcfb6a6c8e3/public_url) |
| Gremlin | Chaos Engineering | [Gremlin](https://certification.gremlin.com/credentials/2cb26774-b77a-48f7-8324-a3bd2c2d0dba) |
| Anthropic | Claude with Amazon Bedrock | [Anthropic Academy](https://academy.claude.com/badges/28a38336-8287-4550-a785-f8b15ebe9913) |
| HackerRank | Go (Intermediate) · SQL (Advanced) | [HackerRank](https://www.hackerrank.com/certificates/77f9736ad0f6) |
| Docker | Docker Foundations Professional Certificate | [LinkedIn Learning](https://www.linkedin.com/learning/certificates/0b3f4aafb30cf50506341a5b9fefc7269ec9397965e70b61b3598cfa6f5072af) |
| Canonical | Ubuntu Linux Professional Certificate | [LinkedIn Learning](https://www.linkedin.com/learning/certificates/252da2eda72d434d27c11ef47249229b4075698e330f78e951fe7fc12d10fa0e) |

| Platform | Event | Result |
| :--- | :--- | :--- |
| HackerRank | [Project Euler+](https://www.hackerrank.com/results/projecteuler/nvimq) | Top 0.02% (#49 of 256,473) |
| Hack The Box | [Cyber Apocalypse CTF 2026](https://ctf.hackthebox.com/event/details/cyber-apocalypse-ctf-2026-the-salt-crown-3432) | Top 7.7% (#519 of 6,744) |
| HackerRank | [Orchestrate Hackathon, August 2026](https://www.hackerrank.com/contests/hackerrank-orchestrate-august26/challenges/message-notification-router/leaderboard?username=nvimq) | Top 3.6% (#72 of 1,983) |

All certifications and 70+ solved labs: [nvimq.is-a.dev](https://nvimq.is-a.dev/#certifications).

</details>

<details>
<summary>Profile summary (structured, for recruiters and AI tools)</summary>

- **Person:** Nurdaulet Bolat (Нурдаулет Болат)
- **Role:** Senior DevSecOps / Platform Engineer · SRE · Application Security
- **Experience:** 8 years in production infrastructure; Senior DevSecOps Engineer on a fintech platform in PCI-DSS scope since 2023
- **Focus:** platform engineering and GitOps · Kubernetes security · CI/CD and software supply chain security · SLO-based reliability
- **Location:** Kazakhstan, remote (UTC+5)
- **Open to:** remote DevSecOps, Platform, SRE, DevOps and Application Security roles; full-time or B2B
- **Languages:** English (B2) · Russian · Kazakh
- **Contact:** [nvimq.gitlab.io@gmail.com](mailto:nvimq.gitlab.io@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nurdaulet-bolat) · [Portfolio](https://nvimq.is-a.dev/)
- **Core stack:** AWS · Kubernetes (EKS) · Terraform · Argo CD · HashiCorp Vault · Kyverno · OPA · Istio · GitLab CI · GitHub Actions · Prometheus · Grafana · Go · Python
- **Cloud:** AWS (Organizations, SCPs) · Microsoft Azure · Google Cloud (GCP) · Cloudflare
- **Containers & orchestration:** Kubernetes · Amazon EKS · Azure AKS · Docker · containerd · Helm · Karpenter · kind
- **Service mesh & networking:** Istio · Cilium (eBPF) · Calico · Nginx · HAProxy · iptables/nftables · TLS · DNS · TCP/IP · VPN
- **IaC & config management:** Terraform · OpenTofu · Terragrunt · Ansible · Packer · Crossplane
- **GitOps & delivery:** Argo CD · Flux · Backstage · blue-green and rolling deployments · automated rollback
- **CI/CD:** GitLab CI · GitHub Actions · Jenkins · Git · GitLab
- **Supply chain security:** Sigstore cosign · Syft · CycloneDX SBOM · SHA-pinned GitHub Actions
- **AppSec tooling (SAST/DAST/SCA/secrets):** SonarQube · Semgrep · OWASP ZAP · Trivy · osv-scanner · Gitleaks · Checkov · tfsec
- **Policy as code:** Kyverno · OPA/Rego · Go admission webhooks · Pod Security Admission
- **Secrets & identity:** HashiCorp Vault · AWS IAM · Microsoft Entra ID · Cloudflare Access · OAuth 2.0 · OIDC · JWT · WebAuthn (passkeys)
- **Observability & SRE:** Prometheus · Grafana · Loki · OpenTelemetry · Alertmanager · VictoriaMetrics · OpenSearch · ELK Stack · Datadog · Splunk · Amazon CloudWatch
- **Data & messaging:** PostgreSQL · MySQL · MongoDB · ClickHouse · Redis · Elasticsearch · Apache Kafka · Strimzi · RabbitMQ · Apache Airflow
- **Languages & frameworks:** Go · Python · TypeScript · JavaScript · SQL · Rust · PHP · Kotlin · React · Node.js · FastAPI
- **OS & scripting:** Linux · Bash · PowerShell · systemd · LVM · Proxmox VE · Ceph · Hyper-V
- **Web & mobile:** Vue.js · Fastify · Hono · Flutter · WebView · Pixi.js · HTML5/CSS3
- **Data & AI:** pandas · NumPy · SciPy · statsmodels · scikit-learn · PyTorch · Power BI · LLM APIs
- **APIs & testing:** REST APIs · webhooks · S2S postbacks · Postman · Playwright · Chrome DevTools
- **Collaboration:** Jira · Confluence
- **Machine-readable:** [nvimq.is-a.dev/llms.txt](https://nvimq.is-a.dev/llms.txt)

</details>
