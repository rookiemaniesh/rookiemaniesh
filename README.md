<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" alt="Manish Kumar, DevOps and backend engineer" width="100%">
</picture>

<br><br>

<a href="https://www.linkedin.com/in/manieshkumar/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a> <a href="https://x.com/manish93047"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a> <a href="https://leetcode.com/u/rookiemaniesh/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"></a>

</div>

I build backend systems and the cloud infrastructure they run on. I'm a software engineer intern at **Anugat AI**, where I work on multi-tenant backends, Terraform-managed AWS and deployment pipelines. I also study Mathematics and Computing at **BIT Mesra**.

Outside work I contribute to cloud native open source, which is also how I'm going deeper into Kubernetes.

## Open source

**10 merged pull requests** in CNCF projects, across CI, Go, Helm and docs.

| Project | What I changed | Status |
|:--|:--|:--|
| **[Meshery](https://github.com/meshery/meshery)** | `mesheryctl` preflight check exits non-zero when prerequisites are missing ([#25527](https://github.com/meshery/meshery/pull/25527))<br>`system stop --reset` resets the config even when Meshery isn't running ([#25794](https://github.com/meshery/meshery/pull/25794))<br>Helm chart Ingress defaults to `networking.k8s.io/v1` ([#25525](https://github.com/meshery/meshery/pull/25525))<br>End-to-end test targets fail when the tests fail ([#25795](https://github.com/meshery/meshery/pull/25795)) | [9&nbsp;merged](https://github.com/meshery/meshery/pulls?q=is%3Apr+author%3Arookiemaniesh+is%3Amerged) |
| **[cert&#8209;manager](https://github.com/cert-manager/website)** | Replaced an image that could no longer be pulled in the ACME tutorials ([#2421](https://github.com/cert-manager/website/pull/2421)) | 1&nbsp;merged |
| **[Argo&nbsp;CD](https://github.com/argoproj/argo-cd)** | Upload test results to Codecov even when tests fail ([#31701](https://github.com/argoproj/argo-cd/pull/31701)) | In&nbsp;review |

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/rookiemaniesh/andaaz-se"><img src="https://raw.githubusercontent.com/rookiemaniesh/andaaz-se/main/docs/images/cook.png" alt="Andaaz Se cook mode" width="100%"></a>

### [Andaaz Se](https://github.com/rookiemaniesh/andaaz-se)

Turns a grandmother's Hindi cooking video into a recipe a beginner can follow. Each amount and step links back to its moment in the video, and unclear amounts stay marked as unclear.

- Serverless pipeline on Step Functions, Lambda, Transcribe and Bedrock
- AWS CDK, with keyless deploys from GitHub Actions
- Built with [Yash-Thio](https://github.com/Yash-Thio) for AWS × WeMakeDevs Winter Hacks 2026

**[Try the demo](https://d2g5549458r830.cloudfront.net/demo)** · [Code](https://github.com/rookiemaniesh/andaaz-se)

`Python` `AWS CDK` `Bedrock` `Step Functions`

</td>
<td width="50%" valign="top">

<a href="https://github.com/rookiemaniesh/smartfit-commerce"><img src="./assets/smartfit.svg" alt="SmartFit Commerce architecture" width="100%"></a>

### [SmartFit Commerce](https://github.com/rookiemaniesh/smartfit-commerce)

An e-commerce backend where shoppers upload a photo and see themselves wearing the garment before they buy. Most of the work went into payments and failure handling.

- Idempotent checkout and Razorpay webhooks, with a transactional outbox
- Queue-based AI try-on worker behind a circuit breaker
- Prometheus metrics, a Grafana dashboard and logs traceable across services

**[Read the design](https://github.com/rookiemaniesh/smartfit-commerce#why-its-architected-this-way)** · [Code](https://github.com/rookiemaniesh/smartfit-commerce)

`TypeScript` `FastAPI` `PostgreSQL` `Redis`

</td>
</tr>
</table>

**Also built:** [Tally](https://github.com/rookiemaniesh/tally), an offline habit tracker for Android · [CollabDraw](https://github.com/rookiemaniesh/CollabDraw), a collaborative whiteboard · [sophos-autologin](https://github.com/rookiemaniesh/sophos-autologin), automatic captive portal login for Windows

## Tools I work with

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=aws,terraform,docker,githubactions,linux,prometheus,grafana,ts,nodejs,nestjs,python,fastapi,postgres,redis,nextjs,react&perline=8&theme=dark">
  <img src="https://skillicons.dev/icons?i=aws,terraform,docker,githubactions,linux,prometheus,grafana,ts,nodejs,nestjs,python,fastapi,postgres,redis,nextjs,react&perline=8&theme=light" alt="AWS, Terraform, Docker, GitHub Actions, Linux, Prometheus, Grafana, TypeScript, Node.js, NestJS, Python, FastAPI, PostgreSQL, Redis, Next.js, React">
</picture>
