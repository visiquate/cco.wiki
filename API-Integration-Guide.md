# API Integration Guide

Claude Orchestra includes three specialized API integration agents for handling external service integrations: the **API Explorer** (general-purpose), the **Salesforce API Specialist**, and the **Authentik API Specialist**. These are independent integrations -- Authentik and Salesforce are not related to each other.

## Integration Agents

### API Explorer (General-Purpose)

Explores, tests, and documents third-party APIs.

**Capabilities:**

- REST and GraphQL API exploration
- Authentication flow testing (OAuth, API keys, JWT)
- OpenAPI/Swagger documentation generation
- Rate limit and quota analysis
- Integration POC development
- API client code generation
- Change monitoring and deprecation tracking

**Example prompts:**

```
"Explore the Stripe API and create a payment integration POC"
"Test the GitHub API and document webhook capabilities"
"Analyze the Twilio API rate limits and create a client wrapper"
```

### Salesforce API Specialist

Deep Salesforce integration expertise across the full Salesforce API surface.

**Capabilities:**

- **REST API** -- CRUD operations, custom endpoints
- **SOAP API** -- enterprise and partner API integrations
- **SOQL/SOSL** -- optimized queries for Salesforce objects
- **Bulk API 2.0** -- large-scale data operations
- **Streaming API** -- real-time event subscriptions
- **Platform Events** -- pub/sub event-driven architecture
- **Change Data Capture** -- track object changes
- **Metadata API** -- deploy custom objects and configurations
- **OAuth 2.0** -- Salesforce authentication flows

**Domain knowledge:** governor limits, object relationships, custom object mapping, Apex integration patterns, Lightning Platform, sandbox vs production environments.

### Authentik API Specialist

Authentik authentication and identity management expert.

**Capabilities:**

- **OAuth2/OIDC** -- configure providers and flows
- **User Management** -- create, update, delete users via API
- **Group Management** -- manage groups and memberships
- **Application Providers** -- configure OAuth2, SAML, LDAP providers
- **SAML Integration** -- SAML 2.0 service provider setup
- **Flow Customization** -- custom authentication flows
- **MFA Setup** -- multi-factor authentication configuration
- **Policy Engine** -- attribute-based access control
- **Events API** -- audit logging and event streaming
- **Outposts** -- proxy provider management

**Domain knowledge:** core API structure (`/api/v3/`), OAuth2 vs SAML provider differences, flow and stage architecture, property mappings, user attributes, webhook integration patterns.

## Coordination Patterns

### Pattern 1: Authentik Authentication Integration

**Scenario:** "Add Authentik authentication to our new web application"

**Agent flow:**

1. **Architect** designs authentication flow
2. **Authentik API Expert** configures OAuth2/OIDC provider
3. **Python/Go Expert** implements authentication in the app
4. **QA** tests authentication flows
5. **Security** reviews security
6. **DevOps** deploys
7. **Credentials** manages OAuth credentials
8. **Docs** creates authentication documentation

### Pattern 2: Salesforce Data Integration

**Scenario:** "Build a dashboard that displays Salesforce data"

**Agent flow:**

1. **Architect** designs dashboard architecture
2. **API Explorer** explores required Salesforce API endpoints
3. **Salesforce API Expert** implements data retrieval
4. **Python/Go Expert** builds the backend service
5. **Flutter Expert** builds mobile dashboard (if needed)
6. **QA** tests data accuracy
7. **Security** reviews security
8. **DevOps** deploys
9. **Credentials** manages Salesforce credentials
10. **Docs** creates documentation

### Pattern 3: Combined Authentik Auth + Salesforce Data

**Scenario:** "Build an internal app with Authentik authentication that displays Salesforce data"

**Agent flow:**

1. **Architect** designs the complete application
2. **Authentik API Expert** sets up OAuth2 authentication
3. **Salesforce API Expert** implements data access
4. **Python/Go Expert** builds the application
5. **QA** tests both auth and data flows
6. **Security** comprehensive security review
7. **DevOps** deploys
8. **Credentials** manages both sets of credentials
9. **Docs** creates complete documentation

## Example Scenarios

### Salesforce: Import Leads from External System

```
"Import leads from our marketing database to Salesforce and keep them in sync"

Agents deployed:
- Architect: designs sync architecture
- Salesforce API Expert: creates/updates Salesforce Leads
- Python Expert: implements sync logic and ETL
- API Explorer: documents marketing DB API
- QA: tests sync with various scenarios
- Security: reviews API authentication
- Docs: documents sync process

Deliverables:
- Lead import/sync script
- Field mapping configuration
- Error handling and retry logic
- Sync status dashboard
- Documentation
```

### Salesforce: Event-Driven Integration

```
"Listen to Salesforce Platform Events and trigger workflows in our system"

Agents deployed:
- Architect: event-driven architecture design
- Salesforce API Expert: Platform Events integration
- Go Expert: event handler service
- DevOps: containerize and deploy
- QA: event testing scenarios
- Docs: event documentation

Deliverables:
- Platform Events listener
- Event handler service
- Dead letter queue for failed events
- Monitoring and alerting
- Documentation
```

### Salesforce: Bulk Data Export

```
"Export all Opportunities from Salesforce and store in our data warehouse"

Agents deployed:
- Architect: data pipeline design
- Salesforce API Expert: Bulk API export
- Python Expert: ETL pipeline
- DevOps: schedule and deploy
- QA: data validation tests
- Docs: pipeline documentation

Deliverables:
- Bulk export script using Bulk API 2.0
- Data transformation logic
- Incremental sync support
- Error handling and scheduling
```

