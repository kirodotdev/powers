# Kiro powers repository

Collection of Kiro powers for enhanced AI agent capabilities. Each power provides specialized tools and workflows for specific development tasks.

> This repository contains a subset of available Kiro powers. Additional powers are published and hosted independently by their respective authors. For the complete registry of all published powers, visit [kiro.dev/powers](https://kiro.dev/powers).

Documentation is available at https://kiro.dev/docs/powers/

## Available powers

### arm-soc-migration
**Perform Migration between Arm SoC** - Guides migration of code from one Arm SoC to another, with architecture-aware analysis and safe migration practices. Supports common scenarios like AWS Graviton to Raspberry Pi, NXP i.MX8 to NVIDIA Jetson Orin, and more.

**MCP Servers:** arm-mcp-server (Docker)

---

### aws-agentcore
**Build an agent with Amazon Bedrock AgentCore** - Build, test, and deploy AI agents using Amazon Bedrock AgentCore with local development workflow. Amazon Bedrock AgentCore is an agentic platform for building, deploying, and operating effective agents.

**MCP Servers:** agentcore-mcp-server

---

### aws-amplify
**AWS Amplify** - Deploy and host websites and web apps on AWS with AWS Amplify Gen 3: environments, Git and pull request deploys, rollback, custom domains, logs, the firewall, and a backend with managed Postgres, sign-in and row level security. Projects on Amplify Gen 2 get Gen 2 guidance.

**MCP Servers:** None (Knowledge Base Power)

---

### aws-ops-agent
**AWS Ops Agent** - AI agent for AWS operational intelligence. Investigate incidents, optimize costs, review architecture, map topology, chat with the agent, get remediation, run automated release tests (UI and API), and trigger pre-merge code change risk analyses — all enhanced with your local workspace context.

**MCP Servers:** aws-ops-agent (remote MCP Server, supports Bearer token + SigV4 auth), aws-mcp

---

### aws-graviton-migration
**Plan and Migration to Graviton** - Analyzes source code to identify compatibilities with Graviton processors (Arm64 architecture). Generates reports with incompatibilities and provides suggestions for minimal required and recommended versions for language runtimes and dependency libraries.

**MCP Servers:** arm-mcp (Docker)

---

### aws-healthomics
**AWS HealthOmics** - Create, migrate, run, debug and optimize genomics workflows in AWS HealthOmics. Supports WDL, Nextflow, and CWL workflow languages.

**MCP Servers:** aws-healthomics

---

### aws-infrastructure-as-code
**Build AWS infrastructure with CDK and CloudFormation** - Build well-architected AWS infrastructure with CDK using latest documentation, best practices, and code samples. Validate CloudFormation templates, check resource configuration security compliance, and troubleshoot deployments.

**MCP Servers:** awslabs.aws-iac-mcp-server

---

### aws-lambda-managed-instances
**AWS Lambda Managed Instances** - Evaluate, configure, and migrate workloads to AWS Lambda Managed Instances (LMI). Run Lambda functions on EC2 instances in your account while AWS manages provisioning, patching, scaling, routing, and load balancing.

**MCP Servers:** None (Knowledge Base Power)

---

### aws-mcp
**Work with AWS** - Perform complex, multi-step AWS tasks by combining real-time access to AWS documentation, syntactically correct API calls and executions, and pre-built workflows called Agent SOPs that follow AWS best practices.

**MCP Servers:** aws-mcp

---

### aws-observability
**AWS Observability** - Comprehensive AWS observability platform combining CloudWatch Logs, Metrics, Alarms, Application Signals (APM), CloudTrail security auditing, Amazon Managed Prometheus (AMP) metric querying, and automated codebase observability gap analysis.

**MCP Servers:** awslabs.cloudwatch-mcp-server, awslabs.cloudwatch-applicationsignals-mcp-server, awslabs.cloudtrail-mcp-server, awslabs.prometheus-mcp-server, awslabs.aws-documentation-mcp-server

---

### aws-sam
**AWS SAM** - An opinionated Kiro Power to aid development with AWS Serverless Application Model (SAM). Includes MCP tooling and common usage patterns for building, testing, and deploying serverless applications.

**MCP Servers:** awslabs.aws-serverless-mcp-server, fetch

---

### aws-step-functions
**AWS Step Functions** - Build workflows with AWS Step Functions state machines using the JSONata query language. Covers Amazon States Language (ASL) structure, state types, variables, data transformation, error handling, AWS service integration, and migrating from JSONPath to JSONata.

**MCP Servers:** None (Knowledge Base Power)

---

### aws-transform
**AWS Transform** - Migrate, modernize, and upgrade codebases: .NET Framework to .NET 8/10, mainframe COBOL to Java, VMware VMs to EC2, SQL Server/Oracle/MySQL to Aurora, and Java/Python/Node.js version upgrades or AWS SDK migrations. Assess, plan, and execute code transformations from your IDE.

**MCP Servers:** aws-transform-mcp

---

### aws-transform-agent-toolkit
**AWS Transform Agent Toolkit** - Build agents to run in AWS Transform. Provides a self-service agent lifecycle from inception to development to production. Build modernization and migration agents with citation-backed AWS Transform documentation search, package agents as containers, deploy to Bedrock AgentCore, and register with AWS Transform.

**MCP Servers:** aws-transform-agent-toolkit

---

### checkout
**Checkout.com Global Payments** - Access Checkout.com's comprehensive API documentation with intelligent search and detailed operation information for payments, customers, disputes, and more.

**MCP Servers:** checkout-dx (HTTPS)

---

### cloud-architect
**Build infrastructure on AWS** - Build AWS infrastructure with CDK in Python following AWS Well-Architected framework best practices.

**MCP Servers:** awspricing, awsknowledge, awsapi, context7, fetch

---

### databricks
**Databricks** - Official Databricks agent skills for building data pipelines, jobs, dashboards, apps, ML and AI agents on the Databricks Platform, installed and updated with the Databricks CLI (`databricks aitools install --agents kiro`).

**MCP Servers:** None (Knowledge Base Power)

---

### datadog
**Datadog Observability** - Query logs, metrics, traces, RUM events, incidents, and monitors from Datadog for production debugging and performance analysis.

**MCP Servers:** datadog (HTTPS API)

---

### dynatrace
**Dynatrace Observability** - Query logs, metrics, traces, problems, and Kubernetes events from Dynatrace using DQL (Dynatrace Query Language) and Davis AI.

**MCP Servers:** dynatrace

---

### kiro-support
**Kiro Support** - File and manage AWS Support cases for Kiro issues directly from the IDE. Collects diagnostics and verifies Support API access first, with a ready-to-send admin request when permissions are missing.

**MCP Servers:** awslabs.aws-support-mcp-server, aws-mcp

---

### kling-ai
**Kling AI (Global)** - Generate 3-45s videos with Kling 4.5 Preview (480p Draft-to-1080p via `draft_to_final_video`), Kling 4.0, Kling Image 4.0, and Kling Audio 1.0, manage reusable Elements, motion control, voices, and async generation tasks via Kling AI's Global remote MCP server (`https://kling.ai/mcp/plugin`) with OAuth 2.1.

**MCP Servers:** kling-ai (HTTPS, Global)

---

### kling-ai-cn
**Kling AI (China Mainland)** - Generate 3-45s videos with 可灵 4.5 Preview (480p Draft-to-1080p via `draft_to_final_video`), Kling 4.0, Kling Image 4.0, and Kling Audio 1.0, manage reusable Elements, motion control, voices, and async generation tasks via Kling AI's China Mainland remote MCP server (`https://klingai.com/mcp/plugin`) with OAuth 2.1.

**MCP Servers:** kling-ai (HTTPS, China Mainland)

---

### localstack
**Develop AWS apps with LocalStack** - Build, test, and debug AWS applications locally and in CI/CD using LocalStack. Manage the local cloud environment, deploy infrastructure with CDK/Terraform/SAM, analyze logs, enforce IAM policies, inject chaos faults, and manage state snapshots.

**MCP Servers:** localstack

---

### migration-to-aws
**GCP to AWS Migration Advisor** - Migrate workloads from Google Cloud Platform to AWS — including AI and agentic workloads. Runs a 6-phase process: discover GCP resources, clarify requirements, design AWS architecture, estimate costs, generate migration artifacts, and collect feedback.

**MCP Servers:** awsknowledge, awspricing

---

### neon
**Build a database with Neon** - Serverless Postgres with database branching, autoscaling, and scale-to-zero - perfect for modern development workflows.

**MCP Servers:** Neon

---

### postman
**API Testing with Postman** - Automate API testing and collection management with Postman - create workspaces, collections, environments, and run tests programmatically.

**MCP Servers:** postman

---

### power-builder
**Power Builder** - Create new Kiro powers using the Agent Plugins specification, or migrate existing POWER.md-based powers to the agent-plugins standard.

**MCP Servers:** None (Knowledge Base Power)

---

### saas-builder
**SaaS Builder** - Build production-ready multi-tenant SaaS applications with serverless architecture, integrated billing, and enterprise-grade security.

**MCP Servers:** fetch, stripe, aws-knowledge-mcp-server, awslabs.dynamodb-mcp-server, awslabs.aws-serverless-mcp, playwright

---

### spark-troubleshooting-agent
**Troubleshoot Spark applications on AWS** - Troubleshoot Spark applications on AWS EMR, Glue, and SageMaker - analyze failures, identify bottlenecks, get code recommendations.

**MCP Servers:** sagemaker-unified-studio-mcp-troubleshooting, sagemaker-unified-studio-mcp-code-rec

---

### stackgen
**Aiden for InfraOps** - Build, operate, observe, and remediate cloud infrastructure with Aiden - create appstacks, manage resources, configure environments, and push IaC to Git. Supports AWS, Azure, and GCP, plus deployment runners and ServiceNow integration.

**MCP Servers:** stackgen (CLI stdio)

---

### strands
**Build an agent with Strands SDK** - Build AI agents with Strands SDK using Bedrock, Anthropic, OpenAI, Gemini, or Llama models.

**MCP Servers:** strands-agents

---

### terraform
**Deploy infrastructure with Terraform** - Build and manage Infrastructure as Code with Terraform - access registry providers, modules, policies, and HCP Terraform workflow management.

**MCP Servers:** terraform (Docker stdio)

---

### zapier
**Zapier** - Connect 9,000+ apps to your AI workflow — discover, enable, and execute Zapier actions directly from your AI assistant. Supports Agentic and Classic server modes with OAuth authentication.

**MCP Servers:** zapier (HTTPS)

---


## License

Unless otherwise specified by the license in the individual power or the repository that hosts it, Kiro users have a non-exclusive license to access, download, and otherwise use the power for their personal or business purposes.

## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.
