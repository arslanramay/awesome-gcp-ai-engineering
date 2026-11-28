# Awesome GCP AI Engineering

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg)](LICENSE)

Open-source repositories for building, deploying and running AI agents and LLM apps on Google Cloud: Agent Development Kit (ADK), A2A, Gemini and Vertex AI, MCP servers, Cloud Run, GKE, Terraform and data pipelines.

Google publishes a lot of sample code, and it's spread across several GitHub organisations. This list pulls the useful repositories into one place and says when each is the right pick. Every entry is a public repository. Licences come from GitHub, and "see repository" means GitHub couldn't classify the licence file, so read it before you adopt the project. Also check each repo's last update before you depend on it; Google repositories get renamed, merged and archived often.

## Contents

- [Which Google Cloud tool do I need?](#which-google-cloud-tool-do-i-need)
- [A note on product names](#a-note-on-product-names)
- [AI agents on Google Cloud: ADK and A2A](#ai-agents-on-google-cloud-adk-and-a2a)
- [Gemini and Vertex AI](#gemini-and-vertex-ai)
- [MCP and tools](#mcp-and-tools)
- [Cloud Run and GKE for AI](#cloud-run-and-gke-for-ai)
- [Infrastructure as code](#infrastructure-as-code)
- [Data and ML](#data-and-ml)
- [Observability and security](#observability-and-security)
- [FAQ](#faq)
- [Contributing](#contributing)
- [Related lists](#related-lists)
- [Related repositories](#related-repositories)

## Which Google Cloud tool do I need?

| You want to | Look at |
|---|---|
| Write an agent in Python, TypeScript, Go or Java | [Agent Development Kit](#ai-agents-on-google-cloud-adk-and-a2a), starting with [adk-python](https://github.com/google/adk-python). |
| Copy a working agent and change it | [ADK recipes](https://github.com/google/adk-recipes). |
| Scaffold and deploy an agent with a CLI | [Agents CLI](https://github.com/google/agents-cli). |
| Make agents from different teams talk to each other | The [A2A protocol](https://github.com/a2aproject/A2A) and its [Python SDK](https://github.com/a2aproject/a2a-python). |
| Call Gemini from your own backend | [Google Gen AI Python SDK](https://github.com/googleapis/python-genai) and the [Gemini cookbook](https://github.com/google-gemini/cookbook). |
| Learn the Google Cloud side of generative AI | [Generative AI on Google Cloud](https://github.com/GoogleCloudPlatform/generative-ai). |
| Give an agent safe access to your database | [MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox). |
| Host a container without running a cluster | [Cloud Run samples](https://github.com/GoogleCloudPlatform/cloud-run-samples). |
| Serve models on GPUs or TPUs with Kubernetes | [Accelerated Platforms](https://github.com/GoogleCloudPlatform/accelerated-platforms). |
| Describe all of it as code | [Cloud Foundation Fabric](https://github.com/GoogleCloudPlatform/cloud-foundation-fabric) or the [Terraform provider](https://github.com/hashicorp/terraform-provider-google). |

## A note on product names

Google has renamed several AI products recently, so older tutorials and newer repositories often use different words for the same thing. These are the names the READMEs below use today.

| Repository | Name its README uses | Older name you may still see |
|---|---|---|
| [Generative AI on Google Cloud](https://github.com/GoogleCloudPlatform/generative-ai) | Agent Platform; also Agent Search | Vertex AI; Enterprise Search on Generative AI App Builder (the README says Agent Search was formerly this) |
| [Vertex AI samples](https://github.com/GoogleCloudPlatform/vertex-ai-samples) | Vertex AI | Still Vertex AI here. Its README points generative AI notebooks to the repository above. |
| [Agents CLI](https://github.com/google/agents-cli) | Agent Runtime (`-d agent_runtime`) and Gemini Enterprise | Agent Engine (`-d agent_engine`) |
| [ADK recipes](https://github.com/google/adk-recipes) | Gemini Enterprise Agent Platform (Agent Engine) | The repository was `adk-samples` |
| [MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox) | MCP Toolbox for Databases | Gen AI Toolbox for Databases, repository `genai-toolbox` |

The old Agent Starter Pack repository is archived. Its README says it was replaced by Agents CLI.

## AI agents on Google Cloud: ADK and A2A

- [ADK for Python](https://github.com/google/adk-python) — Google's code-first framework for building, evaluating and deploying agents, and the one with the most activity. Apache-2.0.
- [ADK for Java](https://github.com/google/adk-java) — The same toolkit if your backend is on the JVM. Apache-2.0.
- [ADK for Go](https://github.com/google/adk-go) — The Go version, for teams that already ship Go services. Apache-2.0.
- [ADK for TypeScript](https://github.com/google/adk-js) — The Node.js and TypeScript version, so a React-and-Node team can stay in one language. Apache-2.0.
- [ADK recipes](https://github.com/google/adk-recipes) — Small runnable agents to fork, from core patterns to deployable vertical agents. This is the repository once called adk-samples. Apache-2.0.
- [Agents CLI](https://github.com/google/agents-cli) — A command line and set of skills for creating, evaluating and deploying agents on Google Cloud, including from a coding assistant. It replaces Agent Starter Pack. Apache-2.0.
- [A2A protocol](https://github.com/a2aproject/A2A) — The specification for Agent2Agent, an open way for separate agent applications to talk to each other. Apache-2.0.
- [A2A Python SDK](https://github.com/a2aproject/a2a-python) — The official Python library for serving and calling A2A agents. Apache-2.0.
- [A2A samples](https://github.com/a2aproject/a2a-samples) — Example agents that use the protocol, handy for seeing a client and server working together. Apache-2.0.

## Gemini and Vertex AI

- [Google Gen AI Python SDK](https://github.com/googleapis/python-genai) — The Python client for Google's generative models, and what a FastAPI service would import. Apache-2.0.
- [Google Gen AI JavaScript SDK](https://github.com/googleapis/js-genai) — The TypeScript and JavaScript client for Gemini and Vertex AI, for Node.js backends. Apache-2.0.
- [Gemini cookbook](https://github.com/google-gemini/cookbook) — Examples and guides for the Gemini API, a good place to look up how a single feature is called. Apache-2.0.
- [Generative AI on Google Cloud](https://github.com/GoogleCloudPlatform/generative-ai) — Notebooks, sample apps and code for Gemini on Google Cloud. Pick it when you want the cloud-hosted route rather than the plain API. Apache-2.0.
- [Vertex AI samples](https://github.com/GoogleCloudPlatform/vertex-ai-samples) — Notebooks and samples for training, managing and serving models on Vertex AI. Apache-2.0.
- [LangChain Google](https://github.com/langchain-ai/langchain-google) — LangChain interfaces for Gemini and Vertex AI, if your app is already built on LangChain. MIT.

## MCP and tools

- [MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox) — An open-source MCP server that connects agents to your databases, either with prebuilt tools or ones you define. Apache-2.0.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) — An open-source terminal agent powered by Gemini. Apache-2.0.
- [Google MCP servers](https://github.com/google/mcp) — Google's list of official MCP servers, with guidance on deploying your own to Google Cloud. Apache-2.0.
- [gcloud MCP server](https://github.com/googleapis/gcloud-mcp) — Lets an assistant drive Google Cloud through the gcloud CLI in plain language. Apache-2.0.
- [GKE MCP server](https://github.com/GoogleCloudPlatform/gke-mcp) — Gives MCP-compatible agents access to Google Kubernetes Engine, and installs as a Gemini CLI extension. Apache-2.0.
- [Cloud Run MCP server](https://github.com/GoogleCloudPlatform/cloud-run-mcp) — An MCP server that deploys applications to Cloud Run, so an assistant can ship what it wrote. Apache-2.0.

## Cloud Run and GKE for AI

- [Cloud Run samples](https://github.com/GoogleCloudPlatform/cloud-run-samples) — The sample apps behind the Cloud Run docs, in several languages. Use them as a baseline for a containerised API. Apache-2.0.
- [GKE samples](https://github.com/GoogleCloudPlatform/kubernetes-engine-samples) — Sample applications from the Google Kubernetes Engine tutorials. Apache-2.0.
- [Accelerated Platforms](https://github.com/GoogleCloudPlatform/accelerated-platforms) — Reference architectures for GPU and TPU workloads on GKE, including an inference reference architecture written in Terraform. Apache-2.0.
- [vLLM](https://github.com/vllm-project/vllm) — A fast inference and serving engine for LLMs, for when you host an open model yourself rather than calling Gemini. Apache-2.0.

## Infrastructure as code

- [Cloud Foundation Fabric](https://github.com/GoogleCloudPlatform/cloud-foundation-fabric) — Modular Terraform samples and landing zones for Google Cloud. Apache-2.0.
- [Config Connector](https://github.com/GoogleCloudPlatform/k8s-config-connector) — A Kubernetes add-on that manages Google Cloud resources from YAML, for teams that already live in kubectl. Apache-2.0.
- [Terraform provider for Google Cloud](https://github.com/hashicorp/terraform-provider-google) — The provider underneath every Terraform setup on Google Cloud. MPL-2.0.
- [Terraform module for GKE](https://github.com/terraform-google-modules/terraform-google-kubernetes-engine) — Configures opinionated GKE clusters, a sensible start before you add GPU node pools. Apache-2.0.

## Data and ML

- [Google Cloud Python client libraries](https://github.com/googleapis/google-cloud-python) — The Python libraries for Google Cloud services, now home to the BigQuery client that used to have its own repository. Apache-2.0.
- [Dataflow templates](https://github.com/GoogleCloudPlatform/DataflowTemplates) — Google-provided Dataflow templates for common data movement jobs. Apache-2.0.
- [Kubeflow Pipelines](https://github.com/kubeflow/pipelines) — Machine learning pipelines on Kubernetes with Kubeflow. Apache-2.0.
- [AI/ML recipes](https://github.com/GoogleCloudPlatform/ai-ml-recipes) — Notebooks that combine BigQuery, Vertex AI and Dataproc with Gemini, covering text, image and forecasting work. Apache-2.0.

## Observability and security

- [OpenTelemetry exporters for Python](https://github.com/GoogleCloudPlatform/opentelemetry-operations-python) — Send traces and metrics from a Python service to Google Cloud Trace and Monitoring. Apache-2.0.
- [OpenTelemetry exporters for JavaScript](https://github.com/GoogleCloudPlatform/opentelemetry-operations-js) — The same exporters for Node.js. Apache-2.0.

## FAQ

### What is Google's Agent Development Kit (ADK)?

Google's code-first framework for building, evaluating and deploying agents. There are versions for [Python](https://github.com/google/adk-python), [Java](https://github.com/google/adk-java), [Go](https://github.com/google/adk-go) and [TypeScript](https://github.com/google/adk-js), and [ADK recipes](https://github.com/google/adk-recipes) has small runnable agents to fork.

### How do I deploy an ADK agent on Google Cloud?

[Agents CLI](https://github.com/google/agents-cli) is a command line and set of skills for creating, evaluating and deploying agents on Google Cloud. If you would rather ship the agent as a plain container, the [Cloud Run samples](https://github.com/GoogleCloudPlatform/cloud-run-samples) are a baseline for a containerised API.

### Why do Google's AI product names differ between tutorials and repositories?

Google has renamed several AI products recently, so older tutorials and newer repositories use different words for the same thing. [A note on product names](#a-note-on-product-names) lists the name each README uses today and the older name you may still see.

## Contributing

Suggestions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; it's short. One project per pull request, a public repository, and one honest sentence about when to pick it. Security tooling is the thinnest section, so entries there are especially wanted.

## Related lists

- [Awesome](https://github.com/sindresorhus/awesome) — the index of awesome lists this one follows.

## Related repositories

- [AI Engineering Toolkit](https://github.com/arslanramay/ai-engineering-toolkit) — the wider list of tools for agents, MCP, RAG, local models and evaluation.
- [Awesome AWS AI Engineering](https://github.com/arslanramay/awesome-aws-ai-engineering) — the same kind of list for AWS: Bedrock, AgentCore, Strands, SageMaker and CDK.
- [Awesome TypeScript AI Agents](https://github.com/arslanramay/awesome-typescript-ai-agents) — the same kind of list for agents built in TypeScript and Node.js.
- [Claude Code Engineering Playbook](https://github.com/arslanramay/claude-code-engineering-playbook) — global CLAUDE.md rules, hooks and skills for Claude Code, each with the reason behind it.
- [Production AI Backend](https://github.com/arslanramay/production-ai-backend) — a tested FastAPI reference service for putting an LLM behind an API: API keys, rate limits, idempotency, retries, streaming and evals.
- [AI Agent Frameworks Compared](https://github.com/arslanramay/ai-agent-frameworks-compared) — one research-assistant agent built eight ways, with measured results and a decision guide.
- [RAG Pipeline Cookbook](https://github.com/arslanramay/rag-pipeline-cookbook) — a RAG pipeline built from scratch in plain Python, from chunking to retrieval evals.
- [MCP Server Cookbook](https://github.com/arslanramay/mcp-server-cookbook) — runnable lessons for building, securing, testing and deploying MCP servers in Python and TypeScript.
- [LLM Evals and Guardrails Guide](https://github.com/arslanramay/llm-evals-and-guardrails-guide) — tested Python code for evals on LLM apps, RAG and agents, and guardrails against prompt injection.
