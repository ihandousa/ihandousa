<p align="center"><img src="assets/Banner_v2.webp" width="100%" alt="DevSecOps Engineer: secure, automated delivery pipelines"></p>

<h1 align="center">Islam Handousa</h1>

<p align="center"><b>DevSecOps / Platform Engineer</b> · Microsoft Certified: DevOps Engineer Expert · Riyadh, Saudi Arabia · Open to relocation<br>
<i>I build CI/CD pipelines and Kubernetes platforms with the security checks built in.</i></p>

<p align="center">
  <a href="https://www.linkedin.com/in/ihandousa/"><img src="https://img.shields.io/badge/LinkedIn-ihandousa-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:ihandousa@outlook.com"><img src="https://img.shields.io/badge/Email-ihandousa%40outlook.com-5EC8F2?style=for-the-badge" alt="Email"></a>
  <a href="https://gitlab.com/ihandousa"><img src="https://img.shields.io/badge/GitLab-ihandousa-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" alt="GitLab"></a>
  <a href="https://www.credly.com/users/ihandousa"><img src="https://img.shields.io/badge/Credly-Verified_badges-FF6B00?style=for-the-badge" alt="Credly"></a>
</p>

---

DevSecOps and platform engineer with over nine years in software development and three years running CI/CD pipelines and Kubernetes platforms in government environments. I started out as a .NET and Next.js developer, which helps when a scan finding has to be fixed in the application itself.

- **Kafaat Digital Transformation (KDX)**, DevSecOps Engineer, 2025 to present. From July 2025 to October 2026 I ran Azure DevOps delivery for the General Authority of Civil Aviation (GACA): branch policies, YAML pipelines with security scanning, and release approvals before anything reached production. That delivery process achieved CMMI certification. Since November 2026 I have been working on KDX's private-sector client projects.
- **NGINX Engineer (contract)**, 2026. F5 NGINX implementation for a government entity: NGINX Ingress Controller and NGINX Instance Manager across 6 Kubernetes clusters.

## My lab on GitLab: [k8s-local-lab](https://gitlab.com/k8s-local-lab)

A kubeadm Kubernetes cluster on local VMs, run entirely through GitLab CI and Argo CD. Nothing is installed or changed by hand: every change is a commit.

| Project | What it shows |
| --- | --- |
| [lab-platform](https://gitlab.com/k8s-local-lab/lab-platform) | Argo CD app-of-apps for 15 platform components in sync waves: MetalLB, cert-manager, Sealed Secrets, NGINX Ingress Controller, Kyverno, Prometheus and Grafana, Loki and Alloy, Falco, Velero |
| [testapp](https://gitlab.com/k8s-local-lab/testapp) | GitLab CI DevSecOps pipeline: Gitleaks, Semgrep and Trivy gates; build once; keyless Cosign signing, SBOM and SLSA provenance; dev, staging and prod promotion through GitOps |
| [testapp-gitops](https://gitlab.com/k8s-local-lab/testapp-gitops) | Kustomize overlays per environment, hardened Deployment, sealed pull secrets, digest bumps written only by CI |

## What I do

- SAST, DAST, SCA and image scanning as blocking steps in Azure DevOps and GitLab CI/CD pipelines.
- Shared pipeline templates where application teams can't skip or edit the security stages.
- NGINX and Kubernetes hardening: TLS, security headers, RBAC, policy as code with Kyverno, runtime detection with Falco.
- Production changes, including NGINX routing, shipped through reviewed pull requests and automated deployment.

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
<img src="https://img.shields.io/badge/NGINX_Plus-009639?style=flat-square&logo=nginx&logoColor=white" alt="NGINX Plus">
<img src="https://img.shields.io/badge/NGINX_Ingress_Controller-009639?style=flat-square&logo=nginx&logoColor=white" alt="NGINX Ingress Controller">
<img src="https://img.shields.io/badge/NGINX_Instance_Manager-009639?style=flat-square&logo=nginx&logoColor=white" alt="NGINX Instance Manager">

**Cloud & observability**<br>
<img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square" alt="Microsoft Azure">
<img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Google Cloud">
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

**Lab use**<br>
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform">
<img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white" alt="Ansible">

## Selected work

- **NGINX hardening for a government entity** (contract, 2026)<br>
  NGINX Ingress Controller and NGINX Instance Manager across 6 Kubernetes clusters. Fixed the findings from a security audit (outdated versions, plain HTTP, TLS 1.0 and 1.1, a weak CSP, missing HSTS, version disclosure), upgraded to NGINX Plus R37 LTS without downtime, and moved the controller to a DaemonSet after fixing a rollout that stalled on hostPort conflicts.
- **GACA delivery platform** (KDX, 2025 to 2026)<br>
  CI/CD for 9 applications on Azure DevOps with branch policies, shared pipeline templates and release approvals; an NGINX reverse proxy that serves 5 apps from the main gaca.gov.sa domain; SAML2 single sign-on through ADFS. The delivery process achieved CMMI certification.
- **SNAP, GACA's national air navigation planning portal** (Jeraisy Group, 2023 to 2025)<br>
  DevOps and full-stack development: .NET Core and Next.js on Azure, SQL Server, NGINX load balancing.
- **Yalla Shipping** (freelance, 2023)<br>
  Self-hosted GitLab and a private container registry, CI/CD with SonarQube quality gates, Kubernetes behind NGINX, Grafana monitoring.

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
    </tr>
</table>

**In progress:** Red Hat Certified OpenShift Administrator (EX280).

**Also:** DevSecOps Diploma, IT Gate Academy (2025) · Registered Engineer, Saudi Council of Engineers

**Education:** Bachelor's degree in Computer Science, Misr Higher Institute for Commerce and Computers (MET), Mansoura, Egypt, 2017

## Contact

- Email · [ihandousa@outlook.com](mailto:ihandousa@outlook.com)
- LinkedIn · [linkedin.com/in/ihandousa](https://www.linkedin.com/in/ihandousa/)
- Credly · [credly.com/users/ihandousa](https://www.credly.com/users/ihandousa)
