# 🛡️ Enterprise Jenkins CI/CD & DevSecOps Pipelines

![Jenkins](https://img.shields.io/badge/Jenkins-2.528-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-SAST-4C9BD4?style=for-the-badge&logo=sonarqube&logoColor=white)
![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-DAST-005EA2?style=for-the-badge&logo=owasp&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-Notifications-4A154B?style=for-the-badge&logo=slack&logoColor=white)
![Java](https://img.shields.io/badge/Java-Spring_Boot-ED8B00?style=for-the-badge&logo=java&logoColor=white)

Production-grade, automated CI/CD and DevSecOps pipelines implemented using **Jenkins Declarative Pipelines** to enforce code quality, automated bug analysis, and dynamic application security testing (DAST) across Java Spring Boot microservices.

---


## 📂 Project Directory Overview

| Directory / File | Description |
| :--- | :--- |
| **`01-Java-SAST-Bug-Analysis/`** | **Java SAST & Quality Gate (SCRUM-225)** |
| ├── `Jenkinsfile` | Declarative Pipeline with SonarQube analysis & multi-channel alerts |
| ├── `README.md` | Step-by-step project documentation & pipeline explanation |
| └── `screenshots/` | Proof of work: Jenkins Stage View, SonarQube Bugs, Slack & Email |
| **`02-Java-DAST-Security-Scan/`** | **Dynamic Security Testing - OWASP ZAP (SCRUM-227)** |
| ├── `Jenkinsfile` | DAST pipeline generating `zap-report.html` security artifact |
| ├── `README.md` | Step-by-step DAST scan guide & remediation workflow |
| └── `screenshots/` | Proof of work: ZAP HTML report, Slack alerts & Email card |

---

---

## 🚀 Key Highlights & Capabilities

1. **Shift-Left Security (SAST):** Automated static code analysis and bug tracking using SonarQube integrated with strict Quality Gate policies.
2. **Dynamic Security Testing (DAST):** Automated vulnerability scanning using OWASP ZAP to intercept runtime vulnerabilities before staging.
3. **Multi-Channel Automated Notifications:** Instant feedback loops with custom formatted Slack alerts and executive HTML email cards dispatched on both build success and failure.
4. **Resilient Pipeline Architecture:** Implements build discarders, dynamic SCM checkouts, and clean workspace post-actions.

---
**Author:** [Palak Upadhyay](https://github.com/Palak-devop) • DevOps & Cloud Engineer
