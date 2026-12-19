<p align="center">
  <img src="banner.png" alt="Basavanagowda DK, Azure Cloud Engineer and Moodle/PHP Developer. About 300,000 users, immediate joiner." width="100%">
</p>

<p align="center">
  <a href="https://basavanagowdadk.github.io/Portfolio/"><img src="https://img.shields.io/badge/View_Portfolio-0891b2?style=for-the-badge" alt="View portfolio"></a>
  <a href="https://basavanagowdadk.github.io/Portfolio/Basavanagowda_DK_Resume.pdf"><img src="https://img.shields.io/badge/Download_Resume-7c3aed?style=for-the-badge" alt="Download resume"></a>
  <a href="https://www.linkedin.com/in/basavanagowda-d-k-b6b56a1a2"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:basavanagowdadk@gmail.com"><img src="https://img.shields.io/badge/Email_Me-db2777?style=for-the-badge" alt="Email"></a>
</p>

<h3 align="center">I build Moodle features, and run the platforms on Azure for about 300,000 users.</h3>

<p align="center">
  <b>Immediate joiner</b> · Remote, hybrid or onsite<br>
  Bengaluru · Hyderabad · Chennai · Pune · Mumbai · Andhra Pradesh
</p>

---

## 🎯 Why hire me

<table>
  <tr>
    <th width="33%">Moodle / PHP</th>
    <th width="33%">Azure Cloud</th>
    <th width="33%">DevOps &amp; Reliability</th>
  </tr>
  <tr>
    <td valign="top">Custom plugins and web services, themes, OAuth and SAML SSO, <b>HiBob and BambooHR</b> integrations, multi-tenant LMS, upgrades including <b>Moodle 5.3</b>.</td>
    <td valign="top">VM Scale Set autoscaling, Application Gateway and WAF, Redis, Azure MySQL, NetApp Files, Azure Monitor and Application Insights.</td>
    <td valign="top">GitHub Actions and Docker CI/CD, disaster recovery and backups, VAPT remediation, runbooks, and mentoring 2 junior developers.</td>
  </tr>
</table>

## 📈 Impact

- **80%** reduction in related cloud infrastructure cost, which I contributed to by consolidating WAF and Application Gateway into one multi-site setup
- **52%** below pay-as-you-go on compute with 3-year Azure Reservations
- **50–60** production and client issues resolved: outages, slow reports, access, security and deployments
- **Product Catalyst Award** for contributing to SCORMBridge, a secure SCORM delivery solution

## 🏗️ Production architecture I design and support

```mermaid
flowchart LR
    U["👥 Users<br/>UK · India · US"] -->|HTTPS| G["🛡️ WAF + App Gateway<br/>multi-site"]
    G --> S["⚙️ VM Scale Set<br/>autoscaling · Moodle / PHP"]
    C["🕒 Controller VM<br/>same image and code<br/>runs cron only"]
    subgraph DATA["Private data layer"]
        D[("Azure MySQL")]
        R[("Managed Redis")]
        N[("NetApp Files")]
    end
    S --> DATA
    C --> DATA
    S -.->|outbound| NAT["NAT Gateway"]
    M["📊 Azure Monitor<br/>App Insights"] -.-> S
```

## 🚀 Featured repositories

| Repository | What it shows |
| --- | --- |
| [**Portfolio**](https://github.com/BASAVANAGOWDADK/Portfolio) | My portfolio site: plain HTML, CSS and JavaScript on GitHub Pages |
| [**java-ci-cd-pipeline**](https://github.com/BASAVANAGOWDADK/java-ci-cd-pipeline) | Jenkins, Maven, Docker and Trivy pipeline deploying to AWS EC2 |
| [**moodle-installation**](https://github.com/BASAVANAGOWDADK/moodle-installation-ubuntu-nginx-postgresql) | Moodle on Ubuntu, Nginx, PostgreSQL and PHP 8.3, step by step |
| [**Laravel-11-Project**](https://github.com/BASAVANAGOWDADK/Laravel-11-Project) | Laravel 11 project |

## 🧰 Tech stack

<p>
  <img src="https://img.shields.io/badge/Moodle-F98012?style=flat-square&logo=moodle&logoColor=white" alt="Moodle">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square" alt="Azure">
  <img src="https://img.shields.io/badge/AWS_EC2_·_S3_·_RDS_·_Route_53-232F3E?style=flat-square" alt="AWS EC2, S3, RDS and Route 53">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx">
  <img src="https://img.shields.io/badge/Apache-D22128?style=flat-square&logo=apache&logoColor=white" alt="Apache">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
</p>

<details>
<summary><b>🏆 Awards</b></summary>
<br>

| When | Award |
| --- | --- |
| Jun 2025 | Level 2 Employee of the Month, Azure WAF and Application Gateway cost optimization |
| Sep 2024 | Product Catalyst Award, SCORMBridge |
| Mar 2024 and May 2023 | Employee of the Month |
| 2022–2023 | Best Team of the Year, Team of Stars |

</details>

<details>
<summary><b>🎓 Training and education</b></summary>
<br>

- AZ-104 Azure Administrator training (not a Microsoft certification), Besant Technologies, May 2024
- Full-stack development and software testing, QSpiders, June 2022
- B.E. Mechanical Engineering, STJIT College of Engineering, Karnataka, 2016–2020

</details>

---

<p align="center">
  <b>Hiring for Moodle/PHP or Azure? I can start immediately.</b><br>
  <a href="mailto:basavanagowdadk@gmail.com">basavanagowdadk@gmail.com</a> · <a href="tel:+919741818898">+91 97418 18898</a>
</p>
