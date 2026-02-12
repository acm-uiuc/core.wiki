The ACM @ UIUC Core Platform is a comprehensive management system that supports the operations of ACM @ UIUC. This wiki provides a high-level overview of the system architecture, key components, and functionality.

Core's primary development goal is to make it easier to develop ACM @ UIUC internal functionality without having to go through the scaffolding and work of writing a brand new API. We aim to abstract away as much of the implementation details (hosting, authentication/authorization) from individual developers as possible so they can focus on the business logic. These API routes are then called by various frontend services.

The API is notably called by services such as:
- The ACM website: https://github.com/acm-uiuc/website
- Digital Signage application: https://github.com/acm-uiuc/digital-signage
- RSVP system: https://github.com/acm-uiuc/rsvp

## API Documentation
View the API documentation [here](https://core.acm.illinois.edu/docs). The OpenAPI specification file can be found [here](https://core.acm.illinois.edu/docs/openapi.json).

## System Architecture

The Core Platform follows a modern serverless architecture leveraging multiple AWS services:

- **Backend API**: Node.js serverless API built with Fastify
- **Frontend UI**: React Vite application with Mantine component library
- **Data Storage**: DynamoDB for persistence
- **Infrastructure**: Terraform for infrastructure as code, CloudFront CDN to optimize performance

### AWS Services Used

The platform utilizes several AWS services that work together:

- **Lambda**: Hosts the core API and background processing functions
- **DynamoDB**: Stores data for events, memberships, user roles, etc.
- **SQS**: Handles asynchronous processing (ticket purchase notifications, membership provisioning)
- **CloudFront**: Serves frontend assets and provides caching for static files and events
- **S3**: Stores static frontend files
- **SSM Parameter Store**: Secures API keys and credentials
- **Kinesis Firehose**: Archives expiring data from DynamoDB

## Core Functionality

The platform provides several key features:

1. **Event Management**: Create, update, and list ACM events
2. **RSVP Management**: View and manage the RSVP cycle for ACM events
3. **IAM (Identity and Access Management)**: Manage users, groups, and roles
4. **Ticketing and Merchandise**: Process event tickets and merchandise sales
5. **Membership Management**: Track ACM memberships and generate passes
6. **Stripe Integration**: Handle payments and invoice generation
7. **Link Shortening**: Org and ACM-managed link shortener via the acm.gg domain

## Repository Structure

```
core/
├── terraform/                # Terraform infrastructure as code
│   ├── envs/                 # Environment-specific configurations
│   │   ├── qa/               # QA environment
│   │   └── prod/             # Production environment
│   └── modules/              # Reusable Terraform modules
│
├── src/                      # Source code directory
│   ├── api/                  # Backend API code
│   │   ├── functions/        # Core business logic organized by domain
│   │   ├── plugins/          # Fastify plugins for auth, validation, etc.
│   │   ├── routes/           # API route definitions and handlers
│   │   ├── sqs/              # SQS message handlers for async processing
│   │   ├── resources/        # Static resources used by the API
│   │   └── lambda.ts         # Lambda entry point
│   │
│   ├── common/               # Shared code between frontend and backend
│   │   ├── errors/           # Error definitions and handling
│   │   ├── policies/         # IAM policy definitions
│   │   ├── types/            # Shared TypeScript type definitions
│   │   ├── config.ts         # Configuration constants
│   │   ├── roles.ts          # Role definitions
│   │   └── utils.ts          # Shared utility functions
│   │
│   ├── ui/                   # Frontend React application
│   │   ├── components/       # Reusable React components
│   │   ├── pages/            # React page components organized by feature
│   │   ├── util/             # Frontend utility functions
│   │   └── Router.tsx        # Frontend routing configuration
│   │
│   ├── archival/             # DynamoDB data archival Lambda
│   │
│   └── linkryEdgeFunction/   # CloudFront edge function for link shortener
│
├── tests/                    # Test suites
│   ├── unit/                 # Unit tests
│   ├── live/                 # Live integration tests (run against QA)
│   ├── e2e/                  # End-to-end Playwright tests
│   └── common/               # Shared test utilities
│
├── Makefile                  # Build and deployment commands
└── package.json              # Yarn workspaces root
```


## Some Lore
Did you know that the Core API started life as the Events API? The original goal was to make an API to show ACM events on various platforms. If you look in the codebase, you may find some hints of that! How far we've come since then...
