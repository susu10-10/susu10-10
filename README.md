
<div align="center">

# Success Chukwu

**Platform & DevSecOps Engineer · AWS and Azure**

  <a href="https://suworks.me"><img src="https://img.shields.io/badge/suworks.me-111111?style=style=flat-square&logo=astro&logoColor=white" alt="Portfolio"/></a>
  <a href="mailto:successchukwu20@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/success-chukwu-51a42188"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://www.credly.com/users/success-chukwu"><img src="https://img.shields.io/badge/Credly-FF6B00?style=style=flat-square&logo=credly&logoColor=white" alt="Credly"/></a>

</div>

## About

I build cloud platforms that teams can ship on safely. Everything is in Terraform, pipelines sign in to the cloud with OIDC instead of stored keys, policy checks run before anything reaches a cluster, and monitoring says when something breaks.

My production experience comes from contract work running Kubernetes workloads. The projects below are my own builds. Each one documents why it is built that way, what broke along the way and how I fixed it.

**Now:** [Multi-cloud Miniflux platform](https://github.com/susu10-10/miniflux-enterprise-platform), AWS first: Terraform VPC, EKS and RDS, with signed images and phase gates.

## Selected work

| Project | What it shows |
|---|---|
| **[Multi-cloud Miniflux platform](https://github.com/susu10-10/miniflux-enterprise-platform)** (in progress) | A CVE feed reader for a security team, built to one standard on AWS and Azure. 6 decision records, local phase passed (backup restored, CI fails on bad input), AWS phase underway. |
| **[Zero-trust microservices on ECS Fargate](https://github.com/susu10-10/online-boutique-aaws-pf)** | 11 services with 0 public IPs and 0 NAT gateways. All AWS traffic goes through 7 VPC endpoints, Cognito checks a JWT at the edge, and an SQS → Lambda → SNS queue replaces a blocking gRPC call. CI deploys through OIDC. |
| **[GitOps platform on Amazon EKS](https://github.com/susu10-10/online-boutique-eks-pf)** | 3 isolated Terraform states and 4 IRSA roles, one per controller. Terraform hands the cluster to Argo CD once, and Argo CD runs 17 apps from there. |
| **[GitOps platform on DigitalOcean Kubernetes](https://github.com/susu10-10/online-boutique-doks-pf)** | 17 Argo CD apps synced in dependency order, 7 Kyverno policies in audit mode, Falco and Linkerd mTLS. CI signs every image with Cosign ([app repo](https://github.com/susu10-10/online-boutique-app)). The admission check for signatures is written and switched off for now. |
| **[Kubernetes hardening: Privileged → Restricted](https://github.com/susu10-10/3tier-k8s-Hardening)** | 9 controls taken from default to hardened against NSA/CISA guidance, shown before and after, with a recorded walkthrough. |
| **[Prompt injection and LLM guardrails](https://github.com/susu10-10/ai-security-lab)** | 4 of 18 injection prompts leaked a secret from Llama 3.1 8B in each of two runs. A regex gate in CI shows why keyword filters miss paraphrased attacks. |

## Tools I use

* **Cloud and IaC:** AWS, Azure, DigitalOcean, Terraform, Ansible, GitHub Actions
* **Kubernetes:** EKS, DOKS, Argo CD, Helm, Kyverno, Falco, Linkerd, Prometheus, Grafana, Loki
* **Security and code:** Cosign, Trivy, Semgrep, TruffleHog, Entra ID, Python, Bash, HCL

## Certifications

[![AWS DevOps Pro](https://img.shields.io/badge/AWS_Certified-DevOps_Engineer_Professional-005F6B?style=style=flat-square&logo=amazonwebservices&logoColor=white)](https://www.credly.com/badges/862cad5d-7b1c-4cf1-a9ef-e230369b0f18) 
[![Azure Administrator Associate](https://img.shields.io/badge/Microsoft_Certified-Azure_Administrator_Associate-0078D4?style=style=flat-square&logo=azure&logoColor=white)](https://learn.microsoft.com/api/credentials/share/en-us/su-4514/8D7ADCD71CB4F7DA?sharingId=E01833103CBEAE47) [![CKAD](https://img.shields.io/badge/CKAD-326CE5?style=style=flat-square&logo=kubernetes&logoColor=white)](https://www.credly.com/badges/a7c524fe-d840-492e-aad2-b82317ddabf6/public_url) [![Terraform Associate](https://img.shields.io/badge/Terraform_Associate-7B42BC?style=style=flat-square&logo=terraform&logoColor=white)](https://www.credly.com/badges/35b5a2fc-d497-42a8-bb21-dbaaba952338/public_url) [![CompTIA Security+](https://img.shields.io/badge/CompTIA_Security+-CC0000?style=style=flat-square&logo=comptia&logoColor=white)](https://www.credly.com/badges/4e6ceeaf-9fed-4391-92f0-db19cdbc0d40/public_url)