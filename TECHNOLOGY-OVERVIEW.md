# Matecat Technology Stack Overview

## Introduction

This document provides a comprehensive overview of the technologies used in **Matecat**, an enterprise-level, web-based Computer-Assisted Translation (CAT) tool. The analysis is based on the project's source code, configuration files, and dependency manifests.

---

## Table of Contents

1. [Core Architecture](#core-architecture)
2. [Backend Technologies](#backend-technologies)
3. [Frontend Technologies](#frontend-technologies)
4. [Infrastructure & DevOps](#infrastructure--devops)
5. [File Structure](#file-structure)
6. [Key Architectural Features](#key-architectural-features)
7. [Notable Technology Choices](#notable-technology-choices)

---

## Core Architecture

- **Full-stack web application** with PHP backend and React-based frontend
- **MVC (Model-View-Controller)** pattern
- **Modular plugin system** with dedicated plugins directory

---

## Backend Technologies

### Language & Runtime
- **PHP 8.3+** – Primary backend language
- **Composer** – PHP dependency manager

### Web Framework & Routing
- **Klein PHP** (v3.2+) – Lightweight routing framework (custom fork: `matecat/klein`)
- **Custom Router** (`router.php`) – Entry point handling all requests
- **PHPTAL** – Template engine for PHP (XML-based templating)

### Database & Storage
- **MySQL** – Primary relational database (via PDO)
- **Redis** – Caching and session storage (Predis client v3)
- **Elasticsearch 8.x** – Search functionality
- **Amazon S3** – File storage (via `matecat/simple-s3`)
- **Local filesystem** – Alternative storage option

### Messaging & Real-time
- **Apache ActiveMQ** – Message queue/broker (STOMP protocol via `stomp-php`)
- **Socket.IO** – Real-time communication (client: `socket.io-client` v4.8.1)
- **Server-Sent Events (SSE)** – For real-time updates

### Authentication & Security
- **OAuth 2.0** – Multiple providers:
  - Facebook (`league/oauth2-facebook`)
  - GitHub (`league/oauth2-github`)
  - LinkedIn (`league/oauth2-linkedin`)
  - Microsoft (`untt/oauth2-microsoft`)
- **JWT & Session-based auth** – PHP session management
- **CSP (Content Security Policy)** – Security headers
- **CORS** – Cross-origin resource sharing

### API Integrations
- **Google APIs** (`google/apiclient` v2) – Drive, Translate, etc.
- **DeepL** (`deeplcom/deepl-php`) – Machine translation
- **OpenAI** (`orhanerday/open-ai`) – GPT models
- **Google Gemini** (`google-gemini-php/client`) – AI integration
- **AWS SDK** – S3, EC2, and other AWS services
- **PHPMailer** – Email sending

### Background Processing
- **Daemons** – Long-running PHP processes for:
  - Translation memory analysis (`TmAnalysis.php`)
  - Fast analysis (`FastAnalysis.php`)
- **Queue workers** – ActiveMQ-based task processing

### Logging & Monitoring
- **Monolog** v3 – Structured logging
- **Sentry** – Error tracking (via `@sentry/vite-plugin`)

---

## Frontend Technologies

### Framework & Libraries
- **React 18** – Primary UI framework
- **Flux** v4 – State management architecture
- **Immutable.js** v5 – Immutable data structures
- **Draft.js** v0.11 – Rich text editing (for translation editor)
- **jQuery** v3.7 – Legacy DOM manipulation

### Build System
- **Vite 8** – Modern build tool (replaced Webpack)
  - Uses **Rolldown** as bundler (Vite 8+)
  - **OXC** (Oxygen Compiler) for transpilation
  - **LightningCSS** – CSS processing
- **Sass** – CSS preprocessor
- **ESLint** – JavaScript linting
- **Stylelint** – CSS linting
- **Prettier** – Code formatting

### Testing
- **Jest 30** – JavaScript test framework
- **Testing Library** – React component testing:
  - `@testing-library/react`
  - `@testing-library/dom`
  - `@testing-library/user-event`
- **MSW (Mock Service Worker)** – API mocking
- **PHPUnit 12** – PHP unit testing
- **Infection** – Mutation testing for PHP
- **PHPMD** – Mess detector
- **PHPStan** – Static analysis

### UI Components & Utilities
- **Radix UI** – Accessible UI primitives:
  - `@radix-ui/react-dropdown-menu`
  - `@radix-ui/react-popover`
- **React Datepicker** – Date selection
- **React Joyride** – Onboarding tours
- **React Tagsinput** – Tag input component
- **React Mentions** – @mentions support
- **React Virtual** – Virtualized lists
- **React Hook Form** – Form management
- **React Hotkeys Hook** – Keyboard shortcuts
- **React Transition Group** – Animations
- **Moment.js** – Date/time handling
- **Lodash** – Utility functions
- **CryptoJS** – Cryptography
- **FileSaver.js** – File downloads
- **js-cookie** – Cookie management
- **UUID** – Unique identifier generation
- **Platform.js** – Platform/OS detection
- **XSS** – XSS prevention library

### State Management
- **Custom Flux implementation** – Action/Store pattern
- **React Context** – For shared state
- **Multiple specialized stores** (in `/public/js/stores/`)

---

## Infrastructure & DevOps

### Containerization & Deployment
- **Docker** – Containerization
- **GitHub Actions** – CI/CD pipelines:
  - PHP & JavaScript testing
  - Docker image building
  - AWS deployment
- **AWS** – Cloud infrastructure:
  - EC2, S3, RDS
  - eu-central-1 region

### Development Tools
- **Husky** – Git hooks
- **Lint-staged** – Pre-commit linting
- **Madge** – Circular dependency detection
- **Web Streams Polyfill** – Browser compatibility
- **WhatWG Fetch** – Fetch API polyfill

### Code Quality
- **ESLint plugins**:
  - `eslint-plugin-react`
  - `eslint-plugin-react-hooks`
  - `eslint-plugin-jest`
  - `eslint-plugin-testing-library`
  - `eslint-plugin-import`
- **Stylelint** with SCSS support
- **Prettier** with custom config

### Git Workflow
- **Branch protection** – PR checks via GitHub Actions
- **Renovate** – Dependency updates (configured via `renovate.json`)

---

## File Structure

```
/home/dav/git/matecat/
├── lib/                    # PHP backend code
│   ├── Controller/          # MVC controllers
│   ├── Model/               # Data models & business logic
│   ├── View/                # PHPTAL templates
│   ├── Utils/               # Utility classes
│   └── Bootstrap.php        # Application bootstrap
├── public/                 # Frontend assets
│   ├── js/                  # React components & JavaScript
│   │   ├── actions/         # Flux actions
│   │   ├── components/      # React components
│   │   ├── stores/          # Flux stores
│   │   ├── pages/           # Page-level components
│   │   ├── api/             # API client
│   │   └── utils/           # Frontend utilities
│   ├── css/                 # Styles (Sass)
│   ├── vite-entries/        # Vite entry points
│   └── build/               # Compiled assets
├── inc/                    # Configuration files
│   └── config.ini           # Environment configurations
├── daemons/                # Background processes
├── plugins/                # Plugin system
├── tests/                  # PHP tests
└── .github/workflows/      # CI/CD pipelines
```

---

## Key Architectural Features

1. **Modular Plugin System** – Plugins can extend functionality via dedicated entry points
2. **Multi-entry Build** – Vite builds different JS bundles for different pages (cattool, dashboard, upload, etc.)
3. **Hybrid Rendering** – PHP templates with React components mounted at specific points
4. **Real-time Collaboration** – Socket.IO and SSE for live updates
5. **Translation Memory** – Core feature using Elasticsearch for fast lookups
6. **Multi-domain Support** – Configurable for different environments (dev, staging, production)
7. **Internationalization** – Built-in locale support with `format-message` library

---

## Notable Technology Choices

- **Vite 8 with Rolldown** – Recently migrated from Webpack for faster builds
- **Draft.js** – Used for the translation editor (though v0.11 is older)
- **Flux over Redux** – Custom Flux implementation for state management
- **PHPTAL** – XML-based templating (uncommon, provides XSS protection)
- **ActiveMQ** – Enterprise-grade message broker
- **Custom Task Runner** – Background processing via daemons

---

## Version Information

| Component | Version |
|-----------|---------|
| PHP | 8.3+ |
| React | 18.0.0 |
| Vite | 8.0.9 |
| Composer | 2.x |
| Node.js | Current (via nvm) |
| MySQL | 5.7+ |
| Redis | 6.x+ |
| Elasticsearch | 8.x |

---

## Summary

Matecat is a sophisticated, enterprise-grade CAT tool that combines:

- **Modern frontend**: React 18, Vite 8, TypeScript-ready
- **Robust backend**: PHP 8.3, custom MVC, Klein routing
- **Scalable infrastructure**: ActiveMQ, Redis, Elasticsearch, S3
- **Real-time features**: Socket.IO, SSE, ActiveMQ
- **Comprehensive testing**: Jest, PHPUnit, Infection, PHPStan
- **Enterprise integrations**: OAuth, Google APIs, DeepL, OpenAI, Gemini

The architecture is designed for **scalability**, **collaboration**, and **high performance** in translation workflows, with a strong emphasis on real-time features and integration with machine translation providers.
