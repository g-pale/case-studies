
# Cinema Facts — AI-Powered Content Automation

## Project Overview

A production content automation system that discovers film-related articles, extracts interesting facts using LLMs, and publishes editorially approved content to a Telegram channel.

The system combines automated research with human editorial control.

## My Role

Independent developer and project owner, responsible for workflow architecture, implementation, testing, and infrastructure maintenance.

## Engineering Contributions

- Designed and implemented two independent n8n workflows for content research and scheduled publishing.
- Integrated RSS feeds, content filtering, normalization, and duplicate detection.
- Implemented structured LLM-based fact extraction, JSON validation, and verification of supporting evidence against source text.
- Configured primary and fallback LLM processing.
- Integrated a Telegram-based editorial approval and rejection workflow.
- Implemented queue-based publishing, scheduled delivery of text and image posts, and publication history tracking.

## Workflow Architecture

### Research Workflow

RSS ingestion, content filtering, duplicate detection, LLM extraction, evidence validation, and human editorial review.

### Publisher Workflow

Approved content queue, scheduled Telegram publishing, message ID tracking, and publication history.

The separation of research and publishing prevents unapproved content from being automatically published.

## Current Status

Both workflows are operational in a self-hosted production environment. Editorial approvals, queued content processing, and scheduled Telegram publications have been confirmed in practical use.

Further evidence-first extraction techniques are being evaluated separately from the production workflows.

## Technology Stack

- **Automation:** self-hosted n8n, JavaScript
- **AI:** LLM integration, OpenRouter, structured JSON output
- **Integrations:** RSS, Telegram Bot API
- **Data storage:** SQLite, n8n Data Tables
- **Infrastructure:** Linux VPS, Docker Compose, Caddy

## Repository and Confidentiality

The production workflows and infrastructure configurations are private. This case study describes the system architecture and engineering approach without exposing sensitive data or credentials.
