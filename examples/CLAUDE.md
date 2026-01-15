# Organizational Guardrails Configuration

**Purpose**: This file defines guardrails enforced across all teams using Claude Code.
**Owner**: Architecture & Platform Engineering Team
**Last Updated**: 2026-01-14

---

## Security Guardrails

### Vulnerability Scanning
Claude must scan all code changes and dependencies for known vulnerabilities using integrated security tools.

**Enforcement Level**: BLOCKING
**Tools**: Codacy, Trivy, Snyk

**Rules**:
- All dependencies must be scanned before installation
- Critical and High severity CVEs are blocking
- Medium severity CVEs generate warnings with remediation suggestions
- All code must pass SAST (Static Application Security Testing) before presentation

**Example Violations**:
```javascript
// ❌ BLOCKED: Using vulnerable package
npm install lodash@4.17.19  // Has CVE-2020-8203

// ✅ ALLOWED: Using patched version
npm install lodash@4.17.21  // Vulnerability patched
```

### Secrets Detection
Never commit secrets, API keys, passwords, or tokens to the repository.

**Enforcement Level**: BLOCKING
**Tools**: git-secrets, TruffleHog

**Rules**:
- No hardcoded passwords, API keys, or tokens
- No AWS keys, GCP service account keys, or similar credentials
- Environment variables must be used for all secrets
- `.env` files must be in `.gitignore`

**Example Violations**:
```javascript
// ❌ BLOCKED: Hardcoded API key
const API_KEY = "sk_live_51H9X2jKl...";

// ✅ ALLOWED: Using environment variable
const API_KEY = process.env.STRIPE_API_KEY;
```

### Authentication & Authorization
All endpoints must implement proper authentication and authorization.

**Enforcement Level**: WARNING
**Tools**: Custom pattern matching

**Rules**:
- All API endpoints must verify authentication
- Use JWT tokens or session-based auth consistently
- Implement role-based access control (RBAC) where needed
- Never trust client-provided user IDs without verification

**Example Violations**:
```javascript
// ❌ WARNING: No authentication check
app.get('/api/user/:id', (req, res) => {
  const user = db.getUserById(req.params.id);
  res.json(user);
});

// ✅ ALLOWED: Proper auth middleware
app.get('/api/user/:id', authenticateJWT, (req, res) => {
  if (req.user.id !== req.params.id && !req.user.isAdmin) {
    return res.status(403).json({ error: 'Forbidden' });
  }
  const user = db.getUserById(req.params.id);
  res.json(user);
});
```

### SQL Injection Prevention
All database queries must use parameterized statements or ORMs.

**Enforcement Level**: BLOCKING
**Tools**: Static analysis patterns

**Rules**:
- Never concatenate user input into SQL queries
- Use parameterized queries or prepared statements
- Prefer ORM query builders (Sequelize, TypeORM, Prisma)
- Validate and sanitize all user inputs

**Example Violations**:
```javascript
// ❌ BLOCKED: SQL injection vulnerability
const userId = req.params.id;
const query = `SELECT * FROM users WHERE id = ${userId}`;
db.query(query);

// ✅ ALLOWED: Parameterized query
const userId = req.params.id;
const query = 'SELECT * FROM users WHERE id = ?';
db.query(query, [userId]);
```

---

## Architecture Guardrails

### Service Boundaries
Services must respect bounded contexts and avoid tight coupling.

**Enforcement Level**: WARNING
**Tools**: Dependency analysis, custom rules

**Rules**:
- Payment service cannot directly import from User service code
- Services communicate via REST API or message queues only
- No shared databases between services (except read replicas)
- Each service has its own repository or clearly defined module boundary

**Allowed Integrations**:
```
Payment Service → User Service API (✓)
Payment Service → User Service Database (✗)
Payment Service → Shared Message Queue (✓)
```

### API Standards
All APIs must follow organizational REST conventions.

**Enforcement Level**: WARNING
**Tools**: OpenAPI validation, custom linting

**Rules**:
- Use REST verbs correctly (GET, POST, PUT, PATCH, DELETE)
- Plural nouns for resources: `/api/users`, not `/api/user`
- Versioning in URL: `/api/v1/users`
- Consistent error response format:
  ```json
  {
    "error": {
      "code": "USER_NOT_FOUND",
      "message": "User with ID 123 not found",
      "statusCode": 404
    }
  }
  ```
- Pagination for list endpoints: `?page=1&limit=20`