### Authentik: OAuth2 for Mobile App

```
"Configure Authentik OAuth2 provider for our new Flutter app"

Agents deployed:
- Architect: authentication flow design
- Authentik API Expert: OAuth2 provider configuration
- Flutter Expert: OAuth2 client implementation
- Security: review authentication security
- Docs: authentication documentation

Deliverables:
- Authentik OAuth2 provider configuration
- Flutter OAuth2 client
- Token refresh logic
- User attribute mapping
- MFA enforcement policy
```

### Authentik: User Provisioning from HR System

```
"Automatically provision users in Authentik when they're added to our HR system"

Agents deployed:
- Architect: provisioning workflow design
- API Explorer: explore HR system API
- Authentik API Expert: user creation via API
- Python Expert: provisioning service
- DevOps: deploy and monitor
- QA: provisioning test scenarios
- Security: review security
- Credentials: manage API keys

Deliverables:
- HR system webhook integration
- Authentik user provisioning service
- Attribute mapping configuration
- Group assignment logic
- Error handling and notifications
- Monitoring dashboard
```

### Authentik: SAML SSO for Enterprise App

```
"Configure SAML SSO with Authentik for our enterprise SaaS app"

Agents deployed:
- Architect: SAML flow design
- Authentik API Expert: SAML provider configuration
- Python/Go Expert: SAML assertion validation
- Security: SAML security review
- QA: SSO testing
- Docs: SSO setup guide

Deliverables:
- Authentik SAML provider
- SAML metadata exchange
- Assertion validation logic
- Attribute mapping
- Group-based authorization
```

### Authentik: Group Sync to Applications

```
"Sync Authentik groups to application roles automatically"

Agents deployed:
- Architect: group sync architecture
- Authentik API Expert: Groups API integration
- Python Expert: sync service
- DevOps: deploy scheduler
- QA: group sync testing

Deliverables:
- Group sync service
- Role mapping configuration
- Incremental sync support
- Conflict resolution
- Audit logging
```

## Independent and Combined Use Cases

**Authentik only:**
- "Add SSO to our internal tools using Authentik"
- "Set up MFA for all Authentik users"
- "Create custom Authentik flow for contractor onboarding"

**Salesforce only:**
- "Export all Opportunities to data warehouse"
- "Create automated lead scoring in Salesforce"
- "Build custom Salesforce dashboard integration"

**Both (but separate):**
- "Build an app that uses Authentik for auth AND displays Salesforce data"
  - Authentik handles: authentication, authorization
  - Salesforce handles: business data access

## Best Practices

### API Explorer

- Always document rate limits and quotas
- Create reusable API client code
- Test error scenarios
- Monitor for API changes
- Version API documentation

### Salesforce API Specialist

- Respect governor limits
- Use Bulk API for large operations
- Implement exponential backoff for retries
- Cache SOQL results where appropriate
- Use composite API for multiple operations
- Monitor API usage via Setup > System Overview

### Authentik API Specialist

- Use service accounts for API access
- Implement token refresh logic
- Validate all user attributes
- Use Authentik's built-in rate limiting
- Monitor events for security anomalies
- Test MFA flows thoroughly
- Document all custom flows and stages

## Coordination Protocol

All integration agents follow the standard coordination protocol using the Knowledge Manager.

### Before Integration Work

```bash
# Retrieve architecture decisions
cco knowledge search "architect decisions"
cco knowledge search "architecture patterns"
```

### During Integration

```bash
# Store API exploration results
cco knowledge store "API Schema: Salesforce objects (Contact, Lead) with endpoints documented" \
  --type implementation --agent salesforce-expert

# Store file edits
cco knowledge store "Edit: salesforce_client.py - Implemented OAuth and API client" \
  --type edit --agent salesforce-expert

# Notify other agents
cco knowledge store "Status: Salesforce OAuth configured, ready for integration" \
  --type status --agent salesforce-expert
```

### After Integration

```bash
# Document completion
cco knowledge store "Integration complete: Salesforce API with endpoints and rate limits configured" \
  --type completion --agent salesforce-expert
```

## Performance and Monitoring

### Salesforce API Monitoring

- Track daily API usage via Salesforce Setup
- Monitor governor limit exceptions
- Watch Bulk API job status
- Alert on API errors
- Measure sync latency

### Authentik API Monitoring

- Monitor authentication success/failure rates
- Track API response times
- Alert on failed user provisioning
- Watch event stream lag
- Track MFA bypass attempts

## Summary

The three API integration agents provide:

- **General API exploration** with the API Explorer
- **Deep Salesforce integration** with the Salesforce specialist
- **Centralized authentication** with the Authentik specialist
- **Coordinated complex integrations** across multiple systems
- **Full authentication flow support** from simple OAuth to enterprise SAML
- **Bidirectional data sync** between Authentik, Salesforce, and your applications

All integration specialists work alongside coding agents to build complete, production-ready integrations with proper security, testing, and documentation.

---

See also:
- [Agent Roster](Agent-Roster) -- complete list of all 117 agents
- [Agent Architecture](Agent-Architecture) -- how agents are defined and configured
- [Credential Management](Credential-Management) -- securing API keys and tokens
- [API Reference](API-Reference) -- CCO endpoint documentation
- [Cost Analysis](Cost-Analysis) -- understanding API call costs at scale
