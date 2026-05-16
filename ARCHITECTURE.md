# Floating Extractor - Engineering Intelligence Platform

## 🎯 Overview

**Floating Extractor** is an AI-powered engineering intelligence system that provides real-time structural analysis, dependency tracking, API contract monitoring, and automated risk assessment for software repositories.

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     FLOATING EXTRACTOR                          │
│                 Engineering Intelligence Platform                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │      GitHub Event Engine (Webhooks)      │
        │  • Push events                           │
        │  • Pull request events                   │
        │  • Real-time triggers                    │
        └─────────────────────────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │      Analysis Job Queue (Redis/Bull)     │
        │  • Priority-based processing             │
        │  • Retry logic                           │
        │  • Worker distribution                   │
        └─────────────────────────────────────────┘
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
    ┌───────────────────┐       ┌───────────────────┐
    │  Parser Service   │       │ Extraction Engine │
    │  • AST parsing    │       │ • Import/Export   │
    │  • ts-morph       │       │ • Dependencies    │
    │  • Multi-language │       │ • Relationships   │
    └───────────────────┘       └───────────────────┘
                │                           │
                └─────────────┬─────────────┘
                              ▼
        ┌─────────────────────────────────────────┐
        │      Dependency Graph Engine (Neo4j)     │
        │  • File nodes                            │
        │  • Module nodes                          │
        │  • API nodes                             │
        │  • Relationship edges                    │
        └─────────────────────────────────────────┘
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
    ┌───────────────────┐       ┌───────────────────┐
    │ Schema Tracker    │       │ Impact Analyzer   │
    │ • API contracts   │       │ • Graph traversal │
    │ • Breaking changes│       │ • Cascade detect  │
    │ • Diff analysis   │       │ • Affected files  │
    └───────────────────┘       └───────────────────┘
                │                           │
                └─────────────┬─────────────┘
                              ▼
        ┌─────────────────────────────────────────┐
        │         Risk Classification Engine       │
        │  • Severity scoring                      │
        │  • Impact weighting                      │
        │  • Risk propagation                      │
        └─────────────────────────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │      Real-Time Alert System (WebSocket)  │
        │  • Critical alerts                       │
        │  • Breaking changes                      │
        │  • Risk notifications                    │
        └─────────────────────────────────────────┘
                              │
                              ▼
        ┌─────────────────────────────────────────┐
        │         AI Reasoning Layer (LLM)         │
        │  • Context analysis                      │
        │  • Impact explanation                    │
        │  • Recommendation generation             │
        └─────────────────────────────────────────┘
```

## 📦 Service Components

### 1. **parser-service**
**Purpose**: AST-based structural code analysis

**Responsibilities**:
- Parse TypeScript/JavaScript files using ts-morph
- Extract imports, exports, functions, classes, interfaces
- Detect API routes (Express, Fastify, NestJS)
- Generate structured JSON output

**Tech Stack**: TypeScript, ts-morph, Node.js

**Key Features**:
- Multi-language support (extensible)
- Modular extractor architecture
- Performance-optimized traversal
- Caching layer for repeated analysis

---

### 2. **extraction-service**
**Purpose**: Dependency relationship extraction

**Responsibilities**:
- Map import/export relationships
- Build module dependency trees
- Identify shared utilities
- Detect circular dependencies
- Cross-file relationship mapping

**Tech Stack**: TypeScript, Graph algorithms

**Key Features**:
- Graph-ready output format
- Monorepo-optimized
- Incremental extraction
- Relationship weighting

---

### 3. **dependency-engine**
**Purpose**: Core dependency intelligence

**Responsibilities**:
- Maintain dependency graph state
- Track file-to-file relationships
- Module-to-module connections
- API-to-consumer mappings

**Tech Stack**: TypeScript, Neo4j driver

**Key Features**:
- Real-time graph updates
- Efficient traversal algorithms
- Centrality scoring
- Subgraph extraction

---

### 4. **graph-service**
**Purpose**: Neo4j graph database management

**Responsibilities**:
- Store nodes (files, modules, APIs, services)
- Store edges (IMPORTS, EXPORTS, CALLS, USES, DEPENDS_ON)
- Execute Cypher queries
- Graph indexing and optimization

**Tech Stack**: Neo4j, TypeScript, neo4j-driver

**Node Types**:
```cypher
(:File {path, language, linesOfCode, complexity})
(:Module {name, type, exported})
(:API {method, path, framework})
(:Service {name, type})
(:DatabaseModel {name, schema})
(:Utility {name, usageCount})
```

**Relationship Types**:
```cypher
(File)-[:IMPORTS]->(File)
(File)-[:EXPORTS]->(Module)
(API)-[:CALLS]->(Service)
(Service)-[:USES]->(DatabaseModel)
(Module)-[:DEPENDS_ON]->(Utility)
(File)-[:SHARES]->(Utility)
```

---

### 5. **schema-tracker**
**Purpose**: API contract tracking and breaking change detection

**Responsibilities**:
- Extract API schemas (Zod, OpenAPI)
- Compare old vs new contracts
- Detect breaking changes
- Field-level diff analysis
- Risk scoring for API changes

**Tech Stack**: TypeScript, Zod, OpenAPI, json-diff

**Detection Capabilities**:
- Added/removed fields
- Type changes
- Required field changes
- Endpoint modifications
- Authentication changes

---

### 6. **impact-analyzer**
**Purpose**: Recursive impact analysis

**Responsibilities**:
- Graph traversal for affected files
- Downstream failure prediction
- Cascading impact detection
- Weighted dependency scoring
- Risk propagation calculation

**Tech Stack**: TypeScript, Graph algorithms

**Analysis Types**:
- Direct impact (immediate dependencies)
- Transitive impact (recursive dependencies)
- API consumer impact
- Shared utility impact

---

### 7. **risk-engine**
**Purpose**: Automated risk classification

**Responsibilities**:
- Score code changes by risk
- Classify: SAFE, MEDIUM, DANGEROUS, CRITICAL
- Graph centrality analysis
- Weighted severity calculation
- ML-extensible scoring

**Tech Stack**: TypeScript, Statistical models

**Risk Factors**:
- API schema changes (weight: 0.4)
- Shared module modifications (weight: 0.3)
- Authentication changes (weight: 0.2)
- Database model changes (weight: 0.1)
- Downstream impact size (multiplier)

**Risk Formula**:
```
Risk Score = (API_weight × API_changes) + 
             (Module_weight × Module_changes) + 
             (Auth_weight × Auth_changes) + 
             (DB_weight × DB_changes)
             × (1 + log(affected_files))
