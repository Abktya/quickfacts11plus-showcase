# 11+ Quick Facts 🧠

> iOS flashcard app for UK 11+ exam preparation — 551 active flashcards covering maths, verbal reasoning, and non-verbal reasoning.

## About this repository

This is a portfolio showcase for a commercial product. The application source is private. The documentation describes the product, architecture and my engineering contribution.

## Overview

An iOS app in development helping UK children prepare for the 11+ exam through rapid-recall flashcards with step-by-step worked solutions. Built end-to-end as a solo engineer using AI-assisted development throughout, sharing infrastructure with the [11+ Vocabulary Practice](https://github.com/Abktya/11plus-vocabulary-practice-showcase) app.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Mobile | React Native (Expo) |
| Backend | Django REST Framework |
| Database | PostgreSQL |
| Async tasks | Celery + Redis (separate web/celery/beat systemd services) |
| Build | EAS Build, App Store Connect |
| AI Tools | Claude Code, Claude API, GPT-4o-mini |

## Key Features

- **551 active flashcards** across maths, verbal reasoning, and non-verbal reasoning topics
- **Step-by-step `method` field** — structured worked-solution summaries for every card, generated and pedagogically audited with AI assistance
- **SVG-based question diagrams** — custom-rendered visuals for non-verbal reasoning questions, with automated SVG quality auditing
- **Spaced repetition & quiz modes** — multiple choice and rapid-recall practice sessions
- **Custom Django admin panel** — upgraded for fast content review, SVG previews, and bulk card management
- **Content pipeline** — card generation, pedagogy audits, and quality fixes built as repeatable scripted workflows using Claude API and GPT-4o-mini

## AI-Assisted Development

This project was built using AI coding tools throughout the development lifecycle:

- **Claude Code** — feature development, architecture decisions, debugging
- **Claude API / GPT-4o-mini** — flashcard content generation, pedagogical audits, SVG quality checks
- **Cursor** — refactoring and code completion


## Architecture

```
iOS App (React Native / Expo)
    ↓ HTTPS
Django REST Framework API (self-hosted, Ubuntu)
    ↓
PostgreSQL Database
    ↑
Celery + Redis (async content/audit pipelines)
    ↑
Nginx + Gunicorn + Cloudflare Tunnel
```

## Engineering ownership

I own requirements, application design, implementation and the supporting content infrastructure. The iOS app remains in development. AI tools supported development; I remained responsible for reviewing changes, testing behaviour and operating the product.

## Status

🟢 **In active development** — content pipeline and iOS app under continuous iteration

---
*Built by Ahmet Baktiaya · BKTY LTD · [bktyconsultancy.co.uk](https://bktyconsultancy.co.uk)*
