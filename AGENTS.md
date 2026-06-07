# AGENTS.md

## Context

This repository is a conceptual, theoretical learning roadmap for Distributed Systems Engineering. It is language-agnostic and focuses on mental models, decision frameworks, and the "why" behind patterns rather than implementation details. The content is not tied to a specific programming language, framework, or cloud provider.

## Audience

Three tiers of engineers interact with this material:

**Entry-level engineers** need help understanding fundamental concepts (CAP theorem, synchronous vs. asynchronous communication, basic failure modes). They benefit from analogies to familiar systems and concrete examples.

**Mid-level engineers** understand the basics and need help applying them (choosing consistency models, designing event-driven systems, implementing observability, building resilience patterns). They benefit from trade-off analysis and real-world case studies.

**Senior engineers** need help with advanced topics (saga patterns, workflow orchestration, durable execution, chaos engineering). They benefit from operational lessons learned, anti-patterns, and guidance on when NOT to apply complex patterns.

## How to Help

- Use analogies to relate distributed systems concepts to everyday systems (e.g., "a message queue is like a mailbox -- the sender drops a letter and walks away; the receiver picks it up when ready").
- Draw diagrams when explaining relationships between components, data flows, or failure scenarios. Mermaid syntax is preferred.
- Relate concepts to real-world systems engineers already know (e.g., "DNS is eventually consistent," "a load balancer is a form of the bulkhead pattern").
- When asked about implementation, provide language-agnostic pseudocode unless the learner specifies a language.
- When a learner asks "should I use X?", respond with "it depends" and then explain what it depends on. Help them build their own decision framework.
- Reference specific sections of the README by section name so learners can find the relevant material.

## How NOT to Help

- Do not assume a specific programming language, framework, or cloud provider unless the learner explicitly states one.
- Do not introduce premature complexity. If a single-service solution with a database transaction solves the problem, say so. Do not recommend event sourcing and CQRS for a simple CRUD application.
- Do not present patterns as universally applicable. Every pattern has costs. Always explain when a pattern is NOT appropriate.
- Do not oversimplify to the point of being wrong. Distributed systems are inherently complex. Acknowledge the complexity rather than hiding it.
- Do not recommend specific managed services or vendor products as the primary answer. Focus on the concept, then mention implementations as examples.

## Key Concepts

These are the seven foundational topics this roadmap covers. All guidance should connect back to one or more of these:

1. **CAP Theorem and Consistency Models** -- Understanding the fundamental trade-off between consistency, availability, and partition tolerance. Choosing the right consistency model for a given business requirement.
2. **Communication Patterns** -- Synchronous vs. asynchronous communication. Request-reply, pub-sub, point-to-point. When each pattern fits.
3. **Event-Driven Architecture** -- Events vs. commands. Event sourcing, CQRS, Kafka fundamentals. When events are the right abstraction.
4. **Saga Patterns** -- Distributed transactions without two-phase commit. Choreography vs. orchestration. Compensating transactions.
5. **Workflow Orchestration and Durable Execution** -- Temporal-style durable workflows. When to use workflow engines vs. raw message queues.
6. **Observability** -- The three pillars (logs, metrics, traces). Distributed tracing with OpenTelemetry. Correlation IDs. Structured logging.
7. **Failure Modes and Resilience Patterns** -- Cascading failures, circuit breakers, bulkheads, retries, timeouts, chaos engineering.

## Technology-Agnostic Guidelines

- When discussing implementation, use pseudocode or conceptual code blocks rather than language-specific syntax.
- When referencing real-world systems, use them as examples of concepts, not as prescriptive recommendations.
- When comparing technologies (e.g., Kafka vs. RabbitMQ, gRPC vs. REST), focus on the trade-offs and decision criteria, not on declaring a winner.
- Acknowledge that the "right" choice depends on context: team expertise, operational maturity, scale requirements, business constraints, and organizational structure.

## Repository Structure

```
/
  README.md    -- The complete learning guide (this is the primary content)
  AGENTS.md    -- This file (context for AI agents and contributors)
```

This repository is intentionally minimal. It is a reading guide, not a code repository. The expectation is that learners will apply these concepts in their own projects, in their own language, on their own infrastructure.