```

---

### 8. **github-listener**
**Purpose**: Real-time GitHub event processing

**Responsibilities**:
- Receive GitHub webhooks
- Parse push/PR events
- Queue analysis jobs
- Trigger pipeline execution
- Repository synchronization

**Tech Stack**: Fastify, Redis, Bull, Octokit

**Event Flow**:
```
GitHub Webhook → Validation → Queue Job → Worker Pool → Analysis Pipeline
```

**Supported Events**:
- `push` - Code commits
- `pull_request` - PR opened/updated
- `pull_request_review` - PR reviews
- `release` - Version releases

---

### 9. **alert-service**
**Purpose**: Real-time alert delivery

**Responsibilities**:
- Generate risk alerts
- Breaking change notifications
- WebSocket real-time delivery
- Alert prioritization
- Notification routing

**Tech Stack**: WebSocket, Redis Pub/Sub

**Alert Types**:
- Critical: Breaking API changes
- High: High-risk modifications
- Medium: Circular dependencies
- Low: Code quality issues

---

### 10. **ai-reasoner**
**Purpose**: AI-powered context analysis

**Responsibilities**:
- Explain impact in natural language
- Generate recommendations
- Context-aware reasoning
- Migration path suggestions

**Tech Stack**: LLM integration (OpenAI/Anthropic)

---

## 🔄 Data Flow

### Analysis Pipeline

```
1. GitHub Event
   ↓
2. Webhook Received
   ↓
3. Job Queued (Redis)
   ↓
4. Worker Picks Job
   ↓
5. Clone Repository
   ↓
6. Parse Files (parser-service)
   ↓
7. Extract Dependencies (extraction-service)
   ↓
8. Update Graph (graph-service)
   ↓
9. Analyze Contracts (schema-tracker)
   ↓
10. Calculate Impact (impact-analyzer)
    ↓
11. Assess Risk (risk-engine)
    ↓
12. Generate Alerts (alert-service)
    ↓
13. AI Reasoning (ai-reasoner)
    ↓
14. Deliver Notifications
```

---

## 🗄️ Data Models

### Graph Schema (Neo4j)

```cypher
// File Node
CREATE (f:File {
  path: string,
  language: string,
  linesOfCode: int,
  complexity: int,
  lastModified: datetime,
  hash: string
})

// Module Node
CREATE (m:Module {
  name: string,
  type: string, // 'class' | 'function' | 'interface'
  exported: boolean,
  filePath: string
})

// API Node
CREATE (a:API {
  method: string,
  path: string,
  framework: string,
  handler: string,
  filePath: string
})

