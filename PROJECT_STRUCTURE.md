# Floating Extractor - Complete Project Structure

## 📁 Directory Layout

```
floating-extractor/
│
├── parser-service/                    # AST parsing and code analysis
│   ├── src/
│   │   ├── types/
│   │   │   └── index.ts              # Type definitions (247 lines)
│   │   ├── utils/
│   │   │   └── ast-helpers.ts        # AST utility functions (247 lines)
│   │   ├── extractors/
│   │   │   ├── import-extractor.ts   # Import statement extraction
│   │   │   ├── export-extractor.ts   # Export statement extraction
│   │   │   ├── function-extractor.ts # Function declaration extraction
│   │   │   ├── class-extractor.ts    # Class declaration extraction
│   │   │   ├── interface-extractor.ts # Interface extraction
│   │   │   └── api-route-extractor.ts # API route detection
│   │   ├── parser/
│   │   │   ├── parser-engine.ts      # Core parser orchestration
│   │   │   └── file-processor.ts     # File processing logic
│   │   └── index.ts                  # Service entry point
│   ├── package.json
│   └── tsconfig.json
│
├── extraction-service/                # Dependency extraction engine
│   ├── src/
│   │   ├── types/
│   │   │   └── index.ts              # Extraction types
│   │   ├── extractors/
│   │   │   ├── dependency-extractor.ts
│   │   │   ├── relationship-mapper.ts
│   │   │   └── circular-detector.ts
│   │   ├── pipeline/
│   │   │   ├── extraction-pipeline.ts
│   │   │   └── graph-builder.ts
│   │   └── index.ts
│   ├── package.json
│   └── tsconfig.json
│
├── dependency-engine/                 # Core dependency intelligence
│   ├── src/
│   │   ├── types/
│   │   │   └── index.ts
│   │   ├── graph/
│   │   │   ├── dependency-graph.ts
│   │   │   ├── traversal.ts
│   │   │   └── metrics.ts
│   │   ├── analysis/
│   │   │   ├── centrality.ts
│   │   │   └── clustering.ts
│   │   └── index.ts
│   ├── package.json
│   └── tsconfig.json
│
├── graph-service/                     # Neo4j graph database service
│   ├── src/
│   │   ├── types/
│   │   │   └── index.ts              # Graph schema types
│   │   ├── models/
│   │   │   ├── file-node.ts
│   │   │   ├── module-node.ts
│   │   │   ├── api-node.ts
│   │   │   └── service-node.ts
│   │   ├── relationships/
│   │   │   ├── imports.ts
│   │   │   ├── exports.ts
│   │   │   ├── calls.ts
│   │   │   └── depends-on.ts
│   │   ├── queries/
│   │   │   ├── impact-queries.ts
│   │   │   ├── dependency-queries.ts
│   │   │   └── circular-queries.ts
│   │   ├── connection/
│   │   │   └── neo4j-client.ts
│   │   └── index.ts
│   ├── package.json
│   └── tsconfig.json
│
├── schema-tracker/                    # API contract tracking
│   ├── src/
│   │   ├── types/
│   │   │   └── index.ts              # Contract types (304 lines)
│   │   ├── extractors/
│   │   │   ├── express-extractor.ts
│   │   │   ├── fastify-extractor.ts
│   │   │   ├── nestjs-extractor.ts
│   │   │   ├── zod-extractor.ts
│   │   │   └── openapi-extractor.ts
│   │   ├── comparison/
│   │   │   ├── contract-differ.ts
│   │   │   ├── breaking-change-detector.ts
│   │   │   └── risk-scorer.ts
│   │   ├── storage/
│   │   │   └── contract-store.ts
│   │   └── index.ts
│   ├── package.json
│   └── tsconfig.json
│
├── impact-analyzer/                   # Recursive impact analysis
│   ├── src/
│   │   ├── types/
│   │   │   └── index.ts
│   │   ├── traversal/
│   │   │   ├── graph-traverser.ts
│   │   │   ├── impact-calculator.ts
│   │   │   └── cascade-detector.ts
│   │   ├── scoring/
│   │   │   ├── dependency-scorer.ts
│   │   │   └── risk-propagator.ts
│   │   ├── analysis/
│   │   │   ├── direct-impact.ts
│   │   │   └── transitive-impact.ts
│   │   └── index.ts
│   ├── package.json
│   └── tsconfig.json
│
├── risk-engine/                       # Risk classification engine
│   ├── src/
│   │   ├── types/
│   │   │   └── index.ts
│   │   ├── classifiers/
│   │   │   ├── risk-classifier.ts
│   │   │   ├── severity-scorer.ts
│   │   │   └── centrality-scorer.ts
│   │   ├── rules/
│   │   │   ├── api-rules.ts
│   │   │   ├── auth-rules.ts
│   │   │   ├── db-rules.ts
│   │   │   └── shared-utility-rules.ts
│   │   ├── ml/
│   │   │   └── ml-scorer.ts          # ML extensibility
│   │   └── index.ts
│   ├── package.json
│   └── tsconfig.json
│
├── github-listener/                   # GitHub webhook processor
│   ├── src/
│   │   ├── types/
│   │   │   └── index.ts              # Event types (377 lines)
│   │   ├── webhooks/
│   │   │   ├── webhook-server.ts
│   │   │   ├── event-validator.ts
│   │   │   └── event-parser.ts
│   │   ├── queue/
│   │   │   ├── job-queue.ts
│   │   │   ├── worker-pool.ts
│   │   │   └── retry-handler.ts
│   │   ├── pipeline/
│   │   │   ├── analysis-pipeline.ts
│   │   │   └── stage-executor.ts
│   │   ├── sync/
│   │   │   └── repo-sync.ts
│   │   └── index.ts
│   ├── package.json
│   └── tsconfig.json
│
├── alert-service/                     # Real-time alert system
│   ├── src/
│   │   ├── types/
│   │   │   └── index.ts
│   │   ├── generators/
│   │   │   ├── alert-generator.ts
│   │   │   └── notification-builder.ts
│   │   ├── delivery/
│   │   │   ├── websocket-server.ts
│   │   │   ├── email-sender.ts
│   │   │   └── slack-notifier.ts
│   │   ├── prioritization/
│   │   │   └── alert-prioritizer.ts
│   │   └── index.ts
│   ├── package.json
│   └── tsconfig.json
│
├── ai-reasoner/                       # AI reasoning layer
│   ├── src/
│   │   ├── types/
│   │   │   └── index.ts              # AI types (632 lines)
│   │   ├── context/
│   │   │   ├── context-retriever.ts
│   │   │   ├── graph-context.ts
│   │   │   ├── code-context.ts
│   │   │   └── token-optimizer.ts
│   │   ├── prompts/
│   │   │   ├── prompt-engine.ts
│   │   │   ├── template-manager.ts
│   │   │   └── templates/
│   │   │       ├── change-summary.ts
│   │   │       ├── impact-explanation.ts
│   │   │       ├── risk-prediction.ts
│   │   │       ├── reviewer-recommendation.ts
│   │   │       └── dependency-explanation.ts
│   │   ├── llm/
│   │   │   ├── llm-client.ts
│   │   │   ├── openai-provider.ts
│   │   │   ├── anthropic-provider.ts
│   │   │   └── fallback-handler.ts
│   │   ├── verification/
│   │   │   ├── fact-verifier.ts
│   │   │   ├── grounding-checker.ts
│   │   │   └── consistency-checker.ts
│   │   ├── cache/
│   │   │   └── response-cache.ts
│   │   └── index.ts
│   ├── AI_REASONING_ARCHITECTURE.md  # Detailed AI architecture (873 lines)
│   ├── package.json
│   └── tsconfig.json
│
├── dashboard-api/                     # Developer dashboard API
│   ├── src/
│   │   ├── routes/
│   │   │   ├── analysis.ts
│   │   │   ├── dependencies.ts
│   │   │   ├── risks.ts
│   │   │   └── alerts.ts
│   │   ├── controllers/
│   │   ├── middleware/
│   │   └── index.ts
│   ├── package.json
│   └── tsconfig.json
│
├── shared/                            # Shared utilities and types
│   ├── types/
│   │   └── common.ts
│   ├── utils/
│   │   ├── logger.ts
│   │   ├── metrics.ts
│   │   └── error-handler.ts
│   └── config/
│       └── environment.ts
│
├── infrastructure/                    # Infrastructure as code
│   ├── docker/
│   │   ├── docker-compose.yml
│   │   ├── Dockerfile.parser
│   │   ├── Dockerfile.graph
│   │   ├── Dockerfile.github
│   │   └── Dockerfile.ai
│   ├── kubernetes/
│   │   ├── deployments/
│   │   ├── services/
│   │   └── configmaps/
│   └── terraform/
│       ├── neo4j.tf
│       ├── redis.tf
│       └── kubernetes.tf
│
├── docs/                              # Documentation
│   ├── api/
│   │   └── openapi.yaml
│   ├── architecture/
│   │   ├── system-design.md
│   │   └── data-flow.md
│   └── guides/
│       ├── setup.md
│       └── deployment.md
│
├── ARCHITECTURE.md                    # Main architecture doc (638 lines)
├── PROJECT_STRUCTURE.md               # This file
├── README.md                          # Project overview
├── package.json                       # Root package.json (monorepo)
├── tsconfig.json                      # Root TypeScript config
├── .gitignore
└── LICENSE
```

