# Classpace Technology Stack 

This document outlines the technology stack for Classpace, built on a customized fork of the SkyOffice open-source project.

---

## Frontend Stack

- React (with TypeScript)
- Redux Toolkit for state management
- Phaser 3 for canvas-based real-time interactions
- Vite as build tool
- Tailwind CSS for styling
- PeerJS (WebRTC) for proximity audio/video communication
- Colyseus Client for multiplayer room sync
- Socket.IO for additional real-time events
- React Router for routing
- React Hook Form for form handling
- Framer Motion for animations
- Jest and React Testing Library for testing

---

## Backend Stack

- Node.js with Express.js
- Colyseus for real-time multiplayer state management
- JWT Authentication with Refresh Tokens
- OAuth 2.0 (Google, Facebook)
- PostgreSQL with Prisma ORM
- Redis with BullMQ for background jobs
- PeerJS Server for WebRTC signaling
- Node Schedule for scheduled tasks
- SendGrid for transactional emails
- Winston, Prometheus, and Grafana for logging and monitoring

---

## DevOps & Infrastructure

- AWS ECS for container orchestration
- AWS RDS for relational database hosting
- AWS S3 and CloudFront for asset delivery
- CircleCI for CI/CD pipelines
- Docker for containerization
- Terraform for infrastructure as code
- AWS Secrets Manager for secrets handling
- Route 53 for DNS management

---

## Third-Party Integrations

- Paystack and Stripe for payments
- PostHog for product analytics
- SendGrid for email
- Expo Push API for notifications
- Sentry for error tracking

---

## Development Practices

- Forked from SkyOffice with heavy customization
- Phaser and Colyseus powered game logic
- Monorepo structure with separate client/server
- Enforced code review process
- Continuous deployment pipelines
- Unit, Integration, and E2E testing coverage

---

_Last updated: July 2025_
