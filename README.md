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

## Usage

The `SKILL.md` file is a [Pi](https://github.com/badlogic/pi) AI coding agent skill. Drop it into `~/.pi/agent/skills/drawio-diagrams/SKILL.md` and ask Pi to generate any diagram.

### Requires
- [draw.io desktop](https://github.com/jgraph/drawio-desktop/releases) installed

### Export command
```bash
"C:\Program Files\draw.io\draw.io.exe" --export --format png --scale 2 --border 10 --output output.png input.drawio
```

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
