# drawio-diagrams

AI Skill for generating enterprise architecture diagrams from natural language using draw.io CLI.

Supports **AWS**, **Azure**, **GCP** cloud components, C4 model, microservices, data pipelines, and system design patterns. Exports to PNG/SVG/PDF.

## How it works

Describe what you want → AI generates `.drawio` XML → CLI exports to PNG. No dragging boxes.

## Examples

### Document AI Pipeline
![Document AI Pipeline](examples/doc-ai-pipeline.png)

### Enterprise Cloud Architecture (Azure)
![Enterprise Architecture](examples/enterprise-architecture.png)

### Cloud Components (AWS, Azure)
![Cloud Components](examples/cloud-components.png)

## Prerequisites

- [draw.io desktop](https://github.com/jgraph/drawio-desktop/releases) installed (free, all platforms)

## Setup by Agent

### Pi ([@mariozechner/pi-coding-agent](https://github.com/badlogic/pi))

Copy the skill to your Pi skills directory:

```bash
# Global (all projects)
cp -r drawio-diagrams ~/.pi/agent/skills/

# Or project-local
cp -r drawio-diagrams .pi/skills/
```

Pi auto-discovers skills from these directories. Just ask:
> "Create an architecture diagram showing Azure App Service connecting to Functions, Blob Storage, and SQL Database"

### Claude Code

Add the `SKILL.md` as a custom instruction file:

```bash
# Copy to your project's .claude directory
mkdir -p .claude/skills
cp SKILL.md .claude/skills/drawio-diagrams.md
```

Or reference it directly in your prompt:
> "Read the file SKILL.md for draw.io diagram instructions, then create an architecture diagram showing..."

### OpenAI Codex CLI

Add the skill as context:

```bash
# Add to your codex instructions directory
mkdir -p .codex/skills
cp SKILL.md .codex/skills/drawio-diagrams.md
```

Or pass as context in your prompt:
> "Using the draw.io XML format documented in SKILL.md, generate a diagram showing..."

### Any other coding agent

The `SKILL.md` is a self-contained reference. Any agent that can:
1. Read a markdown file
2. Write an XML file
3. Run a shell command

...can use this skill. Point your agent at `SKILL.md` and ask it to generate a diagram.

## Export command

```bash
# PNG at 2x resolution (presentations, LinkedIn, docs)
draw.io --export --format png --scale 2 --border 10 --output diagram.png input.drawio

# SVG (web, embedding)
draw.io --export --format svg --border 10 --output diagram.svg input.drawio

# PDF (formal documentation)
draw.io --export --format pdf --crop --output diagram.pdf input.drawio
```

> **Note:** On Windows the path is `"C:\Program Files\draw.io\draw.io.exe"`. On macOS: `/Applications/draw.io.app/Contents/MacOS/draw.io`. On Linux: `drawio` (if installed via snap/apt).

## What's in the skill

| Section | Coverage |
|---------|----------|
| **Azure** | App Service, Functions, VM, AKS, Blob, SQL, Cosmos DB, Redis, API Management, Service Bus, Event Grid, OpenAI, Key Vault, Azure AD, Monitor |
| **AWS** | Lambda, EC2, ECS, EKS, S3, DynamoDB, RDS, API Gateway, SQS, SNS, CloudFront, Step Functions, SageMaker, Bedrock |
| **GCP** | Cloud Run, Cloud Functions, Cloud Storage, BigQuery, Pub/Sub, Vertex AI |
| **Patterns** | C4 Context, C4 Container, Microservices, Event-Driven/CQRS, Data Pipeline, Multi-Region/DR |
| **Standards** | Semantic color system, edge routing, boundary grouping, layout guidelines |

## License

MIT
