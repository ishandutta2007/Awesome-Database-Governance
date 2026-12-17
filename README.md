<p align="center">
  <img src="assets/banner.svg" alt="Awesome Database Governance - Curated List of SaaS Platforms & Open-Source Projects" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Database-Governance/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Database-Governance"><img src="https://img.shields.io/badge/Updated-December%202026-blue?style=flat-square" alt="Last Updated" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Database Governance

> **Curated List of Top Database Governance SaaS Products & Open-Source GitHub Projects**  
> *Focused on Data Catalogs, Column-Level Data Lineage, Fine-Grained Access Control (ABAC/RBAC), Data Contracts, PII Classification & Policy Enforcement*

This repository tracks notable **enterprise SaaS platforms** and **open-source projects** for **Database Governance** and **Data Governance**. These tools centralize metadata discovery, automate end-to-end column-level data lineage, enforce attribute-based access control (ABAC) and dynamic data masking, manage schema contracts, classify sensitive PII assets, and ensure auditable data stewardship across relational, NoSQL, and cloud data warehouses.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **data governance market** is valued at approximately **$5.38 billion to $6.1 billion in 2026** (up from ~$4.75B–$5.6B in 2025) and is growing at a **16%–21% CAGR**, driven by generative AI data lineage requirements, stricter global privacy regulations, and multi-cloud adoption.

The sector is **moderately fragmented**: while entrenched enterprise leaders (Collibra, OneTrust, Informatica) and hyperscalers (Microsoft Purview, IBM) hold concentrated market share in large enterprises, the modern data stack and AI-native governance segments remain highly competitive with agile, specialized platforms.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Revenue / Valuation, descending).*