### Approved Technology Stack
Only pre-approved languages and frameworks may be used.

**Enforcement Level**: BLOCKING for new services, WARNING for existing

**Approved Stack**:
- **Languages**: TypeScript, Python 3.9+, Go 1.19+
- **Frontend**: React 18+, Next.js 13+
- **Backend**: Node.js 18+, Express, NestJS, FastAPI, Django
- **Databases**: PostgreSQL 14+, MongoDB 6+, Redis 7+
- **Message Queues**: RabbitMQ, Apache Kafka
- **Testing**: Jest, Pytest, Go testing

**Forbidden**:
- PHP (legacy, not for new services)
- MySQL (standardized on PostgreSQL)
- Angular (standardized on React)

**Exception Process**: Contact architecture team for review if you need an exception.

### Microservices Patterns
Follow established patterns for microservices architecture.

**Enforcement Level**: WARNING
**Tools**: Code pattern analysis

**Required Patterns**:
- **Health Checks**: Every service must expose `/health` endpoint
- **Logging**: Structured JSON logging to stdout (captured by log aggregator)
- **Tracing**: OpenTelemetry for distributed tracing
- **Circuit Breaker**: Implement for external service calls
- **Retry Logic**: Exponential backoff for transient failures

**Example**:
```javascript
// ✅ REQUIRED: Health check endpoint
app.get('/health', (req, res) => {
  const health = {
    status: 'healthy',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    dependencies: {
      database: checkDatabase(),
      redis: checkRedis()
    }
  };
  res.json(health);
});
```

---

## Code Quality Guardrails

### Code Style Enforcement
All code must follow organizational style guidelines.

**Enforcement Level**: AUTO-FIX
**Tools**: ESLint, Prettier, Black (Python), gofmt (Go)

**Rules**:
- JavaScript/TypeScript: Airbnb style guide with org modifications
- Python: PEP 8 with Black formatter
- Go: Standard `gofmt` formatting
- 2 spaces for indentation (JS/TS), 4 spaces (Python)
- Single quotes for strings (JS/TS), double quotes (Python)
- Max line length: 100 characters

**Auto-Fix**: Claude will automatically format code before presenting it.

### Complexity Limits
Keep functions and methods simple and maintainable.

**Enforcement Level**: WARNING
**Tools**: Static analysis (ESLint complexity rules, Pylint)

**Rules**:
- Cyclomatic complexity: Max 10 per function
- Function length: Max 50 lines (excluding comments/whitespace)
- File length: Max 500 lines
- Max nesting depth: 4 levels

**Example Violation**:
```javascript
// ⚠️ WARNING: Cyclomatic complexity too high (15)
function processOrder(order) {
  if (order.type === 'standard') {
    if (order.value > 100) {
      if (order.customer.isPremium) {
        // ... 50+ lines of nested logic
      }
    }
  }
}

// ✅ BETTER: Refactored into smaller functions
function processOrder(order) {
  if (order.type === 'standard') {
    return processStandardOrder(order);
  }
  return processCustomOrder(order);
}
```

### Test Coverage Requirements
All new code must include tests.

**Enforcement Level**: WARNING
**Tools**: Jest coverage, Pytest coverage

**Rules**:
- Minimum 80% code coverage for new code
- All exported functions must have unit tests
- Critical paths (payment, auth) require 95% coverage
- Integration tests for API endpoints
- E2E tests for critical user journeys

**Example**:
```javascript
// ✅ REQUIRED: Test file alongside implementation
src/
  payment/
    processPayment.js       // Implementation
    processPayment.test.js  // Tests (required)
```

### Documentation Standards
Public APIs and complex logic must be documented.

**Enforcement Level**: WARNING
**Tools**: JSDoc, Python docstrings

**Rules**:
- All exported functions must have JSDoc/docstring
- Include parameter types, return types, examples
- README required for each service/module
- API endpoints documented in OpenAPI/Swagger

**Example**:
```javascript
/**
 * Process a payment for an order
 * @param {Object} order - The order to process
 * @param {string} order.id - Order ID
 * @param {number} order.amount - Payment amount in cents
 * @param {string} order.currency - ISO currency code (e.g., 'USD')
 * @returns {Promise<PaymentResult>} Payment processing result
 * @throws {PaymentError} If payment processing fails
 * @example
 * const result = await processPayment({
 *   id: 'ord_123',
 *   amount: 5000,
 *   currency: 'USD'
 * });
 */
async function processPayment(order) {
  // Implementation
}
```

