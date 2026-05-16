# Floating Extractor - AI-Powered Code Intelligence Platform

Enterprise-grade engineering intelligence system that continuously monitors software engineering activity, understands source code structurally, maps dependency relationships, analyzes change impact, predicts risks, and generates intelligent engineering insights in real time.

## 🎯 Overview

Floating Extractor is an AI-powered platform that combines:
- **Static Code Analysis** - AST-based structural understanding
- **Dependency Graph Intelligence** - Neo4j-powered relationship mapping
- **Real-Time Event Streaming** - GitHub webhook integration
- **AI Reasoning** - IBM Granite/watsonx.ai powered insights
- **Risk Scoring** - Automated engineering risk assessment
- **Developer Notifications** - Real-time alerts and dashboards

## 🏗️ Architecture

```
GitHub Events → Webhook Ingestion → AST Parsing → Dependency Graph
                                                         ↓
Dashboard ← AI Insights ← Risk Scoring ← Impact Analysis
```

## 📦 Project Structure

```
floating-extractor/
├── parser-service/              # AST parsing engine
├── github-listener/             # GitHub webhook processor
├── impact-analyzer/             # Impact analysis engine
├── schema-tracker/              # API contract tracking
├── ai-reasoner/                 # AI reasoning layer
├── ai-assistant-ui/             # Next.js dashboard
├── platform-core/
│   └── github-ingestion/        # Event ingestion
├── services/
│   └── dependency-engine/       # Dependency graph engine
└── ai-core/
    └── risk-engine/             # Risk classification
```

## 🚀 Quick Start

### Prerequisites

- **Node.js** >= 18.0.0
- **npm** >= 9.0.0
- **Docker** & **Docker Compose**
- **Neo4j** 5.15+ (via Docker)
- **Redis** 7.2+ (via Docker)

### Installation

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd IBM_Hackathon
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. **Start infrastructure services**
```bash
docker-compose up -d neo4j redis
```

5. **Build all services**
```bash
npm run build
```

### Running Services

**Start individual services:**
```bash
# Parser Service
npm run dev:parser

# GitHub Listener
npm run dev:github

# Dependency Engine
npm run dev:dependency

# Risk Engine
npm run dev:risk

# AI Assistant UI
npm run dev:ui
```

**Or use Docker Compose:**
```bash
docker-compose up
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the root directory:

```env
# GitHub Configuration
GITHUB_WEBHOOK_SECRET=your_webhook_secret
GITHUB_TOKEN=your_github_token

# Neo4j Configuration
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=password123

# Redis Configuration
REDIS_URL=redis://localhost:6379

# AI Configuration
IBM_WATSONX_API_KEY=your_api_key
IBM_WATSONX_PROJECT_ID=your_project_id

# Ports
API_PORT=3001
UI_PORT=3000
```

### Neo4j Setup

Access Neo4j Browser at `http://localhost:7474`
- Username: `neo4j`
- Password: `password123`

### Redis Setup

Redis runs on `localhost:6379` (no authentication by default)

## 📚 Service Documentation

### Parser Service
AST-based code analysis for TypeScript/JavaScript files.
- Extracts imports, exports, functions, classes, interfaces
- Detects API routes (Express, Fastify, NestJS)
- Generates structured JSON output

### Dependency Engine
Core dependency intelligence using Neo4j graph database.
- Builds and maintains dependency graphs
- Performs graph traversal and impact analysis
- Detects circular dependencies
- Analyzes shared modules

### Risk Engine
Automated risk classification and scoring.
- Calculates risk scores based on multiple factors
- Classifies changes as SAFE, MEDIUM, DANGEROUS, CRITICAL
- Performs centrality analysis
- Propagates risk through dependency chains

### GitHub Ingestion
Real-time GitHub webhook processing.
- Receives and validates GitHub events
- Normalizes event data
- Queues analysis jobs
- Handles retries and failures

### AI Assistant UI
Next.js dashboard for visualization and insights.
- Real-time dependency graph visualization
- Risk dashboards and alerts
- PR timeline and activity feed
- AI-generated insights panel

## 🧪 Testing

```bash
# Run all tests
npm test

# Run tests for specific service
npm test --workspace=parser-service

# Run with coverage
npm test -- --coverage
```

## 🏗️ Building for Production

```bash
# Build all services
npm run build

# Build specific service
npm run build --workspace=parser-service

# Build UI
npm run build:ui
```

## 🐳 Docker Deployment

### Build Docker images
```bash
docker-compose build
```

### Start all services
```bash
docker-compose up -d
```

### View logs
```bash
docker-compose logs -f
```

### Stop services
```bash
docker-compose down
```

## 📊 Monitoring

### Service Health Checks

- **Neo4j**: http://localhost:7474
- **UI Dashboard**: http://localhost:3000
- **API**: http://localhost:3001/health

### Logs

```bash
# View all logs
docker-compose logs -f

# View specific service
docker-compose logs -f github-listener
```

## 🔐 Security

- GitHub webhook signature validation (HMAC-SHA256)
- Environment-based secret management
- Rate limiting on API endpoints
- Neo4j authentication required
- CORS configuration for UI

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 Development Workflow

```bash
# Install dependencies
npm install

# Start infrastructure
docker-compose up -d neo4j redis

# Start development servers
npm run dev:parser &
npm run dev:github &
npm run dev:ui &

# Make changes and test
npm test

# Build for production
npm run build
```

## 🐛 Troubleshooting

### Neo4j Connection Issues
```bash
# Check Neo4j is running
docker ps | grep neo4j

# View Neo4j logs
docker logs floating-extractor-neo4j

# Restart Neo4j
docker-compose restart neo4j
```

### Redis Connection Issues
```bash
# Check Redis is running
docker ps | grep redis

# Test Redis connection
redis-cli ping

# Restart Redis
docker-compose restart redis
```

### Build Errors
```bash
# Clean build artifacts
npm run clean

# Reinstall dependencies
rm -rf node_modules */node_modules
npm install

# Rebuild
npm run build
```

## 📖 Additional Documentation

- [Architecture Documentation](./ARCHITECTURE.md)
- [Project Structure](./PROJECT_STRUCTURE.md)
- [AI Core Architecture](./ai-core/AI_CORE_ARCHITECTURE.md)
- [AI Reasoning Architecture](./ai-reasoner/AI_REASONING_ARCHITECTURE.md)

## 🎯 Roadmap

### Phase 1 (Current)
- ✅ Core AST parsing
- ✅ Dependency graph engine
- ✅ Risk classification
- ✅ GitHub webhook integration
- ✅ Dashboard UI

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
- [ ] CI/CD platform integration

## 📄 License

MIT License - See [LICENSE](./LICENSE) file for details

## 👥 Team

Built with ❤️ by the Floating Extractor Team

## 🙏 Acknowledgments

- IBM Granite AI
- Neo4j Graph Database
- ts-morph TypeScript Compiler API
- Next.js Framework
- React Flow for graph visualization

---

**For support or questions, please open an issue on GitHub.**