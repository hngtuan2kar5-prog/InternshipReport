---
title: "Cloud Mastery"
date: 2026-11-14
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

## Event Overview

- **Event:** Cloud Mastery
- **Date:** 14 November 2026
- **Role:** Attendee
- **Format:** Technical sharing session on Cloud and AI
- **Venue:** Floor 26, Bitexco Financial Tower, District 1, Ho Chi Minh City
- **Topic:** Moving AI from prototype to production and Amazon Bedrock AgentCore

The session focused on the requirements for moving an AI application from experimentation into a production environment.

## Key Topics

### From prototype to production

A production AI application requires more than a working model. It also needs security, reliable data, scalability, monitoring, resilience and cost controls.

### Four operational concerns on AWS

- **Security:** IAM, KMS and input/output controls help protect data and limit permissions.
- **Scalability:** Lambda and load-balancing services help handle changing demand.
- **Reliability:** Health checks, retries, failover and alerts help detect and handle failures.
- **Cost:** Appropriate resource sizing, model usage controls and caching can improve efficiency.

### Amazon Bedrock AgentCore

The session introduced components for building and operating agents:

- **Runtime:** A managed execution environment for agents.
- **Identity:** Manages identity and access boundaries.
- **Gateway:** Connects agents to tools, APIs and MCP servers.
- **Memory:** Maintains context and useful information across interactions.
- **Observability:** Tracks model calls, tool calls and agent performance.

A demonstration of an order-lookup agent helped illustrate how a model, tools and business rules can work together in a workflow.

## Key Takeaways

- A working model does not automatically make an application production-ready.
- Agents need restricted permissions and controlled tool access.
- Logs and monitoring help evaluate behavior and detect issues.
- Cost should be considered alongside security, reliability and scalability.

## Connection to CPAWS

These topics relate to my CPAWS responsibilities, including reviewing IAM and Cognito permissions, controlling API access, monitoring chatbot activity and considering the cost of Bedrock, Lambda and other AWS services. The session gave me another perspective for assessing the operational readiness of an AI application.

## Personal Reflection

Cloud Mastery helped me connect AWS concepts with the requirements of operating a complete AI product. Product quality depends not only on model responses but also on how the system manages identity, tools, data, monitoring and resources.

## Event Photo

![Cloud Mastery](/images/4-Event/cloud-mastery-01.jpg)
