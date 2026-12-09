I'm a Senior Software / Data Engineer working on **data platforms, backend & AI infrastructure**.

Most recently at Skillsoft, I owned company-wide Kafka for Percipio (\~200M records/day, 100+ topics; FedRAMP / GDPR / SOC 2) and led its move from ZooKeeper to Strimzi/KRaft on EKS. I architected Kafka Archiver v2 & the DR redesign behind it (\~$120K/yr saved, 5-minute RPO), co-architected and built the >26 TB Iceberg lakehouse (Dagster, dbt, Athena), led a 2-engineer team that built an internal engineering metrics platform, and contributed to rolling out the Elasticsearch MCP & agentgateway for governed AI agent data access.

Before that: application security at Klaviyo (SAML 2.0 SSO, MySQL), Scala/Java data pipelines at Teikametrics, and Redshift & Ruby ingestion at ListenFirst.

### Open source

- **[lensesio/stream-reactor](https://github.com/lensesio/stream-reactor)** ([PR #1028](https://github.com/lensesio/stream-reactor/pull/1028), released in [6.1.0](https://github.com/lensesio/stream-reactor/releases/tag/6.1.0)): added GZIP compression for JSON output in the S3, GCS & Azure Kafka Connect sinks, built for the first iteration of the archiver above.
- **[datreeio/CRDs-catalog](https://github.com/datreeio/CRDs-catalog)** ([PR #227](https://github.com/datreeio/CRDs-catalog/pull/227)): fixed the Strimzi KafkaConnector schema so connector manifests pass validation.

I also added Skillsoft to these public lists:

- [Apache Kafka Powered By](https://kafka.apache.org/powered-by/)
- [Strimzi Used By](https://strimzi.io/#strimzi-users) and [ADOPTERS.md](https://github.com/strimzi/strimzi-kafka-operator/blob/main/ADOPTERS.md) (Kafka Connect on Kubernetes for backup and DR)
- [Crossplane ADOPTERS.md](https://github.com/crossplane/crossplane/blob/main/ADOPTERS.md) (AWS infrastructure for Kafka services on Percipio)
- [stream-reactor ADOPTERS.md](https://github.com/lensesio/stream-reactor/blob/master/ADOPTERS.md) (S3 connectors for backup and DR)

### Connect

[LinkedIn](https://www.linkedin.com/in/bkpowers/) · [X](https://x.com/bk_powers)