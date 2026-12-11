# ADR055: Use Solid Queue for sending webhooks

Date: 2026-12-11

## Status

Accepted

## Context

For the webhooks feature we will need to make HTTPS requests to endpoints provided by form creators when a form is submitted. Requests are expected to occasionally fail, so we need a retry mechanism with a backoff.

We need to allow for webhook consumer endpoints to take a small amount of time to respond to these requests, and we don't want this to interfere with other submission deliveries.

We want to be alerted if a submission has not successfully been delivered after a certain number of attempts, so that we can investigate failures.

## Decision

We will use Solid Queue and Active Job to send webhooks, in the same way as we do for other delivery methods (email, S3).

Active Job has a built-in mechanism to retry failed jobs with a backoff.

We don't need to change anything significant about our delivery data model to accommodate the new delivery type.

Solid Queue workers can be configured to only process jobs from specific queues. Initially, webhooks will be processed by our existing workers alongside other delivery methods. When webhook usage increases, or if slow-responding endpoints start to delay other deliveries, we will run separate workers for webhooks so that they can't affect other delivery methods.

We have existing alerts to catch failed job executions and delays with sending submissions. This alerting can be used to cover webhooks too.

## Consequences

- No new infrastructure or services are needed initially.
- Webhooks use the same retry, monitoring and alerting approach as other delivery methods.
- Initially, webhook deliveries will share workers with other delivery methods, so a high volume of webhooks or slow endpoints could delay other deliveries.
- We will need to deploy separate Solid Queue worker task definitions for webhooks when usage increases.
- We will need to run additional ECS tasks as webhook usage increases.
