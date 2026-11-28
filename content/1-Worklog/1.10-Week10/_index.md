---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### WEEK 10 OBJECTIVES:

- Participate in finalizing evaluation results and preparing grader accounts on 16 November.
- Prepare AWS Pricing Calculator estimates for 30-user and 500-user scenarios in Singapore.
- Implement the Cognito self-sign-up change under ADR-0014 and test it; continue PR/IAM reviews.

### WEEK 10 TASKS:

| **Day** | **Tasks** | **Start date** | **End date** | **References** |
|:---:|---|:---:|:---:|---|
| **2** | Attend the session to finalize evaluation results and prepare grader accounts. Review identity and access requirements for evaluation and demonstration.<br><br>**Supplementary learning:** Study AWS SAM and the template structure for serverless applications. | 16/11/2026 | 16/11/2026 | [Team meeting notes (16/11/2026); CPAWS evaluation materials](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| **3** | Build the AWS Pricing Calculator Scenario A estimate for 30 users in ap-southeast-1. Review service assumptions and usage inputs for the cost estimate.<br><br>**Supplementary learning:** Review serverless API development: Lambda handlers, API Gateway, IAM roles, and environment variables. | 17/11/2026 | 17/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| **4** | Build/review Scenario B for 500 users, compare assumptions with Scenario A, and prepare the public estimate link and console evidence requested for the workshop.<br><br>**Supplementary learning:** Study SageMaker at a high level: training jobs, model artifacts, endpoints, and cost. | 18/11/2026 | 18/11/2026 | [AWS Pricing Calculator; team cost-estimation notes](https://calculator.aws/) |
| **5** | Implement the Cognito self-sign-up change associated with ADR-0014 in the development branch. Run the focused infrastructure-authentication test and review the result before proposing deployment.<br><br>**Supplementary learning:** Review Cognito identity management: User Pools, app clients, hosted UI, and email verification. | 19/11/2026 | 19/11/2026 | [CPAWS repository; ADR-0014; pytest auth test](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| **6** | Review the Cognito change status, pull-request review requirements, and deployment conditions. Record that production rollout depends on approval and the agreed release process.<br><br>**Supplementary learning:** Summarize serverless/ML/identity topics, prioritizing knowledge relevant to CPAWS responsibilities. | 20/11/2026 | 20/11/2026 | [CPAWS repository; ADR-0014; IAM governance notes](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |

### WEEK 10 ACHIEVEMENTS:

1. Participated in finalizing evaluation results and preparing grader accounts on 16 November.
2. Prepared AWS Pricing Calculator scenarios for 30 and 500 users in Singapore.
3. Implemented the Cognito self-sign-up change under ADR-0014 and ran the focused infrastructure-authentication test; branch testing was not represented as a production deployment.

