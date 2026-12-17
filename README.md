# Awesome-Database-Governance

## Top Database Governance Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Data Catalogs, Column-Level Lineage, Fine-Grained Access Control, Data Contracts & Policy Enforcement*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Governance**. These tools centralize metadata discovery, automate end-to-end data lineage, enforce attribute-based access control (ABAC) and dynamic data masking, manage schema contracts, classify sensitive PII assets, and ensure auditable data stewardship across relational, NoSQL, and cloud data warehouses.



**Examples** include MongoDB Atlas Governance, Atlan, Alation, Collibra, Immuta, Cyral, Secoda, Privacera, BigID, and OneTrust (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, metadata cataloging, automated lineage extraction, policy-as-code access governance, and data quality enforcement — ideal for data engineers, DBAs, data stewards, and platform architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[MongoDB Atlas Governance & Data Federation](https://mongodb.com)** | Integrated governance capabilities within MongoDB Atlas offering schema validation rules, role-based access control (RBAC), comprehensive database auditing, and federated data governance across multi-cloud clusters. | **$8/month** (Flex tier, $0.011/hr, capped at $30/mo); **$56.94/month** (M10 Dedicated, $0.08/hr) | **Free forever (M0 cluster):** 512 MB storage, shared RAM/vCPU, 100 CRUD ops/sec, 500 concurrent connections, 10 GB/7-day network transfer |
| **[Atlan](https://atlan.com)** | Active metadata platform and modern data catalog providing automated column-level lineage, business glossaries, PII classification, and collaborative data governance workflows across databases and BI tools. | **$100,000–$120,000/year** (entry-level enterprise contracts / cloud marketplace baseline) | **Free trial only:** 14–30 day guided Proof of Concept (PoC) / trial via sales |
| **[Alation](https://alation.com)** | Enterprise data intelligence platform combining machine-learning-powered data cataloging, query log analysis, data stewardship workflows, and active policy enforcement for database ecosystems. | **$60,000/year** (AWS Marketplace core catalog baseline; full deployments ~$150,000+/year) | **No self-serve free tier or trial:** Guided Proof of Concept (PoC) / demo available via sales |
| **[Collibra](https://collibra.com)** | End-to-end enterprise data intelligence and governance cloud offering business glossaries, data lineage, privacy governance, data quality rules, and regulatory compliance workflows. | **$170,000/year** (AWS Marketplace baseline subscription; ~$155,000+ first-year entry) | **No self-serve free tier or trial:** Private consultation and custom enterprise demo via sales |
| **[Immuta](https://immuta.com)** | Cloud data access governance platform that automates sensitive data discovery, attribute-based access control (ABAC), dynamic data masking, and real-time policy enforcement across cloud databases. | **$96,000/year** (AWS Marketplace baseline for 960 Immuta Units) | **Free trial only:** Guided free trial / Proof of Concept (PoC) via sales or AWS Marketplace |
| **[Cyral](https://cyral.com)** | Stateless database security and governance control plane delivering identity-aware access policies, fine-grained query auditing, and dynamic masking without requiring database or application changes. | **$50/identity/month** (entry-level access tier) | **Free trial only:** Time-limited free trial / PoC available via sales or partner channels |
| **[Secoda](https://secoda.co)** | AI-powered data discovery, cataloging, lineage, and documentation workspace designed to centralize database schema metadata, ownership, and governance rules for data teams. | **$50–$250/month** (legacy self-serve benchmark; current Core/Premium/Enterprise plans are quote-based) | **No free tier:** Legacy free plan (1 editor, 1 integration) discontinued; guided demo/trial via sales |
| **[Privacera](https://privacera.com)** | Unified data access governance platform built on Apache Ranger, extending centralized fine-grained access control, encryption, and masking across hybrid and multi-cloud data stores. | **$100,000/year** (AWS Marketplace Starter / base enterprise pack estimate) | **Free trial only:** PrivaceraCloud test-drive / trial available via website or AWS Marketplace |
| **[BigID](https://bigid.com)** | Data intelligence and governance platform specializing in ML-driven sensitive data discovery, automated cataloging, retention policy management, and privacy governance across databases. | **$25,000–$35,000/year** (entry-level scope; enterprise rollouts $75,000–$300,000+/year) | **No self-serve free tier or trial:** Guided PoC / pilot program available via sales or AWS Marketplace |
| **[OneTrust Data Governance](https://onetrust.com)** | Enterprise governance and privacy platform enabling automated metadata discovery, data classification, retention scheduling, and regulatory policy enforcement across structured data repositories. | **$10,000/year** (entry-level platform minimum, plus ~20–40% implementation fees) | **No self-serve free tier or trial:** Custom PoC via sales; standalone free cookie/opt-out tools only |



## Open-Source GitHub Projects



- **[OpenMetadata](https://github.com)**  

  Unified open-source metadata platform and data catalog featuring automated schema ingestion, column-level lineage, PII classification, data quality tests, and role-based governance workflows.



- **[DataHub](https://github.com)**  

  Extensible metadata and data governance platform originally built at LinkedIn providing real-time metadata change events, end-to-end lineage, ownership tracking, and governance assertions.



- **[Apache Ranger](https://github.com)**  

  Comprehensive open-source security and governance framework for managing centralized fine-grained access policies, dynamic column masking, row-level filtering, and audit logging.



- **[Apache Atlas](https://github.com)**  

  Scalable metadata management and governance framework enabling organizations to build catalogs of data assets, classify sensitive fields, track lineage, and enforce lifecycle policies.



- **[Amundsen](https://github.com)**  

  Open-source data discovery and metadata engine developed at Lyft for indexing database tables, surfacing popularity scores, assigning data owners, and documenting schemas.



- **[Marquez](https://github.com)**  

  Open-source metadata service and reference implementation for OpenLineage, enabling teams to collect, aggregate, and visualize dataset lineage across databases and pipelines.



- **[OpenLineage](https://github.com)**  

  Open standard and framework for metadata and lineage collection, allowing databases, orchestrators, and query engines to emit standardized provenance events.



- **[Open Policy Agent (OPA)](https://github.com)**  

  CNCF declarative policy engine used to enforce fine-grained authorization, query filtering, and governance rules across database proxies and data access layers.



- **[Unity Catalog (Open Source)](https://github.com)**  

  Open-source, multi-modal catalog for data and AI governance offering unified access control, auditing, lineage, and metadata management across tables, files, and models.



- **[Apache Polaris (Incubating)](https://github.com)**  

  Open-source, vendor-neutral catalog for Apache Iceberg implementing open REST catalog standards for multi-engine governance, RBAC, and credential vending.



- **[Project Nessie](https://github.com)**  

  Open-source transactional catalog for data lakes and analytical databases bringing Git-like branching, tagging, and version-controlled governance to table schemas.



- **[Great Expectations](https://github.com)**  

  Open-source data quality and governance framework allowing teams to codify data expectations, validate schema contracts, and generate auditable data documentation.



- **[Soda Core](https://github.com)**  

  Open-source CLI tool and Python library for defining and running data quality, freshness, and governance checks directly against SQL databases and warehouses.



- **[dbt (Data Build Tool)](https://github.com)**  

  Open-source analytics engineering framework supporting enforced model contracts, column-level descriptions, metadata tags, and automated DAG lineage documentation.



- **[PostgreSQL Anonymizer (`postgresql_anonymizer`)](https://github.com)**  

  Open-source PostgreSQL extension implementing declarative masking rules (`SECURITY LABEL`) to anonymize PII columns dynamically or during exports for governance compliance.



- **[pgAudit](https://github.com)**  

  Production-grade PostgreSQL extension providing granular session and object-level SQL audit logging for strict database governance and forensic accountability.



- **[Cerbos](https://github.com)**  

  Open-source, decoupled authorization and access governance engine enabling stateless, context-aware attribute-based access control (ABAC) policies for database queries.



- **[SpiceDB](https://github.com)**  

  Open-source, Google Zanzibar-inspired permissions database for modeling and evaluating fine-grained, relationship-based access control (ReBAC) across enterprise data assets.



- **[Data Contract CLI](https://github.com)**  

  Open-source command-line tool for linting, testing, and enforcing YAML-based data contracts between database producers and downstream consumers.



- **[Metacat (Netflix)](https://github.com)**  

  Open-source federated metadata service built by Netflix providing unified schema exploration, business metadata, and change notifications across heterogeneous data stores.



### Additional Strong Open-Source Options



- **[Magda](https://github.com)** — Federated, open-source data catalog system with customizable crawlers, schema indexing, and governance metadata enrichment.

- **[CKAN](https://github.com)** — World-leading open-source data management system and portal for publishing, cataloging, and governing structured datasets.

- **[Gravitino (Apache Gravitino)](https://github.com)** — High-performance, geo-distributed federated metadata lake managing relational, lakehouse, and messaging metadata in one place.

- **[Elementary Data](https://github.com)** — Open-source data observability and governance package for dbt tracking schema changes, anomalies, and lineage health.

- **[SQLFluff](https://github.com)** — Open-source SQL linter and formatter used in CI/CD pipelines to enforce organizational SQL coding and schema governance standards.
