---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### WEEK 8 OBJECTIVES:

- Participate in the data-design presentation and review storage and access requirements.
- Follow the price-ingestion pipeline work aligned with the data design on 5 November.
- Study EventBridge, Lambda, S3, DynamoDB, and CDK as supplementary learning topics.

### WEEK 8 TASKS:

| **Day** | **Tasks** | **Start date** | **End date** | **References** |
|:---:|---|:---:|:---:|---|
| **2** | Attend the data-design presentation and discussion. Review data ownership, storage locations, and access requirements from the security perspective.<br><br>**Supplementary learning:** Study AWS CDK concepts: apps, stacks, constructs, and the synth/deploy workflow. | 02/11/2026 | 02/11/2026 | [Team meeting notes (02/11/2026); CPAWS data design](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| **3** | Review the S3 data layout and distinguish raw, cleaned, and serving data paths. Note the access boundaries required by each processing component.<br><br>**Supplementary learning:** Review ECS, ALB, and API Gateway deployment patterns in serverless/container architectures. | 03/11/2026 | 03/11/2026 | [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| **4** | Study EventBridge scheduling and Lambda execution permissions. Review how scheduled jobs invoke ingestion functions and access required resources.<br><br>**Supplementary learning:** Study Nested Stacks and decomposition of infrastructure into manageable components. | 04/11/2026 | 04/11/2026 | [Amazon EventBridge documentation; Lambda permissions](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html | https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| **5** | Participate in the team work session to build the price-collection pipeline according to the data design. Follow the ingestion-to-storage flow and related access requirements.<br><br>**Supplementary learning:** Review the three-tier architecture: presentation, application, and data layers; consider network and permission boundaries. | 05/11/2026 | 05/11/2026 | [Team meeting notes (05/11/2026); CPAWS repository](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| **6** | Review the pipeline notes and list operational checks for ingestion, storage permissions, and failure visibility. Study CDK fundamentals as supplementary IaC learning.<br><br>**Supplementary learning:** Summarize CDK/IaC notes and relate infrastructure-as-code practices to CPAWS. | 06/11/2026 | 06/11/2026 | [AWS Lambda; AWS CDK documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html | https://docs.aws.amazon.com/cdk/v2/guide/home.html) |

### WEEK 8 ACHIEVEMENTS:

1. Followed the 2 November data-design milestone and the 5 November price-ingestion pipeline work session.
2. Reviewed S3 organization, EventBridge scheduling, Lambda permissions, and pipeline security/operational checks.

