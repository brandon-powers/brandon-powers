I'm a senior software engineer focused on **data platforms, streaming, and AI infrastructure**. I work on Kafka, Flink, Iceberg, Trino, Kubernetes, AWS, and more. I'm interested in open source, data infrastructure, and distributed systems.

### What I work on

At Skillsoft I was the tech lead for company-wide Kafka on Percipio (~200M records/day, 100+ topics, FedRAMP / GDPR / SOC 2): migrated ZooKeeper-on-EC2 clusters to Strimzi on EKS, redesigned disaster recovery and backups (5-minute RPO), and led the Kafka archiver that lands data on S3, queryable in Athena. I also helped build Percipio's 26+ TB Iceberg lakehouse (Dagster, dbt, Trino) and an engineering-metrics platform (Flink SQL into Iceberg, Metabase with MCP).

Before that, at Klaviyo I worked on application security and backend systems, including SAML 2.0 SSO and MySQL. At Teikametrics I built ads and bidding data pipelines (Scala/Java, RabbitMQ, Snowflake), and at ListenFirst I built Redshift models and a Ruby platform that ingested social ad data.

### Open source

- **[lensesio/stream-reactor](https://github.com/lensesio/stream-reactor)** ([PR #1028](https://github.com/lensesio/stream-reactor/pull/1028), released in [6.1.0](https://github.com/lensesio/stream-reactor/releases/tag/6.1.0)) — added GZIP compression for JSON output in the S3, GCS, and Azure Kafka Connect sinks, built for the first iteration of the archiver above.
- **[datreeio/CRDs-catalog](https://github.com/datreeio/CRDs-catalog)** ([PR #227](https://github.com/datreeio/CRDs-catalog/pull/227)) — fixed the Strimzi KafkaConnector schema so connector manifests pass validation.

I also added Skillsoft to these public lists:

- [Apache Kafka — Powered By](https://kafka.apache.org/powered-by/)
- [Strimzi — Used By](https://strimzi.io/#strimzi-users) and [ADOPTERS.md](https://github.com/strimzi/strimzi-kafka-operator/blob/main/ADOPTERS.md) (Kafka Connect on Kubernetes for backup and DR)
- [Crossplane ADOPTERS.md](https://github.com/crossplane/crossplane/blob/main/ADOPTERS.md) (AWS infrastructure for Kafka services on Percipio)
- [stream-reactor ADOPTERS.md](https://github.com/lensesio/stream-reactor/blob/master/ADOPTERS.md) (S3 connectors for backup and DR)

### Connect

[LinkedIn](https://www.linkedin.com/in/bkpowers/) · [X](https://x.com/bk_powers)
