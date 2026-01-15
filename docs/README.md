# Claude Code Guardrails Documentation

This documentation provides a comprehensive guide to implementing and understanding Claude Code guardrails for organizational governance. The materials are designed for architects, technical leads, and development teams looking to enforce security, architecture, quality, and compliance standards across their organization.

## 📋 Table of Contents

- [Quick Start](#quick-start)
- [Documentation Structure](#documentation-structure)
- [Visual Diagrams](#visual-diagrams)
- [How to View Diagrams](#how-to-view-diagrams)
- [Key Concepts](#key-concepts)
- [Use Cases](#use-cases)
- [Getting Started](#getting-started)
- [Additional Resources](#additional-resources)

---

## Quick Start

**New to Claude Code Guardrails?** Start here:

1. **Understand the concept**: Read the [Executive Summary](architecture/guardrails-overview.md#executive-summary)
2. **See the big picture**: View the [Simplified Diagram](diagrams/guardrails-simple.mmd) and [Key Benefits](diagrams/guardrails-simple-benefits.md)
3. **Understand the architecture**: Review the [Main Governance Diagram](diagrams/guardrails-governance.mmd)
4. **See it in action**: Check the [Workflow Sequence](diagrams/guardrails-workflow-sequence.mmd)
5. **Try an example**: Explore the [Example Configuration](../examples/CLAUDE.md)

**Total reading time**: 15-20 minutes

---

## Documentation Structure

```
docs/
├── README.md                          # This file - documentation overview
├── architecture/
│   └── guardrails-overview.md         # Comprehensive architecture documentation
├── diagrams/
│   ├── guardrails-governance.mmd      # Main 5-layer governance diagram
│   ├── guardrails-workflow-sequence.mmd # Detailed workflow sequence
│   ├── guardrails-simple.mmd          # Simplified executive view
│   ├── guardrails-simple-benefits.md  # Key benefits summary (companion to simple diagram)
│   └── rendered/                      # PNG renders of all diagrams
│       ├── guardrails-governance.png
│       ├── guardrails-workflow-sequence.png
│       └── guardrails-simple.png
└── ../examples/
    └── CLAUDE.md                       # Real-world guardrails configuration example
```

---

## Visual Diagrams

### 1. Main Governance Diagram (Recommended)
**File**: [`diagrams/guardrails-governance.mmd`](diagrams/guardrails-governance.mmd)

**Audience**: Architects and technical leads

**Shows**:
- 5-layer governance architecture
- Central governance by architecture team
- 4 guardrail types (Security, Architecture, Quality, Compliance)
- Distributed enforcement across multiple teams
- 4-stage enforcement mechanism
- Complete feedback loop

**Best for**: Technical presentations, architecture reviews, implementation planning

![Main Governance Diagram Preview](diagrams/guardrails-governance.mmd)

---

### 2. Workflow Sequence Diagram
**File**: [`diagrams/guardrails-workflow-sequence.mmd`](diagrams/guardrails-workflow-sequence.mmd)

**Audience**: Developers and technical leads

**Shows**:
- Step-by-step interaction between developer, Claude agent, and guardrails
- Pre-check validation process
- Real-time security scanning with auto-correction
- Post-action dependency validation
- Continuous background monitoring
- Dashboard reporting

**Best for**: Developer onboarding, detailed technical walkthroughs, debugging workflows

---

### 3. Simplified Executive Diagram
**File**: [`diagrams/guardrails-simple.mmd`](diagrams/guardrails-simple.mmd) | [**Key Benefits Summary**](diagrams/guardrails-simple-benefits.md)

**Audience**: Executives, non-technical stakeholders

**Shows**:
- High-level "Define Once, Enforce Everywhere" concept
- Four guardrail categories
- Multiple teams with automatic enforcement
- Companion benefits document with quick stats and impact metrics

**Best for**: Executive presentations, business case discussions, quick overviews

---

## How to View Diagrams

The diagrams are written in **Mermaid** format - a text-based diagramming language that's version-control friendly and widely supported.

### Option 1: GitHub (Easiest)
Simply view the `.mmd` files on GitHub - it renders Mermaid diagrams automatically.

### Option 2: VS Code
1. Install extension: **Markdown Preview Mermaid Support**
2. Open any `.mmd` file
3. Press `Cmd+Shift+V` (Mac) or `Ctrl+Shift+V` (Windows) to preview

### Option 3: Mermaid Live Editor
1. Visit https://mermaid.live
2. Copy the contents of any `.mmd` file
3. Paste into the editor
4. Export as PNG/SVG if needed

### Option 4: Command Line
```bash
# Install Mermaid CLI
npm install -g @mermaid-js/mermaid-cli

# Convert to PNG
mmdc -i docs/diagrams/guardrails-governance.mmd -o output.png

# Convert to SVG
mmdc -i docs/diagrams/guardrails-governance.mmd -o output.svg
```

---

## Key Concepts

### Define Once, Enforce Everywhere
Architecture teams configure guardrails centrally. All development teams automatically inherit these standards without manual configuration or duplication.

### Defense in Depth
Four enforcement stages catch issues at different points:
1. **Pre-Check**: Validates requests before code generation
2. **Real-Time**: Scans code during generation
3. **Post-Action**: Validates dependencies after installation
4. **Continuous**: Monitors behavior patterns asynchronously

### Auto-Correction
Most issues are caught and fixed automatically by Claude before developers even see them. No blocking, no friction - just clean, compliant code.

### Full Visibility
Governance dashboard provides complete audit trail, compliance metrics, and usage analytics for the entire organization.

### Scalable Governance
Add unlimited teams without increasing governance overhead. The same governance team can support 10 or 100 development teams.

---

## Use Cases

### For Architecture Teams
- **Standardize patterns** across microservices (API design, service boundaries)
- **Enforce approved tech stack** (languages, frameworks, libraries)
- **Monitor compliance** via dashboard analytics
- **Update policies centrally** with immediate propagation to all teams

### For Security Teams
- **Block vulnerable dependencies** before they're installed
- **Detect secrets** before they're committed
- **Prevent SQL injection** and other OWASP vulnerabilities
- **Audit all AI-generated code** with complete trail

### For Development Teams
- **Ship faster** without manual security reviews
- **Learn best practices** by seeing auto-corrections
- **Stay compliant** without extra tools or processes
- **Focus on features** instead of governance

### For Compliance Teams
- **Ensure GDPR/CCPA compliance** with data governance rules
- **Track license compliance** for all dependencies
- **Maintain audit trail** for regulatory requirements
- **Enforce data retention** policies automatically

---

## Getting Started

### Phase 1: Exploration (30 minutes)
1. Read the [Overview Documentation](architecture/guardrails-overview.md)
2. Review the [Main Governance Diagram](diagrams/guardrails-governance.mmd)
3. Study the [Example Configuration](../examples/CLAUDE.md)

### Phase 2: Planning (2-4 hours)
1. Identify your organization's critical requirements:
   - What security vulnerabilities must be prevented?
   - What architectural patterns must be enforced?
   - What compliance requirements exist?
2. Prioritize guardrails (start with security basics)
3. Define your approved tech stack
4. Document exception approval process

### Phase 3: Configuration (1-2 days)
1. Create central `CLAUDE.md` based on [example](../examples/CLAUDE.md)
2. Configure MCP servers for security tools (Codacy, Trivy)
3. Set up governance dashboard
4. Define compliance API access

### Phase 4: Pilot (1-2 weeks)
1. Select one team for pilot
2. Gather feedback on auto-corrections
3. Tune sensitivity to reduce false positives
4. Document common patterns and FAQs

### Phase 5: Rollout (2-4 weeks)
1. Deploy to all teams with training
2. Establish process for reviewing async alerts
3. Schedule regular policy review cadence
4. Monitor dashboard for governance effectiveness

### Phase 6: Optimization (Ongoing)
1. Review dashboard weekly for trends
2. Update policies based on real issues
3. Measure governance effectiveness
4. Iterate on rules and thresholds

---

## Example Scenarios

### Scenario 1: Preventing SQL Injection
```javascript
// Developer asks Claude: "Add a search endpoint for users"

// Claude generates:
app.get('/api/users/search', (req, res) => {
  const query = `SELECT * FROM users WHERE name LIKE '${req.query.name}%'`; // ❌ SQL injection
  db.query(query, (err, results) => res.json(results));
});

// Guardrails detect SQL injection (Stage 2: Real-Time)
// Claude auto-corrects to:
app.get('/api/users/search', (req, res) => {
  const query = 'SELECT * FROM users WHERE name LIKE ?'; // ✅ Parameterized
  db.query(query, [`${req.query.name}%`], (err, results) => res.json(results));
});

// Developer receives corrected, secure code automatically
```

### Scenario 2: Blocking Vulnerable Dependencies
```bash
# Developer asks Claude: "Install lodash for utility functions"

# Claude attempts: npm install lodash@4.17.19

# Stage 3: Post-Action validation runs Trivy scan
# Vulnerability detected: CVE-2020-8203 (Prototype Pollution)

# Guardrails BLOCK the installation
# Claude suggests: "Use lodash@4.17.21 (patched) or native JavaScript methods"

# Developer receives safe alternative automatically
```

### Scenario 3: Enforcing Architecture Patterns
```javascript
// Developer asks: "Import user data directly from the user service database"

// Claude attempts to generate:
import { UserDB } from '../../user-service/src/db'; // ❌ Violates service boundaries

// Stage 1: Pre-Check detects architecture violation
// Claude explains: "Services must communicate via API, not direct database access"

// Claude suggests:
import { UserServiceClient } from './clients/user-service-client'; // ✅ Proper API call

// Developer learns correct pattern automatically
```

---

## Additional Resources

### Internal Documentation
- [Architecture Overview](architecture/guardrails-overview.md) - Complete technical documentation
- [Example Configuration](../examples/CLAUDE.md) - Production-ready CLAUDE.md template

### External Links
- [Claude Code Official Documentation](https://docs.anthropic.com/claude-code)
- [Codacy Guardrails Integration](https://blog.codacy.com/equipping-claude-code-with-deterministic-security-guardrails)
- [MCP Server Development Guide](https://github.com/anthropics/anthropic-mcp-server)

### Tools & Integrations
- **Security Scanning**: Codacy, Trivy, Snyk
- **Code Quality**: ESLint, Prettier, SonarQube
- **Compliance**: Custom MCP servers for org-specific rules
- **Monitoring**: Governance dashboard, compliance API

---

## FAQ

**Q: Will guardrails slow down development?**
A: No - most corrections happen automatically in milliseconds. Developers receive clean, compliant code without delays.

**Q: Can developers override guardrails?**
A: Yes, with proper approval. WARNING-level rules can be overridden by team leads. BLOCKING-level rules require architecture team approval via documented exception process.

**Q: How do we update guardrails without breaking workflows?**
A: Changes to central configuration propagate gradually. Always test with a pilot team first and monitor impact via the governance dashboard.

**Q: What happens when Claude can't auto-correct an issue?**
A: Claude explains the issue, references the relevant policy, and suggests compliant alternatives. Developers work with Claude iteratively to find a solution.

**Q: Do guardrails work with all programming languages?**
A: Yes - security and architecture guardrails are language-agnostic. Code quality enforcement may require language-specific tools (ESLint for JS, Black for Python, etc.).

**Q: Can we track which developer used Claude?**
A: Yes - the audit trail includes user identity, timestamp, actions taken, files modified, and guardrails triggered.

---

## Contributing

This documentation is maintained by the Architecture & Platform Engineering team.

**Have feedback or suggestions?**
- Architecture Team: architecture@example.com
- Security Team: security@example.com
- Slack Channel: #claude-code-governance

**Found an issue with the documentation?**
Please submit a pull request or create an issue in the repository.

---

## Version History

- **v1.0** (2026-01-14): Initial documentation release
  - Main governance diagram
  - Workflow sequence diagram
  - Executive summary diagram
  - Comprehensive overview document
  - Example CLAUDE.md configuration

---

## License

This documentation is proprietary to [Your Organization] and intended for internal use only.

For questions about licensing or external sharing, contact the Architecture team.
