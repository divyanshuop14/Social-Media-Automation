# AI-Powered Social Media Automation System

## Project Overview

An end-to-end automation system that streamlines video content optimization and publishing across YouTube, Facebook, and Instagram. A single upload to Google Drive initiates an automated pipeline that combines AI-powered video analysis, structured data processing, and platform-specific API integrations.

## Key Features

- Automatic video detection and retrieval from Google Drive.
- AI-powered video analysis using Google Gemini.
- SEO-friendly titles, descriptions, tags, and hashtags.
- Platform-specific metadata generation and automated publishing.
- Execution status monitoring and self-hosted deployment.

## Supported Platforms

| Platform | Capabilities |
|---|---|
| YouTube | Video publishing, titles, descriptions and tags |
| Facebook | Video publishing, titles and hashtags |
| Instagram | Video publishing, captions and hashtags |

## System Architecture

```mermaid
flowchart TD
 A[Google Drive Upload] --> B[Video Detection and Processing]
 B --> C[AI Content Analysis]
 C --> D[Platform-Specific Metadata]
 D --> E[YouTube]
 D --> F[Facebook]
 D --> G[Instagram]
 E --> H[Status Monitoring]
 F --> H
 G --> H
```

## Workflow Visualizations

### Main Automation Workflow

Architecture diagram illustrating video retrieval, AI-powered metadata generation, and platform-specific publishing integrations.

![Main Automation Workflow](Complete%20Workflow%20Automation%20Blueprint.png)

### Execution Status Monitoring

Architecture diagram illustrating scheduled execution monitoring, status processing, and Google Sheets reporting.

![Execution Status Workflow](Execution%20Status%20Workflow%20Infographic.png)

*These diagrams illustrate the system design; they are not screenshots of live executions.*

## Technology Stack

| Technology | Purpose |
|---|---|
| Google Gemini AI | Video analysis and content generation |
| JavaScript and JSON | Data transformation |
| REST APIs | Platform integration |
| Google Drive API | Cloud storage |
| YouTube Data API | Video publishing |
| Meta Graph API | Facebook and Instagram publishing |
| Google Sheets | Data management |
| Docker | Containerized deployment |
| n8n | Workflow orchestration |

## Business Benefits

- Reduces repetitive manual publishing tasks.
- Simplifies multi-platform content distribution.
- Supports consistent content optimization.
- Provides a foundation for scalable marketing automation.

## Installation and Configuration

1. Set up Docker and the n8n runtime.
2. Download and import the workflow JSON.
3. Configure your own API credentials, account identifiers, and Google Drive folder.
4. Test each integration before activating the workflow.
5. Configure status monitoring separately if required.

## Security

Never publish API keys, access tokens, or private configuration values. Configure credentials securely before running the workflow.

## Future Roadmap

- Cloud-based deployment.
- AI-powered thumbnail generation.
- Content scheduling.
- Analytics dashboard.
- Enhanced error handling and retries.

## Skills Demonstrated

AI integration, automation engineering, REST API integration, JavaScript, structured data processing, containerized deployment, and technical troubleshooting.

## Author

**Divyanshu**

Independent portfolio project demonstrating AI-powered automation and API-driven system development.