| Product | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[MongoDB Atlas Governance & Data Federation](https://mongodb.com)** | Integrated governance capabilities within MongoDB Atlas offering schema validation rules, role-based access control (RBAC), comprehensive database auditing, and federated data governance across multi-cloud clusters. | **$1.92B+ ARR** (Public: NASDAQ: MDB) | **$8/month** (Flex tier, $0.011/hr, capped at $30/mo); **$56.94/month** (M10 Dedicated, $0.08/hr) | **Free forever (M0 cluster):** 512 MB storage, shared RAM/vCPU, 100 CRUD ops/sec, 500 concurrent connections, 10 GB/7-day network transfer |
| **[Collibra](https://collibra.com)** | End-to-end enterprise data intelligence and governance cloud offering business glossaries, data lineage, privacy governance, data quality rules, and regulatory compliance workflows. | **$5.25B Valuation** (~$100M+ ARR) | **$170,000/year** (AWS Marketplace baseline subscription; ~$155,000+ first-year entry) | **No self-serve free tier or trial:** Private consultation and custom enterprise demo via sales |
| **[OneTrust Data Governance](https://onetrust.com)** | Enterprise governance and privacy platform enabling automated metadata discovery, data classification, retention scheduling, and regulatory policy enforcement across structured data repositories. | **$4.5B Valuation** (~$500M ARR) | **$10,000/year** (entry-level platform minimum, plus ~20–40% implementation fees) | **No self-serve free tier or trial:** Custom PoC via sales; standalone free cookie/opt-out tools only |
| **[Alation](https://alation.com)** | Enterprise data intelligence platform combining machine-learning-powered data cataloging, query log analysis, data stewardship workflows, and active policy enforcement for database ecosystems. | **$1.7B Valuation** (~$100M+ ARR) | **$60,000/year** (AWS Marketplace core catalog baseline; full deployments ~$150,000+/year) | **No self-serve free tier or trial:** Guided Proof of Concept (PoC) / demo available via sales |
| **[BigID](https://bigid.com)** | Data intelligence and governance platform specializing in ML-driven sensitive data discovery, automated cataloging, retention policy management, and privacy governance across databases. | **$1.0B–$1.25B Valuation** (~$100M ARR) | **$25,000–$35,000/year** (entry-level scope; enterprise rollouts $75,000–$300,000+/year) | **No self-serve free tier or trial:** Guided PoC / pilot program available via sales or AWS Marketplace |
| **[Immuta](https://immuta.com)** | Cloud data access governance platform that automates sensitive data discovery, attribute-based access control (ABAC), dynamic data masking, and real-time policy enforcement across cloud databases. | **$1.0B Valuation** (~$24M–$113M ARR) | **$96,000/year** (AWS Marketplace baseline for 960 Immuta Units) | **Free trial only:** Guided free trial / Proof of Concept (PoC) via sales or AWS Marketplace |
| **[Atlan](https://atlan.com)** | Active metadata platform and modern data catalog providing automated column-level lineage, business glossaries, PII classification, and collaborative data governance workflows across databases and BI tools. | **$750M Valuation** (~$30M–$83M ARR) | **$100,000–$120,000/year** (entry-level enterprise contracts / cloud marketplace baseline) | **Free trial only:** 14–30 day guided Proof of Concept (PoC) / trial via sales |
| **[Privacera](https://privacera.com)** | Unified data access governance platform built on Apache Ranger, extending centralized fine-grained access control, encryption, and masking across hybrid and multi-cloud data stores. | **~$23M–$38M ARR** (Late-stage private) | **$100,000/year** (AWS Marketplace Starter / base enterprise pack estimate) | **Free trial only:** PrivaceraCloud test-drive / trial available via website or AWS Marketplace |
| **[Cyral](https://cyral.com)** | Stateless database security and governance control plane delivering identity-aware access policies, fine-grained query auditing, and dynamic masking without requiring database or application changes. | **Acquired by Varonis** | **$50/identity/month** (entry-level access tier) | **Free trial only:** Time-limited free trial / PoC available via sales or partner channels |
| **[Secoda](https://secoda.co)** | AI-powered data discovery, cataloging, lineage, and documentation workspace designed to centralize database schema metadata, ownership, and governance rules for data teams. | **Acquired by Atlassian** (Dec 2025) | **$50–$250/month** (legacy self-serve benchmark; current Core/Premium/Enterprise plans are quote-based) | **No free tier:** Legacy free plan (1 editor, 1 integration) discontinued; guided demo/trial via sales |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata platform and data catalog featuring automated schema ingestion, column-level lineage, PII classification, data quality tests, and role-based governance workflows.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible metadata and data governance platform originally built at LinkedIn providing real-time metadata change events, end-to-end lineage, ownership tracking, and governance assertions.

- **[Great Expectations](https://github.com/great-expectations/great_expectations)** [![GitHub_Stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Leading open-source Python framework for data quality validation, schema assertions, and automated data documentation to enforce governance contracts across pipelines.

- **[Amundsen](https://github.com/amundsen-io/amundsen)** [![GitHub_Stars](https://img.shields.io/github/stars/amundsen-io/amundsen?style=social&color=white)](https://github.com/amundsen-io/amundsen/stargazers)  
  Open-source data discovery and metadata engine developed at Lyft for indexing database tables, surfacing popularity scores, assigning data owners, and documenting schemas.

- **[Apache Gravitino](https://github.com/apache/gravitino)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/gravitino?style=social&color=white)](https://github.com/apache/gravitino/stargazers)  
  High-performance, geo-distributed, and federated metadata lake managing relational, lakehouse, and messaging metadata in one unified governance plane.

- **[OpenLineage](https://github.com/OpenLineage/OpenLineage)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenLineage/OpenLineage?style=social&color=white)](https://github.com/OpenLineage/OpenLineage/stargazers)  
  Open standard for metadata and data lineage collection, enabling standardized tracking of datasets, jobs, and runs across databases and orchestrators.

- **[Soda Core](https://github.com/sodadata/soda-core)** [![GitHub_Stars](https://img.shields.io/github/stars/sodadata/soda-core?style=social&color=white)](https://github.com/sodadata/soda-core/stargazers)  
  Open-source data quality and contract testing CLI/SDK using SodaCL (Soda Checks Language) to validate freshness, schema, and integrity across SQL databases.

- **[Marquez](https://github.com/MarquezProject/marquez)** [![GitHub_Stars](https://img.shields.io/github/stars/MarquezProject/marquez?style=social&color=white)](https://github.com/MarquezProject/marquez/stargazers)  
  Open-source metadata server and reference implementation of OpenLineage for collecting, aggregating, and visualizing ecosystem-wide data lineage.

- **[Apache Atlas](https://github.com/apache/atlas)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/atlas?style=social&color=white)](https://github.com/apache/atlas/stargazers)  
  Scalable metadata management and governance framework enabling organizations to build catalogs of data assets, classify sensitive fields, track lineage, and enforce lifecycle policies.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Comprehensive open-source security and governance framework for managing centralized fine-grained access policies, dynamic column masking, row-level filtering, and audit logging.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Governance&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Governance&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Database Governance**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your data engineering and governance community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
