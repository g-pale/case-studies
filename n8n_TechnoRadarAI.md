
# TechnoRadarAI — AI News Automation

## Project Overview

A production news automation workflow that collects technology and AI-related articles from TechRadar RSS feeds, processes them using LLMs, and publishes Russian-language summaries with images and source links to a Telegram channel.

## My Role

Independent developer and project owner, responsible for workflow development, infrastructure maintenance, troubleshooting, and continuous improvement.

## Engineering Contributions

- Integrated scheduled RSS ingestion and content relevance filtering.
- Implemented duplicate detection to reduce repeated publications.
- Developed an LLM-based processing workflow for translation and summarization.
- Implemented article image extraction and Telegram photo publishing.
- Configured proxy and reverse-proxy support for Telegram connectivity.
- Investigated and resolved publishing errors and improved workflow reliability.

## Workflow Architecture

RSS feeds → Content selection and deduplication → LLM processing → Image extraction → Telegram publishing.

## Current Status

The workflow is operational in a self-hosted n8n environment and publishes content to a live Telegram channel.

Content selection, editorial quality, and delivery reliability are continuously refined.

**Public output:** [TechnoRadarAI](https://t.me/TechnoRadarAI)

## Technology Stack

- **Automation:** self-hosted n8n
- **AI:** LLM APIs, translation and summarization
- **Integrations:** RSS, Telegram Bot API
- **Infrastructure:** Linux VPS, Docker, proxy and reverse proxy

## Repository and Confidentiality

The production workflow is private. This case study describes the automation architecture without disclosing workflow configurations, credentials, or internal infrastructure details.
