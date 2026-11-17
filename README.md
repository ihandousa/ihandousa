<p align="center"><img src="assets/banner.webp" width="100%" alt="DevSecOps Engineer: secure, automated delivery pipelines for Saudi government platforms"></p>

<h1 align="center">Islam Handousa</h1>

<p align="center"><b>DevSecOps Engineer</b> · Microsoft Certified: DevOps Engineer Expert · Riyadh, Saudi Arabia<br>
<i>I build delivery pipelines where security is a gate, not an afterthought.</i></p>

<p align="center">
  <a href="https://www.linkedin.com/in/ihandousa/"><img src="https://img.shields.io/badge/LinkedIn-ihandousa-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:ihandousa@outlook.com"><img src="https://img.shields.io/badge/Email-ihandousa%40outlook.com-5EC8F2?style=for-the-badge" alt="Email"></a>
  <a href="https://gitlab.com/ihandousa"><img src="https://img.shields.io/badge/GitLab-ihandousa-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" alt="GitLab"></a>
  <a href="https://www.credly.com/users/islam-handousa"><img src="https://img.shields.io/badge/Credly-Verified_badges-FF6B00?style=for-the-badge" alt="Credly"></a>
</p>

---

DevSecOps Engineer with **9+ years in software engineering** and **3+ years securing CI/CD pipelines and Kubernetes platforms for Saudi government entities**.

- **Kafaat Digital Transformation (KDX)** · DevSecOps Engineer. Until the contract closed in October 2026, I ran Azure DevOps delivery for the General Authority of Civil Aviation (GACA): Azure Repos with branch policies, Azure Pipelines and release approvals, so nothing reached production without a reviewed pull request, pipeline security gates and an approved release. That delivery process achieved CMMI certification.
- **Axelerated Solutions** · NGINX Engineer (contract) for a Saudi government entity: NGINX Ingress Controller and NGINX Instance Manager across 6 Kubernetes clusters.

A developer background in .NET Core and Next.js means vulnerabilities get fixed in code, not just reported.

## My lab on GitLab: [k8s-local-lab](https://gitlab.com/k8s-local-lab)

A kubeadm Kubernetes cluster on local VMs, run entirely through GitLab CI and Argo CD. Nothing is installed or changed by hand: every change is a commit.