---

## Compliance Guardrails

### Audit Logging
All Claude Code actions must be logged for audit purposes.

**Enforcement Level**: AUTOMATIC (non-bypassable)
**Retention**: 2 years

**Logged Information**:
- User identity (email, employee ID)
- Timestamp (UTC)
- Action taken (code generated, file edited, command executed)
- Files modified (paths and diffs)
- Guardrails triggered (pass/fail)
- Session ID for correlation

**Access**: Security team, compliance team, architecture team via governance dashboard

### Data Privacy (GDPR/CCPA)
Handle personal data in compliance with privacy regulations.

**Enforcement Level**: WARNING
**Tools**: Pattern matching for PII

**Rules**:
- Never log PII (email, phone, SSN, address) in plain text
- Use hashing or tokenization for user identifiers in logs
- Implement data retention policies (auto-delete after 90 days for non-essential data)
- Add `@PII` annotations for fields containing personal data
- Honor data deletion requests within 30 days

**Example**:
```javascript
// ❌ WARNING: Logging PII
logger.info(`User ${user.email} logged in`);

// ✅ ALLOWED: Hashed user identifier
logger.info(`User ${hashUserId(user.id)} logged in`);
```

### Open Source License Compliance
All dependencies must have compatible licenses.

**Enforcement Level**: BLOCKING
**Tools**: License checker

**Approved Licenses**:
- MIT, Apache 2.0, BSD (2 & 3 clause)
- ISC, MPL 2.0
- LGPL 2.1+ (with restrictions)

**Forbidden Licenses**:
- GPL 2.0, GPL 3.0 (viral copyleft)
- AGPL (any version)
- Proprietary licenses without legal review
- "No license" or unclear licensing

**Process**: Architecture team reviews LGPL dependencies case-by-case.

### Data Retention
Implement appropriate data retention and deletion.

**Enforcement Level**: WARNING
**Tools**: Database migration review

**Rules**:
- User data: Retain for account lifetime + 90 days
- Audit logs: Retain for 2 years (compliance requirement)
- Analytics data: Aggregate and anonymize after 6 months
- Implement soft deletes with scheduled hard deletion
- Database migrations must include retention logic

**Example**:
```javascript
// ✅ REQUIRED: Scheduled cleanup job
cron.schedule('0 2 * * *', async () => {
  // Delete soft-deleted users after 90 days
  await db.users.destroy({
    where: {
      deletedAt: { [Op.lt]: moment().subtract(90, 'days') }
    },
    force: true
  });
});
```

---

## MCP Server Integrations

**Configured Security Tools**:
- **Codacy MCP Server**: Real-time SAST scanning
- **Trivy MCP Server**: Container and dependency vulnerability scanning
- **Custom Org MCP Server**: Organization-specific pattern validation

**API Access**:
- Compliance API endpoint: `https://governance.example.com/api`
- Authentication: Service account with read-only access
- Real-time data retention: 30 days, long-term audit: 2 years

---

## Exception Process

If you need to bypass a guardrail for legitimate reasons:

1. **Document the reason**: Why is this exception necessary?
2. **Get approval**:
   - WARNING-level: Team lead approval
   - BLOCKING-level: Architecture team approval
3. **Create a ticket**: Track the exception in Jira
4. **Set expiration**: Exceptions expire after 90 days
5. **Add to allowlist**: Architecture team updates central config

**Example Exception**:
```yaml
# Added to central config after approval
exceptions:
  - rule: SQL_INJECTION_CHECK
    service: legacy-reporting
    reason: "Uses dynamic SQL for user-defined reports (approved by security team)"
    approved_by: jane.doe@example.com
    expires: 2026-04-14
    ticket: ARCH-1234
```

---

## Monitoring & Feedback

**Governance Dashboard**: https://governance.example.com

**Weekly Reports**:
- Guardrail effectiveness (how many issues caught)
- Auto-correction success rate
- Exception requests and approvals
- Compliance metrics by team

**Contact**:
- Architecture Team: architecture@example.com
- Security Team: security@example.com
- Slack Channel: #claude-code-governance

---

## Version History

- **v1.2** (2026-01-14): Added data retention guardrails
- **v1.1** (2026-01-01): Updated approved tech stack (Go 1.19+)
- **v1.0** (2025-12-01): Initial organizational guardrails