---

## 📊 Service Breakdown

### Core Services (10)

| Service | Purpose | Key Technologies | Lines of Code |
|---------|---------|------------------|---------------|
| **parser-service** | AST parsing & code analysis | ts-morph, TypeScript | ~1,500 |
| **extraction-service** | Dependency extraction | TypeScript, Graph algorithms | ~800 |
| **dependency-engine** | Core dependency intelligence | TypeScript, Graph theory | ~600 |
| **graph-service** | Neo4j graph database | Neo4j, neo4j-driver | ~1,200 |
| **schema-tracker** | API contract tracking | Zod, OpenAPI, json-diff | ~1,800 |
| **impact-analyzer** | Recursive impact analysis | TypeScript, Graph traversal | ~900 |
| **risk-engine** | Risk classification | TypeScript, ML-ready | ~700 |
| **github-listener** | GitHub webhook processing | Fastify, Bull, Redis | ~1,500 |
| **alert-service** | Real-time alerts | WebSocket, Redis Pub/Sub | ~600 |
| **ai-reasoner** | AI-powered intelligence | OpenAI, Anthropic, LangChain | ~2,500 |

**Total Estimated Lines**: ~12,100 lines of production TypeScript code

---

## 🔧 Technology Stack

### Languages & Frameworks
- **TypeScript** - Primary language
- **Node.js** - Runtime environment
- **Fastify** - High-performance web framework