| Project | What it shows |
| --- | --- |
| [lab-platform](https://gitlab.com/k8s-local-lab/lab-platform) | Argo CD app-of-apps for 15 platform components in sync waves: MetalLB, cert-manager, Sealed Secrets, NGINX Ingress Controller, Kyverno, Prometheus and Grafana, Loki and Alloy, Falco, Velero |
| [testapp](https://gitlab.com/k8s-local-lab/testapp) | GitLab CI DevSecOps pipeline: Gitleaks, Semgrep and Trivy gates; build once; keyless Cosign signing, SBOM and SLSA provenance; dev, staging and prod promotion through GitOps |
| [testapp-gitops](https://gitlab.com/k8s-local-lab/testapp-gitops) | Kustomize overlays per environment, hardened Deployment, sealed pull secrets, digest bumps written only by CI |

## What I do

- **Shift-left security** · SAST, DAST, SCA and container image scanning as mandatory gates in GitLab CI/CD and Azure DevOps.
- **Reusable, restricted pipeline templates** · teams consume shared pipelines without seeing or altering the security logic.
- **NGINX and Kubernetes hardening** · against real audit findings: TLS, security headers, least-privilege RBAC, policy as code, runtime security.
- **GitOps change control** · every production change, from application fixes to NGINX routes, ships as a reviewed pull request deployed by pipeline.

## Impact

| Result | How |
| --- | --- |
| **95% less production downtime** at GACA | Every change moved to reviewed pull requests in Azure Repos and pipeline-driven, zero-downtime deployments |
| **~15 minutes** to onboard a new application's pipeline | Restricted, reusable Azure Pipelines templates with security gates built in |
| **6 of 6 audit findings closed**, zero downtime | NGINX hardening across 6 clusters: outdated version, clear-text HTTP, TLS 1.0/1.1, weak CSP, missing HSTS, version disclosure |

## Tech stack

**CI/CD & GitOps**<br>
<img src="https://img.shields.io/badge/GitLab_CI%2FCD-FC6D26?style=flat-square&logo=gitlab&logoColor=white" alt="GitLab CI/CD">
<img src="https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square" alt="Azure DevOps">
<img src="https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="Argo CD">
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white" alt="Jenkins">

**Application & supply-chain security**<br>
<img src="https://img.shields.io/badge/SAST_%C2%B7_DAST_%C2%B7_SCA-1F6FEB?style=flat-square" alt="SAST DAST SCA">
<img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square" alt="SonarQube">
<img src="https://img.shields.io/badge/Trivy-1904DA?style=flat-square" alt="Trivy">
<img src="https://img.shields.io/badge/OWASP_ZAP-00549E?style=flat-square" alt="OWASP ZAP">
<img src="https://img.shields.io/badge/Kyverno-FF6F00?style=flat-square" alt="Kyverno">
<img src="https://img.shields.io/badge/Falco-00AEC7?style=flat-square" alt="Falco">
<img src="https://img.shields.io/badge/HashiCorp_Vault-FFEC6E?style=flat-square&logo=vault&logoColor=black" alt="HashiCorp Vault">

**Containers & traffic**<br>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/OpenShift-EE0000?style=flat-square&logo=redhatopenshift&logoColor=white" alt="OpenShift">
<img src="https://img.shields.io/badge/NGINX_Plus-009639?style=flat-square&logo=nginx&logoColor=white" alt="NGINX Plus">
<img src="https://img.shields.io/badge/NGINX_Ingress_Controller-009639?style=flat-square&logo=nginx&logoColor=white" alt="NGINX Ingress Controller">
<img src="https://img.shields.io/badge/NGINX_Instance_Manager-009639?style=flat-square&logo=nginx&logoColor=white" alt="NGINX Instance Manager">

**Cloud, IaC & observability**<br>
<img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square" alt="Microsoft Azure">
<img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Google Cloud">
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform">
<img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white" alt="Ansible">
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus">
<img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana">

**Identity, platforms & code**<br>
<img src="https://img.shields.io/badge/SAML2_%C2%B7_ADFS_SSO-1F6FEB?style=flat-square" alt="SAML2 ADFS SSO">
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/Windows_Server_%C2%B7_IIS-0078D6?style=flat-square" alt="Windows Server IIS">
<img src="https://img.shields.io/badge/.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET Core">
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square" alt="SQL Server">

## Selected work

- **NGINX Ingress hardening for a Saudi government entity** · Axelerated Solutions, 2026<br>
  NGINX Ingress Controller and NGINX Instance Manager across 6 Kubernetes clusters. Fixed vulnerable ConfigMap configuration, closed all six audit findings, upgraded to NGINX Plus R37 LTS with zero downtime, migrated the controller to a DaemonSet and fixed a hostPort rollout deadlock. Everything shipped through GitLab merge requests and Azure DevOps pipelines.
- **GACA delivery platform** · KDX, 2025 to 2026<br>
  CI/CD for 9 applications on Azure DevOps (Repos with branch policies, Pipelines and release approvals), restricted pipeline templates, an NGINX reverse proxy that serves 5 apps under gaca.gov.sa subpaths, and SAML2 single sign-on via ADFS. The delivery process achieved CMMI certification.
- **DevSecOps reference platform** · personal lab, 2026<br>
  A 16-VM production-style design: F5 BIG-IP at the edge, NGINX App Protect WAF in the DMZ, Palo Alto internal firewall, GitLab Ultimate CI/CD with Harbor, Argo CD and signed-image enforcement through Kyverno, HashiCorp Vault, Microsoft Entra ID SSO, and a 3-node kubeadm cluster with Falco, Prometheus, Grafana, Loki and Velero.
- **SNAP, Saudi National Air Navigation Plan** · GACA Vision 2030, 2023 to 2025<br>
  Full-stack and DevOps on GACA's airspace-modernization portal: .NET Core and Next.js on Azure, SQL Server, NGINX load balancing.
- **Yalla Shipping** · freelance, 2023<br>
  Self-hosted GitLab and a private Docker registry, CI/CD with SonarQube quality gates, Kubernetes behind NGINX, Grafana monitoring.

## Certifications

<table>
  <tr>
    <td align="center" width="165">
      <a href="https://learn.microsoft.com/api/credentials/share/en-us/IslamHandousa/69FEB1FA65238E58?sharingId=E3436C612FCBE8C6" title="Microsoft Certified: DevOps Engineer Expert">
        <img src="https://learn.microsoft.com/en-us/media/learn/certification/badges/microsoft-certified-expert-badge.svg" height="110" alt="AZ-400 DevOps Engineer Expert"><br>
        <b>AZ-400</b><br>
        <sub>DevOps Engineer Expert</sub>
      </a>
    </td>
    <td align="center" width="165">
      <a href="https://learn.microsoft.com/api/credentials/share/en-us/IslamHandousa/5771314EE934CDDD?sharingId=E3436C612FCBE8C6" title="Microsoft Certified: Azure Administrator Associate">
        <img src="https://learn.microsoft.com/en-us/media/learn/certification/badges/microsoft-certified-associate-badge.svg" height="110" alt="AZ-104 Azure Administrator Associate"><br>
        <b>AZ-104</b><br>
        <sub>Azure Administrator Associate</sub>
      </a>
    </td>
    <td align="center" width="165">
      <a href="https://www.credly.com/badges/a2c8e15d-fd36-405e-9549-5db7dcf8e388" title="GitLab Solutions Architect Core Verified Associate">
        <img src="https://images.credly.com/images/5b846e16-a9ba-4bc6-b9c0-86beeee8d2ce/image.png" height="110" alt="GitLab Solutions Architect"><br>
        <b>GitLab Solutions Architect</b><br>
        <sub>Core Verified Associate</sub>
      </a>
    </td>
    <td align="center" width="165">
      <a href="https://www.credly.com/badges/ba935f70-4ca1-4119-a930-18e339f533cd" title="AWS Partner: DevOps Essentials">
        <img src="https://images.credly.com/images/c5a5506c-0b33-4fcc-9d6e-c81eac6a2a6a/blob" height="110" alt="AWS Partner: DevOps Essentials"><br>
        <b>AWS Partner</b><br>
        <sub>DevOps Essentials</sub>
      </a>
    </td>
    <td align="center" width="165">
      <a href="https://www.credly.com/badges/4f350826-61d0-4e65-b04b-e2e3250d4958" title="AWS Partner: Technical Accredited">
        <img src="https://images.credly.com/images/8f006312-3154-45bf-a845-4a043641e83c/blob" height="110" alt="AWS Partner: Technical Accredited"><br>
        <b>AWS Partner</b><br>
        <sub>Technical Accredited</sub>
      </a>
    </td>
  </tr>
</table>

**In progress:** Red Hat Certified OpenShift Administrator (EX280).

**Also:** DevSecOps Diploma, IT Gate Academy · Registered Engineer, Saudi Council of Engineers

**Education:** Bachelor's degree in Computer Science, Misr Higher Institute for Commerce and Computers (MET), Mansoura, Egypt, 2017

## Contact

- Email · [ihandousa@outlook.com](mailto:ihandousa@outlook.com)
- LinkedIn · [linkedin.com/in/ihandousa](https://www.linkedin.com/in/ihandousa/)
- Credly · [credly.com/users/islam-handousa](https://www.credly.com/users/islam-handousa)
