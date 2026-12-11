# AI-Powered Social Media Automation using n8n

## Project Overview

An end-to-end, AI-powered social media automation system built using n8n. This project automates video processing, content generation, and publishing across multiple social media platforms.

By simply uploading a video to Google Drive, the workflow automatically processes the video, generates platform-specific content using Google Gemini AI, and publishes it to YouTube, Facebook, and Instagram.

## Key Features

- Automated video detection from Google Drive.
- AI-powered video analysis using Google Gemini.
- Automatic generation of SEO-friendly titles, descriptions, tags, and hashtags.
- Platform-specific content generation.
- Automated YouTube video publishing.
- Automated Facebook video publishing.
- Automated Instagram content publishing.
- Workflow execution and status monitoring.
- Self-hosted automation using Docker.
- Reduced manual effort in content publishing.

## Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow Automation |
| Docker | Self-Hosted Deployment |
| Google Gemini AI | AI Video Analysis and Content Generation |
| Google Drive API | Video Storage and Retrieval |
| YouTube Data API | YouTube Publishing |
| Facebook Graph API | Facebook Publishing |
| Instagram Graph API | Instagram Publishing |
| Google Sheets | Data Management |
| JavaScript | Data Processing and Transformation |
| REST APIs | Platform Integration |

## Workflow Architecture

1. Upload a video to Google Drive.
2. Google Drive Trigger detects the new file.
3. n8n downloads and processes the video.
4. Google Gemini AI analyzes the video.
5. AI generates platform-specific metadata.
6. Generated content is processed and formatted.
7. Videos are automatically published to YouTube, Facebook, and Instagram.
8. Execution status is monitored.

## Installation and Setup

1. Install Docker and set up n8n.
2. Download the workflow JSON file from this repository.
3. Import the JSON file into n8n.
4. Configure the required API credentials.
5. Configure Google Drive and the required social media accounts.
6. Test the workflow.
7. Activate the workflow for automated execution.

## Security and Configuration

Sensitive API keys, access tokens, and personal configuration values must be excluded from the public repository.

Users must configure their own credentials before executing the workflow.

## Project Objectives

- Automate repetitive content publishing tasks.
- Reduce manual intervention.
- Improve content publishing efficiency.
- Demonstrate practical AI and API integration.
- Build a scalable, multi-platform automation solution.

## Future Enhancements

- Cloud-based deployment.
- Automated thumbnail generation.
- Advanced error handling and retry mechanisms.
- Social media analytics dashboard.
- Intelligent content scheduling.
- Support for additional social media platforms.

## Skills Demonstrated

- Workflow Automation
- Artificial Intelligence Integration
- REST API Integration
- JSON Data Processing
- JavaScript
- Docker and Self-Hosting
- Multi-Platform Integration
- Automation System Design
- Debugging and Troubleshooting

## Divyanshu

Developed as an independent portfolio project to demonstrate practical skills in AI-powered automation, API integration, and workflow development.
