# Jira Deployment Reader - Production-Grade MCP Server

A production-ready MCP (Model Context Protocol) server that enables LLMs to read Jira tickets and extract deployment information using Playwright for web automation and the Jira REST API.

## 🚀 Features

### Core Capabilities
- **Dual-Mode Ticket Reading**: Automatically falls back from REST API to Playwright web automation
- **Deployment Extraction**: Intelligent parsing of deployment steps, prerequisites, and risk assessment
- **Batch Processing**: Process multiple tickets concurrently for efficiency
- **Advanced Search**: Search tickets with JQL or structured filters
- **Browser Pool**: Efficient management of Playwright browser instances
- **Retry Logic**: Exponential backoff for resilient operation
- **Structured Logging**: JSON logs with request correlation

### Production Features
- ✅ TypeScript with strict mode
- ✅ Comprehensive error handling
- ✅ Input validation with Zod
- ✅ Browser instance pooling
- ✅ Graceful shutdown handling
- ✅ Configurable retry logic
- ✅ Environment-based configuration

## 📋 Prerequisites

- Node.js >= 20.0.0
- Jira Cloud account with API access
- API token from Jira (Settings → Security → API tokens)

## 🔧 Installation

### 1. Clone and Install

\`\`\`bash
git clone <repository-url>
cd jira-deployment-reader
npm install
\`\`\`

### 2. Configure Environment

Copy the example environment file and configure your settings:

\`\`\`bash
cp .env.example .env
\`\`\`

Edit `.env` with your credentials:

\`\`\`env
# Jira Configuration
JIRA_BASE_URL=https://your-company.atlassian.net
JIRA_EMAIL=your-email@company.com
JIRA_API_TOKEN=your-api-token-here
JIRA_PROJECT_KEYS=PROJ,DEPLOY,OPS

# Server Configuration
MCP_SERVER_PORT=3000
NODE_ENV=development

# Browser Configuration
BROWSER_POOL_SIZE=3
BROWSER_HEADLESS=true
BROWSER_TIMEOUT=30000

# Logging
LOG_LEVEL=info
LOG_FORMAT=pretty
\`\`\`

### 3. Build

\`\`\`bash
npm run build
\`\`\`

## 🎯 Usage

### Running the Server

#### Development Mode (with hot reload)
\`\`\`bash
npm run dev
\`\`\`

#### Production Mode
\`\`\`bash
npm start
\`\`\`

### MCP Tools

The server exposes four main tools:

#### 1. read_jira_ticket

Read a single Jira ticket with optional deployment info extraction.

**Input:**
\`\`\`json
{
  "ticket_id": "PROJ-123",
  "include_deployment_info": true
}
\`\`\`

**Output:**
\`\`\`json
{
  "ticket": {
    "key": "PROJ-123",
    "fields": {
      "summary": "Deploy new feature to production",
      "description": "...",
      "status": { "name": "Ready for Deployment" },
      "labels": ["production", "backend"],
      ...
    }
  },
  "deploymentInfo": {
    "environment": "production",
    "steps": [...],
    "prerequisites": [...],
    "riskLevel": "medium",
    "readyForDeployment": true
  }
}
\`\`\`

#### 2. search_jira_tickets

Search for tickets using filters or custom JQL.

**Input:**
\`\`\`json
{
  "projectKeys": ["PROJ"],
  "status": ["Ready for Deployment"],
  "labels": ["production"],
  "maxResults": 10
}
\`\`\`

**Output:**
\`\`\`json
{
  "query": "project in (PROJ) AND status in (\"Ready for Deployment\") ...",
  "count": 5,
  "tickets": [...]
}
\`\`\`

#### 3. get_deployment_info

Extract only deployment information from a ticket.

**Input:**
\`\`\`json
{
  "ticket_id": "PROJ-123",
  "validate_readiness": true
}
\`\`\`

**Output:**
\`\`\`json
{
  "ticketId": "PROJ-123",
  "environment": "production",
  "steps": [
    {
      "order": 1,
      "description": "Run database migrations",
      "command": "npm run migrate",
      "completed": false
    }
  ],
  "prerequisites": ["Database backup completed"],
  "rollbackPlan": "Revert migrations using npm run migrate:down",
  "estimatedDuration": "30 minutes",
  "riskLevel": "high",
  "dependencies": [],
  "readyForDeployment": true,
  "validationErrors": []
}
\`\`\`

#### 4. batch_read_tickets

Read multiple tickets in parallel (max 10).

**Input:**
\`\`\`json
{
  "ticket_ids": ["PROJ-123", "PROJ-124", "PROJ-125"],
  "include_deployment_info": true
}
\`\`\`

**Output:**
\`\`\`json
{
  "successful": 2,
  "failed": 1,
  "results": [...],
  "errors": [
    {
      "ticketId": "PROJ-125",
      "error": "Ticket not found"
    }
  ]
}
\`\`\`

## 🏗️ Architecture

### Components

\`\`\`
┌─────────────────────────────────────────────────────────┐
│                     MCP Server                          │
│  ┌────────────────────────────────────────────────┐    │
│  │         Tool Request Handlers                   │    │
│  └────────────────────────────────────────────────┘    │
└───────────────────┬─────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
┌───────▼──────────┐   ┌────────▼─────────┐
│   Jira Client    │   │  Deployment      │
│                  │   │  Extractor       │
│  • REST API      │   │                  │
│  • Playwright    │   │  • Parse steps   │
│  • Auto-fallback │   │  • Risk assess   │
└────────┬─────────┘   │  • Validate      │
         │             └──────────────────┘
┌────────▼─────────┐
│  Browser Pool    │
│                  │
│  • Instance mgmt │
│  • Auto-scaling  │
│  • Health checks │
└──────────────────┘
\`\`\`

### Key Design Decisions

1. **Dual-Mode Reading**: API first (faster), Playwright fallback (more reliable)
2. **Browser Pooling**: Reuse browser instances for efficiency
3. **Structured Logging**: JSON logs with correlation IDs
4. **Graceful Degradation**: Continue on partial failures
5. **Type Safety**: Full TypeScript coverage with Zod validation

## 🔍 Deployment Info Extraction

The system intelligently extracts deployment information from ticket text:

### What's Extracted

- **Deployment Steps**: Numbered lists, bullet points, or structured sections
- **Prerequisites**: Dependencies that must be met before deployment
- **Environment**: Target environment (dev, staging, production, etc.)
- **Risk Level**: Assessed based on keywords, priority, and environment
- **Rollback Plan**: Recovery steps if deployment fails
- **Estimated Duration**: Time required for deployment
- **Dependencies**: Linked tickets that must be completed first

### Pattern Matching

The system recognizes common patterns:

\`\`\`markdown
## Deployment Steps
1. Run migrations: \`npm run migrate\`
2. Deploy backend: \`npm run deploy\`
3. Verify health checks

## Prerequisites
- Database backup completed
- QA sign-off received

## Rollback Plan
If issues occur, run: \`npm run rollback\`
\`\`\`

### Validation

Deployment readiness is validated based on:
- ✅ Ticket status (must be "Ready for Deployment" or similar)
- ✅ Environment specified
- ✅ Deployment steps present
- ✅ No blocking dependencies
- ✅ Rollback plan for high-risk deployments

## 🛠️ Development

### Scripts

\`\`\`bash
npm run dev          # Development with hot reload
npm run build        # Build TypeScript
npm start            # Production mode
npm test             # Run tests
npm run lint         # Lint code
npm run format       # Format code
npm run type-check   # Type check without building
\`\`\`

### Project Structure

\`\`\`
src/
├── config/          # Configuration loader
├── mcp/             # MCP server implementation
│   └── server.ts    # Tool handlers
├── services/        # Business logic
│   ├── browser-pool.ts
│   ├── jira-client.ts
│   └── deployment-extractor.ts
├── types/           # TypeScript types
├── utils/           # Utilities
│   ├── logger.ts
│   └── errors.ts
└── index.ts         # Entry point
\`\`\`

## 📊 Monitoring

### Logs

Structured JSON logs include:
- Request ID for correlation
- Tool name and arguments
- Execution time
- Error details
- Browser pool status

Example:
\`\`\`json
{
  "level": "info",
  "time": "2026-02-13T10:30:00.000Z",
  "tool": "read_jira_ticket",
  "args": { "ticket_id": "PROJ-123" },
  "ticketId": "PROJ-123",
  "msg": "Ticket fetched successfully"
}
\`\`\`

### Browser Pool Status

Query pool status programmatically:
\`\`\`typescript
const status = browserPool.getPoolStatus();
// Returns: { size, available, borrowed, pending, max, min }
\`\`\`

## 🔒 Security

### Best Practices Implemented

- ✅ API tokens stored in environment variables
- ✅ Input validation on all tool calls
- ✅ Error messages don't leak sensitive data
- ✅ Browser sandboxing enabled
- ✅ Timeout protection on all operations

### Recommendations

1. **Rotate API Tokens**: Regularly rotate Jira API tokens
2. **Use Secrets Manager**: Store credentials in Vault or AWS Secrets Manager in production
3. **Network Security**: Run behind firewall or VPC
4. **Audit Logging**: Enable audit logs for compliance

## 🚀 Production Deployment

### Docker (Recommended)

Create `Dockerfile`:
\`\`\`dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY dist ./dist

EXPOSE 3000

CMD ["node", "dist/index.js"]
\`\`\`

Build and run:
\`\`\`bash
docker build -t jira-deployment-reader .
docker run -p 3000:3000 --env-file .env jira-deployment-reader
\`\`\`

### Environment Variables for Production

\`\`\`env
NODE_ENV=production
LOG_LEVEL=info
LOG_FORMAT=json
BROWSER_HEADLESS=true
BROWSER_POOL_SIZE=5
MAX_CONCURRENT_REQUESTS=20
\`\`\`

## 🐛 Troubleshooting

### Common Issues

#### "Failed to create browser instance"
**Solution**: Install Playwright browsers:
\`\`\`bash
npx playwright install chromium
\`\`\`

#### "Failed to fetch ticket via API"
**Solution**: 
1. Verify Jira URL is correct
2. Check API token is valid
3. Ensure user has permission to access the ticket
4. System automatically falls back to Playwright

#### "Browser pool timeout"
**Solution**: Increase pool size or timeout:
\`\`\`env
BROWSER_POOL_SIZE=5
BROWSER_TIMEOUT=60000
\`\`\`

## 📝 License

MIT

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📧 Support

For issues and questions, please open an issue on GitHub.
#   j i r a - r e a d e r  
 