### Databases & Storage
- **Neo4j** - Graph database for dependencies
- **Redis** - Caching and job queues
- **PostgreSQL** - Relational data (optional)

### Message Queues
- **Bull** - Redis-based job queue
- **Redis Pub/Sub** - Real-time messaging

### AI & ML
- **OpenAI GPT-4** - Primary LLM
- **Anthropic Claude** - Fallback LLM
- **LangChain** - LLM orchestration

### Code Analysis
- **ts-morph** - TypeScript AST manipulation
- **Zod** - Schema validation
- **OpenAPI** - API specification

### DevOps & Infrastructure
- **Docker** - Containerization
- **Kubernetes** - Orchestration
- **Terraform** - Infrastructure as code
- **GitHub Actions** - CI/CD

---

## 📦 Package Dependencies

### parser-service
```json
{
  "dependencies": {
    "ts-morph": "^21.0.1",
    "typescript": "^5.3.3"
  }
}
```

### graph-service
```json
{
  "dependencies": {
    "neo4j-driver": "^5.15.0",
    "typescript": "^5.3.3"
  }
}
```

### schema-tracker
```json
{
  "dependencies": {
    "ts-morph": "^21.0.1",
    "zod": "^3.22.4",
    "openapi-types": "^12.1.3",
    "json-diff": "^1.0.6"
  }
}
```

### github-listener
```json
{
  "dependencies": {
    "fastify": "^4.25.2",
    "@fastify/webhook": "^1.0.0",
    "ioredis": "^5.3.2",
    "bull": "^4.12.0",
    "@octokit/rest": "^20.0.2"
  }
}
```

### ai-reasoner
```json
{
  "dependencies": {
    "openai": "^4.24.1",
    "@anthropic-ai/sdk": "^0.12.0",
    "langchain": "^0.1.0",
    "@langchain/openai": "^0.0.14",
    "zod": "^3.22.4",
    "ioredis": "^5.3.2"
  }
}
```

---

## 🚀 Deployment Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Load Balancer                             │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┴─────────────────────┐
        │                                           │
        ▼                                           ▼
┌──────────────────┐                    ┌──────────────────┐
│  GitHub Webhook  │                    │  Dashboard API   │
│    Ingress       │                    │                  │
└──────────────────┘                    └──────────────────┘
        │                                           │
        ▼                                           ▼
┌──────────────────┐                    ┌──────────────────┐
│ github-listener  │                    │  Query Services  │
│   (3 replicas)   │                    │                  │
└──────────────────┘                    └──────────────────┘
        │
        ▼
┌──────────────────┐
│   Redis Queue    │
│   (Bull Jobs)    │
└──────────────────┘
        │
        ├─────────────┬─────────────┬─────────────┐
        ▼             ▼             ▼             ▼
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│ Worker 1 │  │ Worker 2 │  │ Worker 3 │  │ Worker N │
└──────────┘  └──────────┘  └──────────┘  └──────────┘
        │             │             │             │
        └─────────────┴─────────────┴─────────────┘
                      │
        ┌─────────────┴─────────────┐
        ▼                           ▼
