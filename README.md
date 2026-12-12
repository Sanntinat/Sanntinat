<a href="https://santiago-natalichio.vercel.app">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="banner/github-dark.png">
    <img alt="Santiago Natalichio Bestosini, software developer: backend and cloud. Drawing of HIDRAGIS flood-aware evacuation routing. Links to the portfolio." src="banner/github-light.png" width="100%">
  </picture>
</a>

I'm a software developer focused on backend and cloud work. I already hold the Systems Analyst degree from UTN (2025) and I'm finishing Information Systems Engineering there, graduating in December 2026. I write services in Python, Go and Ruby on Rails, I write the tests alongside the feature, and lately I deploy to AWS with Terraform. I'm looking for a junior developer or analyst role.

Buenos Aires, Argentina · Spanish (native) · English (B2, Cambridge First Certificate)

[![Portfolio](https://img.shields.io/badge/Portfolio-santiago--natalichio.vercel.app-15181A?style=flat-square&logo=vercel&logoColor=white)](https://santiago-natalichio.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-santiago--natalichio--bestosini-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/santiago-natalichio-bestosini/)
[![Email](https://img.shields.io/badge/Email-santiagonatalichio03%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:santiagonatalichio03@gmail.com)

## Right now

- Software engineering intern at GIDAS, UTN La Plata's research lab, working on HIDRAGIS, a flood early-warning system for La Plata.
- OneStock, my final-year capstone: inventory, orders and shipping for online stores.
- Cisco Networking Academy's Junior Cybersecurity Analyst path. SOC Assistant, below, is where I put it into practice.
- Side projects to learn the things I hadn't used at work yet: Go, AWS, LLMs and SQL Server.

## Projects

### [SOC Assistant](https://d36hetk75vxhib.cloudfront.net) · log analyzer for security analysts
<sub>Personal project · [live demo](https://d36hetk75vxhib.cloudfront.net) · the code is in a private repository</sub>

`Go` `AWS Lambda` `API Gateway` `DynamoDB` `S3` `CloudFront` `Terraform` `Amazon Bedrock` `RAG` `React 19` `MITRE ATT&CK`

- You paste an SSH, MikroTik, nginx or CloudTrail log, or all of them mixed, and it returns the attacks in it, each tied to its MITRE ATT&CK technique and to the exact lines that gave it away. When the same attacker shows up in more than one log, the alerts become one incident with a timeline.
- It runs serverless on AWS: Go on Lambda behind API Gateway, history in DynamoDB, uploads in S3 and a React front end served by CloudFront. All of it is Terraform, deployed from GitHub Actions through OIDC with least-privilege roles and no long-lived keys.
- It has to stay free, so cost is capped at USD 5 a month: AWS Budgets warns at 80% and attaches a deny-all policy to the app's roles at 100%.
- I measure detection against 34 labeled logs (80% precision, 90% recall) in CI, and the README lists the cases it still misses.
- A RAG assistant on Amazon Bedrock (Titan embeddings, S3 Vectors and Nova) explains each alert and cites the MITRE and NIST pages it used.
- The page is built to teach: every suspicious line comes with why it's suspicious, and there's a bank of classic attack examples for each log type.

### [tdf-share](https://github.com/Sanntinat/tdf-share) · self-hosted encrypted file sharing
<sub>Open source · Apache-2.0</sub>

`Go` `OpenTDF` `Keycloak` `OpenID Connect` `Ollama` `React` `Docker` `Terraform` `Postman` `GitHub Actions`

- Every file carries its own access policy: it's encrypted with OpenTDF, and Keycloak groups decide who can open it. The whole stack starts with a single `docker compose up`.
- A classifier reads each document and sets its sensitivity with rules (Luhn for card numbers, CUIT, CBU) plus an optional LLM through Ollama, an OpenAI-compatible API or Anthropic. The LLM can raise the level but never lower it.
- Terraform for AWS (Graviton EC2) and Oracle Cloud, and GitHub Actions workflows to deploy, move the site from one cloud to the other and run encrypted backups to S3. Postman tests run with Newman in CI and after each deploy.

### [turnos-qa](https://github.com/Sanntinat/turnos-qa) · appointment booking API and its test suite
<sub>Personal project · MIT</sub>

`C#` `.NET 10` `SQL Server 2022` `T-SQL` `tSQLt` `Postman` `Newman` `k6` `xUnit` `Testcontainers` `GitHub Actions`

- A small API for a medical office where the tests are the point. The booking rules (no double booking, slot grids per professional, office hours, two hours' notice to cancel) live in SQL Server stored procedures.
- Each layer checks something the others can't: tSQLt unit tests for the stored procedures, a Postman collection with 110 assertions run by Newman, and integration tests against a real SQL Server started by Testcontainers.
- One integration test has 20 patients book the same slot at the same moment, and exactly one has to win. A k6 load test runs in CI with thresholds on latency and on data integrity.

### HIDRAGIS · GIS flood early-warning system
<sub>Private repository · GIDAS research lab · team of 3</sub>

`Python` `FastAPI` `PostgreSQL` `PostGIS` `pgRouting` `GeoServer` `Leaflet` `pytest` `Playwright` `Docker`

- Evacuation routes on foot run on the OpenStreetMap street graph with pgRouting. A street segment with more than 0.3 m of water drops out of the route as the flood model updates, and comes back only below 0.2 m, so a published route doesn't keep switching.
- I turned elevation models into watersheds and HAND flood-susceptibility zones with pysheds and rasterio. Each run stores a sha256 of its input rasters, so a run with the same inputs is reused instead of recomputed.
- I wrote the cartography API in FastAPI and published the map layers as OGC WMS/WFS services with GeoServer, plus an open-data portal that versions each layer. I also built the residents' view in Leaflet: risk map, route to the nearest shelter, alerts and photo reports.
- So far: 26 user stories in 15 reviewed pull requests, and 680+ automated tests (unit, integration, system and E2E) that GitHub Actions runs on every PR.

### [OneStock](https://github.com/proyectoFinalFRLP) · inventory, orders and shipping platform
<sub>Final-year capstone · team of 4 · [API](https://github.com/proyectoFinalFRLP/proyecto-api) · [Web](https://github.com/proyectoFinalFRLP/proyecto-web)</sub>

`Ruby on Rails 8` `PostgreSQL` `React 19` `TypeScript` `MUI` `TanStack Query` `RSpec`

- I built the orders and shipments side of a multi-tenant platform that syncs stock with Shopify, Tiendanube and Mercado Libre, from the Rails API to the React and TypeScript screens.
- OCA and Andreani don't send tracking webhooks, so background jobs poll them for status. I also built quoting and dispatch for orders entered by hand.
- 430+ RSpec examples, CI with RuboCop, Brakeman and bundler-audit, and 55+ reviews of teammates' pull requests.

### [Sistema Inmune](https://github.com/Sanntinat/goys-tp4-integrador) · a network that heals and defends itself
<sub>Network Operations and Security course · team of 4 · built for UTN's Networking Fair</sub>

`MikroTik RouterOS` `GNS3` `BGP` `OSPF` `VRRP` `Prometheus` `Grafana` `Ansible` `Docker`

- A 7-router enterprise network that recovers by itself when a link, a router or an ISP goes down (VRRP, OSPF and eBGP to two providers), with a Grafana dashboard and alerts.
- My part was the defense on the edge router. It spots a port scan and blocks the attacker between 0.08 and 2.72 s after the scan starts, and BGP, OSPF and monitoring keep running during the block.
- In the [base network](https://github.com/LauAubert/goys-failover-grupo11) I was in charge of the edge: eBGP to both ISPs, MD5 authentication on BGP and the firewall.

### Smaller projects

- [EventHub](https://github.com/maxi-lab/eventhub): a Django ticketing app for the Software Quality Engineering course. I set up continuous deployment to Render, gated on CI (lint plus unit, integration and E2E tests), and built refund requests and favorites with Playwright tests.
- CECQ dental scheduling: appointments and patient records for a dental clinic in Quilmes (Django REST Framework, React, PostgreSQL). I did the Google sign-in and role-based access.
- [La Plata metered parking map](https://github.com/BaltaMolteni/DAM-TPFINAL): a React Native (Expo) app that shows which streets have paid parking, where you left the car and where the paid zone ends.
- [Portfolio](https://santiago-natalichio.vercel.app) ([code](https://github.com/Sanntinat/portfolio)): a static site in Spanish and English with Next.js 16, React 19, TypeScript and Tailwind CSS, deployed on Vercel. It has a terminal you can type commands into.

## Tech

Languages &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

Backend &nbsp;
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Rails](https://img.shields.io/badge/Rails-D30001?style=flat-square&logo=rubyonrails&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)

Cloud &nbsp;
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?style=flat-square&logo=oracle&logoColor=white)

Security and AI &nbsp;
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-B4331F?style=flat-square)
![OpenTDF](https://img.shields.io/badge/OpenTDF-1A1A1A?style=flat-square)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-01A88D?style=flat-square&logo=amazonwebservices&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)

Frontend &nbsp;
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-007FFF?style=flat-square&logo=mui&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)

Data and GIS &nbsp;
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-336791?style=flat-square&logo=postgresql&logoColor=white)
![GeoServer](https://img.shields.io/badge/GeoServer-2D7BB6?style=flat-square)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white)

Testing and DevOps &nbsp;
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![RSpec](https://img.shields.io/badge/RSpec-CC342D?style=flat-square&logo=ruby&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

Networking &nbsp;
![MikroTik](https://img.shields.io/badge/MikroTik_RouterOS-293239?style=flat-square&logo=mikrotik&logoColor=white)
![GNS3](https://img.shields.io/badge/GNS3-1A1A1A?style=flat-square)
