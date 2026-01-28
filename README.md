# NLP to SQL Query Generator

An intelligent agentic chatbot that converts natural language questions into SQL queries using Azure cloud platform services. Built with TypeScript, Node.js, and powered by Azure OpenAI for natural language processing.

## 🚀 Features

- **Natural Language to SQL Conversion**: Convert plain English questions into accurate SQL queries
- **Agentic Conversation Memory**: Maintains context across multiple questions in a conversation
- **Azure Cloud Integration**: Uses Azure OpenAI for NLP and Azure SQL Database for execution
- **Query Safety Validation**: Comprehensive security checks to prevent malicious SQL execution
- **Database Schema Auto-Discovery**: Automatically extracts and understands database structure
- **Query Refinement**: Improve queries based on user feedback
- **Performance Optimization**: Includes query analysis and optimization suggestions
- **RESTful API**: Clean, well-documented API endpoints
- **Real-time Execution**: Execute queries safely with result validation

## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Client App    │───▶│   Express API    │───▶│  SQL Query      │
│                 │    │                  │    │  Agent          │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │   Rate Limiter   │    │ Azure OpenAI    │
                       │   & Validator    │    │ Service         │
                       └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │   Error Handler  │    │ Azure SQL       │
                       └──────────────────┘    │ Database        │
                                               └─────────────────┘
```

## 📋 Prerequisites

- Node.js 18+ 
- Azure Subscription with:
  - Azure OpenAI Service (GPT-4 deployment)
  - Azure SQL Database
  - (Optional) Azure Key Vault for secure credential storage

## ⚙️ Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd nlp-sql-query-generator
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env
```

Edit `.env` with your Azure credentials:
```env
# Azure OpenAI Configuration
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_KEY=your-api-key-here
AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4
AZURE_OPENAI_API_VERSION=2024-02-15-preview

# Azure SQL Database Configuration
AZURE_SQL_SERVER=your-server.database.windows.net
AZURE_SQL_DATABASE=your-database
AZURE_SQL_USERNAME=your-username
AZURE_SQL_PASSWORD=your-password
```

4. Start the development server:
```bash
npm run dev
```

## 🌐 API Usage

### Chat Endpoint
Convert natural language to SQL:

```bash
POST /api/v1/chat
Content-Type: application/json

{
  "message": "Show me all customers from USA",
  "conversationId": "optional-conversation-id"
}
```

**Response:**
```json
{
  "response": "I'll find all customers located in the USA for you.",
  "sqlQuery": "SELECT CustomerID, FirstName, LastName, Email, City, Country FROM Customers WHERE Country = 'USA'",
  "queryResult": [...],
  "conversationId": "generated-or-provided-id",
  "sessionId": "unique-session-id",
  "suggestions": [
    "How many customers from each city?",
    "Show me premium customers",
    "Find customers who haven't ordered recently"
  ],
  "confidence": 0.95
}
```

### Query Refinement
Improve queries based on feedback:

```bash
POST /api/v1/refine
{
  "originalQuery": "SELECT * FROM Products",
  "feedback": "Only show products with stock > 100",
  "conversationId": "conversation-id"
}
```

### Conversation Management
- Get history: `GET /api/v1/conversations/{conversationId}/history`
- Clear conversation: `DELETE /api/v1/conversations/{conversationId}`
- Get suggestions: `GET /api/v1/conversations/{conversationId}/suggestions`

## 🔒 Security Features

- **Query Validation**: Comprehensive checks for dangerous SQL patterns
- **Injection Prevention**: Filters for SQL injection attempts
- **Execution Limits**: Timeouts and result size limitations
- **Rate Limiting**: Prevents abuse and resource exhaustion
- **Input Sanitization**: Removes comments and harmful patterns

## 🧪 Testing

Run the test suite:
```bash
npm test
```

Run with coverage:
```bash
npm run test:coverage
```

## 📊 Example Queries

The system can handle various types of questions:

- **Simple Queries**: "Show me all customers"
- **Filtering**: "Find orders placed in the last 30 days"
- **Aggregations**: "What's the total revenue by product category?"
- **Joins**: "Show me customers who bought electronics"
- **Complex Logic**: "Find VIP customers who haven't ordered in 6 months"

## 🏃‍♂️ Demo

Run the included demo to see the system in action:
```bash
npm run demo
```

This will showcase:
- Natural language processing
- SQL generation
- Query execution
- Result analysis
- Conversation memory

## 📈 Performance Features

- **Query Analysis**: Automatic performance warnings for inefficient queries
- **Result Pagination**: Handle large result sets efficiently
- **Connection Pooling**: Optimized database connections
- **Caching**: Conversation and schema caching
- **Async Processing**: Non-blocking query execution

## 🛠️ Development

### Available Scripts
- `npm start` - Start production server
- `npm run dev` - Start with nodemon for development
- `npm run lint` - Run ESLint
- `npm run typecheck` - TypeScript type checking
- `npm run test` - Run tests
- `npm run build` - Build for production

### Project Structure
```
src/
├── agents/           # Core agent logic
├── services/         # Azure service integrations
├── models/           # TypeScript interfaces
├── middleware/       # Express middleware
├── utils/            # Utility functions
└── index.ts          # Application entry point

examples/             # Sample schemas and demos
tests/               # Test files
```

## 🔧 Configuration

### Environment Variables
- `PORT` - Server port (default: 3000)
- `NODE_ENV` - Environment (development/production)
- `LOG_LEVEL` - Logging level
- `ALLOWED_ORIGINS` - CORS allowed origins

### Azure Services
- **OpenAI**: For natural language processing
- **SQL Database**: For query execution
- **Key Vault**: Optional secure storage

## 🚨 Error Handling

The system includes comprehensive error handling:
- Validation errors for malformed requests
- Database connection errors
- Azure service failures
- Query execution failures
- Graceful degradation when services are unavailable

## 📝 Logging

Structured logging with Winston:
- Request/response logging
- Error tracking
- Performance metrics
- Security events

## 🔄 CI/CD

GitHub Actions workflow includes:
- Automated testing
- Type checking
- Linting
- Security scanning
- Docker build support

## 🐳 Docker

Build and run with Docker:
```bash
docker build -t nlp-sql-generator .
docker run -p 3000:3000 --env-file .env nlp-sql-generator
```

## 📄 License

MIT License - see LICENSE file for details

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## 📞 Support

- Issues: [GitHub Issues](https://github.com/your-repo/issues)
- Documentation: [Wiki](https://github.com/your-repo/wiki)
- Discussions: [GitHub Discussions](https://github.com/your-repo/discussions)

---

**Note**: This is an advanced enterprise-grade system that requires proper Azure infrastructure setup and security considerations for production deployment.