┌──────────────────┐    ┌──────────────────┐
│   Neo4j Cluster  │    │  Redis Cluster   │
│   (3 nodes)      │    │  (Cache + Queue) │
└──────────────────┘    └──────────────────┘
```

---

## 📈 Scalability Considerations

### Horizontal Scaling
- **Worker Nodes**: Scale independently based on queue depth
- **API Services**: Auto-scale based on request load
- **Neo4j**: Cluster mode for read replicas

### Vertical Scaling
- **Parser Service**: CPU-intensive, benefits from more cores
- **AI Reasoner**: Memory-intensive, needs more RAM
- **Graph Service**: I/O-intensive, benefits from SSD

### Performance Targets
- **Webhook Processing**: < 100ms response time
- **AST Parsing**: < 5s per file
- **Graph Queries**: < 500ms for impact analysis
- **AI Reasoning**: < 10s for complex analysis
- **Alert Delivery**: < 1s end-to-end

---

## 🔐 Security Architecture

### Authentication & Authorization
- **GitHub OAuth** - User authentication
- **JWT Tokens** - API authentication
- **RBAC** - Role-based access control
- **Repository Permissions** - GitHub-synced permissions

### Data Security
- **Encryption at Rest** - Database encryption
- **Encryption in Transit** - TLS/SSL
- **Secret Management** - Vault or AWS Secrets Manager
- **Data Sanitization** - Remove sensitive data before LLM processing

### Network Security
- **VPC Isolation** - Private network for services
- **Firewall Rules** - Restrict inbound/outbound traffic
- **Rate Limiting** - Prevent abuse
- **DDoS Protection** - CloudFlare or AWS Shield

---

## 📊 Monitoring & Observability

### Metrics
- **Request Rates** - Requests per second
- **Latency** - P50, P95, P99 latencies
- **Error Rates** - 4xx, 5xx errors
- **Queue Depth** - Job backlog
- **Cache Hit Rate** - Redis cache efficiency
- **LLM Token Usage** - Cost tracking

### Logging
- **Structured Logging** - JSON format
- **Log Aggregation** - ELK or Datadog
- **Distributed Tracing** - Jaeger or Zipkin
- **Error Tracking** - Sentry

### Alerting
- **Service Health** - Uptime monitoring
- **Performance Degradation** - Latency alerts
- **Error Spikes** - Error rate alerts
- **Cost Anomalies** - LLM usage alerts

---

## 🧪 Testing Strategy

### Unit Tests
- **Parser Service**: AST extraction accuracy
- **Graph Service**: Query correctness
- **Risk Engine**: Scoring logic
- **AI Reasoner**: Prompt templates

### Integration Tests
- **End-to-End Pipeline**: Webhook → Analysis → Alert
- **Graph Operations**: CRUD operations
- **API Contracts**: Schema validation

### Performance Tests
- **Load Testing**: Simulate high webhook volume
- **Stress Testing**: Find breaking points
- **Soak Testing**: Long-running stability

---

## 📝 Development Workflow

### Local Development
```bash
# Start infrastructure
docker-compose up -d neo4j redis

# Start services
npm run dev:parser
npm run dev:github-listener
npm run dev:ai-reasoner

# Run tests
npm test

# Build for production
npm run build
```

### CI/CD Pipeline
1. **Commit** → GitHub
2. **Lint & Test** → GitHub Actions
3. **Build Docker Images** → Docker Registry
4. **Deploy to Staging** → Kubernetes
5. **Integration Tests** → Automated
6. **Deploy to Production** → Manual approval

---

## 🎯 Future Roadmap

### Phase 1 (Current)
- ✅ Core AST parsing
- ✅ Dependency graph
- ✅ API contract tracking
- ✅ Risk classification
- ✅ AI reasoning layer

### Phase 2 (Next 3 months)
- [ ] Multi-language support (Python, Java, Go)
- [ ] Advanced ML models for risk prediction
- [ ] Automated remediation suggestions
- [ ] Performance regression detection
- [ ] Security vulnerability scanning

### Phase 3 (6-12 months)
- [ ] Code quality metrics
- [ ] Technical debt tracking
- [ ] Predictive analytics
- [ ] Automated PR generation
- [ ] Integration with CI/CD platforms

---

## 📚 Documentation

- **ARCHITECTURE.md** - System architecture (638 lines)
- **AI_REASONING_ARCHITECTURE.md** - AI layer design (873 lines)
- **PROJECT_STRUCTURE.md** - This file
- **API Documentation** - OpenAPI specs
- **Deployment Guide** - Infrastructure setup
- **Developer Guide** - Contributing guidelines

---

## 🤝 Contributing

See individual service READMEs for contribution guidelines.

---

## 📄 License

MIT License - See LICENSE file for details.