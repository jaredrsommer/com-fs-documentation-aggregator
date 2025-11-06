# Repository Overview: com-fs-documentation-aggregator

## Table of Contents
- [Introduction](#introduction)
- [Purpose & Value Proposition](#purpose--value-proposition)
- [Architecture Overview](#architecture-overview)
- [Repository Structure](#repository-structure)
- [Documented Services](#documented-services)
- [Automation System](#automation-system)
- [Technology Stack](#technology-stack)
- [API Design Patterns](#api-design-patterns)
- [Documentation Standards](#documentation-standards)
- [Contributing & Maintenance](#contributing--maintenance)

---

## Introduction

**com-fs-documentation-aggregator** is a centralized documentation hub that automatically collects and maintains README documentation from 38+ backend microservices developed by Sologenic. This meta-repository serves as a single source of truth for all backend service documentation, eliminating the need for developers to navigate multiple repositories to understand the platform's capabilities.

### Key Statistics
- **Total Services Documented:** 38 backend microservices
- **Total Documentation Lines:** 9,420+ lines
- **Update Method:** Automated via GitHub Actions
- **Architecture:** Distributed microservices platform
- **Primary Use Case:** Financial/blockchain operations

---

## Purpose & Value Proposition

### Why This Repository Exists

In a microservices architecture with dozens of independent services, documentation becomes fragmented across multiple repositories. This creates several challenges:

- 🔍 **Discovery Problem:** Developers must know which repositories to search
- 🔄 **Synchronization Issues:** Documentation updates are scattered and hard to track
- 📚 **Knowledge Silos:** No central reference for the entire platform
- ⏰ **Time Waste:** Navigating multiple repos is inefficient

### Solution

This repository solves these problems by:

1. **Centralized Access:** All service documentation in one place
2. **Automated Sync:** GitHub Actions automatically pull updates from source repositories
3. **Version Control:** Full history of documentation changes
4. **Easy Navigation:** Organized directory structure with consistent naming
5. **Always Current:** Webhook-triggered updates ensure documentation stays fresh

---

## Architecture Overview

### System Design

```
┌─────────────────────────────────────────────────────────────┐
│                     Source Repositories                      │
│  (38 individual microservice repos in sologenic/ org)       │
└────────────┬────────────────────────────────────────────────┘
             │
             │ Webhook Trigger on Commit
             │
             ▼
┌─────────────────────────────────────────────────────────────┐
│              GitHub Actions Workflow                         │
│  .github/workflows/docs-rebuild.yml                         │
│                                                              │
│  1. Fetch README from source repo (main or staging)         │
│  2. Update local directory                                  │
│  3. Commit and push changes                                 │
└────────────┬────────────────────────────────────────────────┘
             │
             │ Auto-commit
             │
             ▼
┌─────────────────────────────────────────────────────────────┐
│         Documentation Aggregator Repository                  │
│  com-fs-documentation-aggregator                            │
│                                                              │
│  com-be-{service-name}-service/                             │
│  └── README.md                                              │
└─────────────────────────────────────────────────────────────┘
```

### Workflow Triggers

1. **Automatic:** `repository_dispatch` webhook event when source services update
2. **Manual:** `workflow_dispatch` for on-demand documentation rebuilding

---

## Repository Structure

The repository follows a flat, service-oriented structure with minimal overhead:

```
com-fs-documentation-aggregator/
│
├── .github/
│   └── workflows/
│       └── docs-rebuild.yml          # Main automation workflow
│
├── com-be-admin-account-service/
│   └── README.md
│
├── com-be-admin-asset-service/
│   └── README.md
│
├── com-be-auth-service/
│   └── README.md
│
├── com-be-file-service/
│   └── README.md
│
├── com-be-wallet-service/
│   └── README.md
│
└── ... (38 total service directories)
```

### Design Principles

- **Simplicity:** No build files, no dependencies, just documentation
- **Consistency:** Each service directory contains exactly one README.md
- **Traceability:** Directory names match source repository names
- **Automation-First:** All content is machine-generated and managed

---

## Documented Services

### Service Categories

The 38 documented services are organized into three primary categories:

#### 1. Admin Services (15 services)
Control panel and administrative functions for managing the platform.

| Service | Purpose |
|---------|---------|
| `com-be-admin-account-service` | Account management and administration |
| `com-be-admin-asset-service` | Asset configuration and control |
| `com-be-admin-certificate-service` | Certificate lifecycle management |
| `com-be-admin-comment-service` | Comment moderation and management |
| `com-be-admin-document-service` | Document administration |
| `com-be-admin-feature-flag-service` | Feature flag configuration |
| `com-be-admin-file-service` | File management and moderation |
| `com-be-admin-jurisdiction-service` | Jurisdiction configuration |
| `com-be-admin-jurisdiction-asset-mgmt-service` | Asset jurisdiction mapping |
| `com-be-admin-kyc-document-service` | KYC document review and approval |
| `com-be-admin-minicms-service` | Content management system |
| `com-be-admin-notification-service` | Notification template management |
| `com-be-admin-organization-service` | Organization administration |
| `com-be-admin-smart-contract-management-service` | Smart contract deployment and management |
| `com-be-admin-user-service` | User account administration |

#### 2. User-Facing Services (11 services)
Public-facing microservices for end-user interactions.

| Service | Purpose |
|---------|---------|
| `com-be-asset-service` | Asset information and trading |
| `com-be-auth-service` | Authentication and authorization |
| `com-be-comment-service` | User comments and discussions |
| `com-be-document-service` | Document storage and retrieval |
| `com-be-feature-flag-service` | Feature flag evaluation |
| `com-be-file-service` | File upload and download |
| `com-be-kyc-service` | KYC submission and status |
| `com-be-minicms-service` | Content delivery |
| `com-be-notification-service` | User notifications |
| `com-be-user-service` | User profile management |
| `com-be-wallet-service` | Wallet operations and balances |

#### 3. Infrastructure & Supporting Services (12 services)
Utility and infrastructure services that support the platform.

| Service | Purpose |
|---------|---------|
| `com-be-aed-service` | AED (Application Event Dispatcher) |
| `com-be-alert-service` | System alerts and monitoring |
| `com-be-auth-firebase-service` | Firebase authentication integration |
| `com-be-contact-list-service` | Contact management |
| `com-be-email-send-service` | Email delivery |
| `com-be-email-template-service` | Email template rendering |
| `com-be-holdings-service` | Asset holdings tracking |
| `com-be-open-search-service` | Search functionality |
| `com-be-order-management-service` | Order processing |
| `com-be-record-service` | Record keeping and audit trails |
| `com-be-reference-service` | Reference data management |
| `com-be-update-service` | Real-time updates |

---

## Automation System

### GitHub Actions Workflow

**File:** `.github/workflows/docs-rebuild.yml`

#### Workflow Configuration

```yaml
name: Rebuild and Commit Docs

on:
  workflow_dispatch:              # Manual trigger via GitHub UI
  repository_dispatch:            # Webhook from source repositories
    types: [update-docs]

jobs:
  update-docs:
    runs-on: ubuntu-latest
    permissions:
      contents: write
```

#### Automation Logic

The workflow executes the following steps:

1. **Checkout Documentation Repository**
   ```bash
   git clone com-fs-documentation-aggregator
   ```

2. **Loop Through 38 Source Repositories**
   - Extract repository owner and name
   - Create/update local directory
   - Fetch README from source repository

3. **Branch Fallback Strategy**
   ```bash
   # Try main branch first
   curl https://raw.githubusercontent.com/{org}/{repo}/main/README.md

   # Fallback to staging if main fails
   curl https://raw.githubusercontent.com/{org}/{repo}/staging/README.md
   ```

4. **Error Handling**
   - Remove failed directories
   - Continue processing remaining repositories
   - Report errors in workflow logs

5. **Commit and Push Changes**
   ```bash
   git config user.name "github-actions[bot]"
   git config user.email "github-actions[bot]@users.noreply.github.com"
   git add .
   git commit -m "Auto-rebuild for commit {hash} from {repo}"
   git push
   ```

#### Commit Message Format

```
Auto-rebuild for commit <commit-hash> from <source-repo>
```

Example:
```
Auto-rebuild for commit a4c5b20 from sologenic/com-be-admin-document-service
```

This format provides:
- **Traceability:** Links to specific source commits
- **Attribution:** Identifies which service triggered the update
- **Automation Indicator:** Shows changes are automated

---

## Technology Stack

### Platform Technologies

Based on the documented services, the platform utilizes:

| Category | Technology |
|----------|------------|
| **Cloud Platform** | Google Cloud Platform (GCP) |
| **Cloud Storage** | Google Cloud Storage |
| **Database** | Google Cloud Datastore |
| **API Protocols** | REST (HTTP/JSON), gRPC |
| **Authentication** | Firebase Authentication |
| **Blockchain** | Coreum Network (devnet/testnet/mainnet) |
| **CI/CD** | GitHub Actions |
| **Version Control** | Git, GitHub |

### Integration Patterns

The services integrate through shared models and libraries:

- `com-fs-organization-model` - Organization data structures
- `com-fs-user-model` - User profiles and metadata
- `com-fs-auth-model` - Authentication tokens and sessions
- `com-fs-account-model` - Account management
- `com-fs-document-model` - Document structures
- `com-fs-feature-flag-model` - Feature flag evaluation
- `com-be-http-lib` - HTTP server configuration

---

## API Design Patterns

### Common Patterns Across Services

#### 1. Network Parameter
All services require a `Network` header to specify the target environment:

```bash
Network: mainnet | testnet | devnet
```

#### 2. Organization Scoping
Multi-tenant architecture using organization IDs:

```bash
OrganizationID: <organization-uuid>
```

#### 3. Authentication
Firebase tokens with Bearer prefix:

```bash
Authorization: Bearer:<firebase-token>
```

#### 4. Base64 Query Parameters
Complex query parameters use base64 encoding:

```bash
GET /endpoint?query=base64({"field": "value"})
```

#### 5. Pagination
Standard offset/limit pattern:

```bash
GET /endpoint?offset=0&limit=20
```

Default limit: 20 items per page

#### 6. HTTP Status Codes
- **200:** Success
- **403:** Authentication/authorization failure
- **404:** Resource not found
- **500:** Internal server error

### API Example

From `com-be-file-service/README.md:234`:

```bash
curl -X GET \
  'https://api.example.com/v1/files?offset=0&limit=20' \
  -H 'Authorization: Bearer:<firebase-token>' \
  -H 'Network: mainnet' \
  -H 'OrganizationID: 123e4567-e89b-12d3-a456-426614174000'
```

Response:
```json
{
  "files": [
    {
      "id": "file-123",
      "name": "document.pdf",
      "size": 1024000,
      "uploadedAt": "2025-11-06T10:00:00Z"
    }
  ],
  "total": 42,
  "offset": 0,
  "limit": 20
}
```

---

## Documentation Standards

### README Structure

All service READMEs follow a consistent structure:

1. **Service Overview**
   - Purpose and responsibilities
   - Key features

2. **API Endpoints**
   - Organized by authentication requirement
   - Grouped by functional area

3. **Endpoint Details**
   - HTTP method and path
   - Query parameters
   - Request headers
   - Request body schema
   - Response schema
   - Example curl command
   - Example JSON response

4. **Architecture Notes**
   - Design decisions
   - Constraints and limitations
   - Integration points

5. **Application Parameters**
   - Environment variables
   - Configuration options

6. **Setup Instructions**
   - Deployment requirements
   - Configuration steps

### Documentation Quality Metrics

- **Completeness:** All endpoints documented with examples
- **Consistency:** Uniform formatting across all services
- **Clarity:** Clear descriptions with curl examples
- **Maintainability:** Automatically synced with source repositories

### Example Documentation Patterns

**From various service READMEs:**

- File upload/download with cloud storage integration
- User management with role-based access control
- Document versioning and lifecycle management
- Asset trading with blockchain validation
- KYC processes with document verification
- Multi-language notification systems
- Feature flag evaluation for gradual rollouts
- Smart contract deployment automation

---

## Contributing & Maintenance

### For Documentation Updates

**Do NOT edit documentation files directly in this repository.** All changes must be made in the source service repositories.

#### Process for Updating Documentation:

1. Navigate to the source repository:
   ```
   https://github.com/sologenic/com-be-{service-name}-service
   ```

2. Update the README.md in the source repository

3. Commit and push changes to `main` or `staging` branch

4. The aggregator will automatically sync within minutes via webhook

### Manual Documentation Rebuild

If automatic sync fails or you need immediate update:

1. Navigate to this repository on GitHub
2. Go to **Actions** tab
3. Select **Rebuild and Commit Docs** workflow
4. Click **Run workflow** button
5. Wait for workflow completion (~2-5 minutes)

### Monitoring Automation

Check automation health:

- **Recent Commits:** Should show regular auto-rebuild commits
- **Workflow Runs:** `.github/workflows/docs-rebuild.yml` should have green checkmarks
- **Service Count:** Should maintain 38 service directories

### Troubleshooting

| Issue | Solution |
|-------|----------|
| Missing service documentation | Check source repo has README.md in main/staging branch |
| Outdated documentation | Trigger manual workflow rebuild |
| Workflow failing | Check GitHub Actions logs for specific error |
| Authentication errors | Verify GitHub PAT (Personal Access Token) is valid |

---

## Additional Resources

### Related Repositories

All source repositories follow the pattern:
```
https://github.com/sologenic/com-be-{service-name}-service
```

### Blockchain Integration

Services interact with Coreum blockchain:
- **Mainnet:** Production environment
- **Testnet:** Testing environment
- **Devnet:** Development environment

### Cloud Platform

Services hosted on Google Cloud Platform:
- **Region:** (Refer to individual service documentation)
- **Storage:** Google Cloud Storage with TTL-based cleanup
- **Database:** Google Cloud Datastore for persistence

---

## Conclusion

The **com-fs-documentation-aggregator** repository represents a best practice in microservices documentation management. By automating the aggregation of documentation from dozens of services, it provides:

✅ **Single Source of Truth:** One place for all backend documentation
✅ **Always Up-to-Date:** Automatic synchronization via webhooks
✅ **Developer Productivity:** Fast documentation discovery
✅ **Version Control:** Full history of documentation changes
✅ **Zero Maintenance:** Fully automated pipeline

This approach scales efficiently as new services are added and ensures documentation never becomes stale or forgotten.

---

**Generated:** 2025-11-06
**Total Services:** 38
**Total Documentation:** 9,420+ lines
**Automation:** GitHub Actions