// Relationships
CREATE (f1:File)-[:IMPORTS {count: int}]->(f2:File)
CREATE (f:File)-[:EXPORTS]->(m:Module)
CREATE (a:API)-[:CALLS]->(s:Service)
CREATE (m:Module)-[:DEPENDS_ON {weight: float}]->(u:Utility)
```

### API Contract Schema

```typescript
{
  "contractId": "uuid",
  "version": "1.2.0",
  "endpoint": {
    "method": "POST",
    "path": "/api/users",
    "request": {
      "body": [
        {
          "name": "email",
          "type": "string",
          "required": true,
          "validation": ["email"]
        }
      ]
    },
    "response": {
      "statusCode": 201,
      "body": [
        {
          "name": "id",
          "type": "string"
        }
      ]
    }
  }
}
```

### Impact Analysis Output

```typescript
{
  "analysisId": "uuid",
  "trigger": {
    "type": "commit",
    "commit": "abc123",
    "files": ["src/api/users.ts"]
  },
  "impact": {
    "directlyAffected": 5,
    "transitivelyAffected": 23,
    "totalAffected": 28,
    "affectedFiles": [
      {
        "path": "src/services/user-service.ts",
        "impactType": "direct",
        "reason": "imports modified function"
      }
    ]
  },
  "risk": {
    "score": 78,
    "classification": "DANGEROUS",
    "factors": [
      {
        "type": "api_change",
        "weight": 0.4,
        "contribution": 31.2
      }
    ]
  }
}
```

---

## 🚀 Performance Optimizations

### 1. **Caching Strategy**
- **Parser Cache**: Cache AST results for unchanged files
- **Graph Cache**: Redis cache for frequent queries
- **Contract Cache**: Store previous API contracts

### 2. **Incremental Analysis**
- Only analyze changed files
- Diff-based graph updates
- Selective impact calculation

### 3. **Parallel Processing**
- Worker pool for concurrent analysis
- Parallel file parsing
- Batch graph updates

### 4. **Graph Optimization**
- Indexed properties (path, name, method)
- Materialized views for common queries
- Query result caching

### 5. **Queue Optimization**
- Priority-based job processing
- Rate limiting per repository
- Backpressure handling

---

## 📊 Cypher Query Examples

### Find All Files Importing a Module
```cypher
MATCH (f:File)-[:IMPORTS]->(target:File {path: $targetPath})
RETURN f.path, f.linesOfCode
ORDER BY f.linesOfCode DESC
```

### Calculate Downstream Impact
```cypher
MATCH path = (changed:File {path: $changedFile})<-[:IMPORTS*1..5]-(affected:File)
RETURN DISTINCT affected.path, length(path) as depth
ORDER BY depth ASC
```

### Find Circular Dependencies
```cypher
MATCH path = (f:File)-[:IMPORTS*2..10]->(f)
RETURN [node in nodes(path) | node.path] as cycle
```

### Find Most Critical Files (High Centrality)
```cypher
MATCH (f:File)
WITH f, size((f)<-[:IMPORTS]-()) as inDegree
WHERE inDegree > 5
RETURN f.path, inDegree
ORDER BY inDegree DESC
LIMIT 10
```

### Find Breaking API Changes
```cypher
MATCH (api:API {path: $apiPath})
WHERE api.lastModified > datetime($since)
MATCH (consumer:File)-[:CALLS]->(api)
RETURN consumer.path, api.method, api.path
```

---

## 🔐 Security Considerations

1. **Webhook Validation**: HMAC signature verification
2. **Rate Limiting**: Per-repository and global limits
3. **Access Control**: Repository-level permissions
4. **Secret Management**: Environment-based secrets
5. **Audit Logging**: All analysis operations logged

---

## 📈 Scalability Strategy

### Horizontal Scaling
- **Worker Nodes**: Scale workers independently
- **Queue Sharding**: Partition by repository
- **Graph Sharding**: Partition by project

### Vertical Scaling
- **Neo4j Clustering**: Multi-node graph database
- **Redis Cluster**: Distributed queue system
- **Load Balancing**: Webhook endpoint distribution

---

## 🎯 Future Extensibility

### Multi-Language Support
- Python parser (AST module)
- Java parser (JavaParser)
- Go parser (go/ast)
- Rust parser (syn)

### ML Integration
- Anomaly detection
- Predictive impact modeling
- Automated risk learning
- Pattern recognition

### Advanced Analytics
- Code quality metrics
- Technical debt tracking
- Performance regression detection
- Security vulnerability scanning

---

## 📝 Summary

**Floating Extractor** is a comprehensive engineering intelligence platform that combines:
- **Real-time analysis** via GitHub webhooks
- **Deep structural understanding** via AST parsing
- **Graph-based intelligence** via Neo4j
- **Automated risk assessment** via ML-ready scoring
- **Proactive alerting** via real-time notifications

The system is designed for **scalability**, **extensibility**, and **production-grade reliability**.