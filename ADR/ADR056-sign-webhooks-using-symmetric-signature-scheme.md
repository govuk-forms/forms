# ADR056: Sign webhooks using symmetric signature scheme

Date: 2026-12-11

## Status

Accepted

## Context

Webhook users will need to be able to verify that the requests they are being sent have come from us. In order to do this, we will need to attach a signature to our webhook requests that proves this. 

There are two signing schemes available, symmetric and asymmetric. 

### Symmetric 

A symmetric signing scheme has both the sender and receiver having a shared secret, which is used to generate an HMAC from parts of the webhook request. 

#### Pros
- Widely used, for example by GitHub and Stripe. 
- GOV.UK Pay uses symmetric signatures, so we can follow their approach when documenting for users how to verify webhooks.
- HMAC-SHA256 is not broken by known quantum attacks
- Keys can be rotated independently of each other, and this is the responsibility of the webhook receiver

#### Cons
- Each separate endpoint requires a new private key which we have to be able to access and share with the form processor
- Form processors will need to keep their private key secure, which we have no control over

### Asymmetric

An asymmetric signing scheme has the sender generating a private/public key pair. Under the [Standard Webhooks Specification](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md), the private key signs the SHA-256 hash of `endpoint_id.msg_id.timestamp.payload` using Ed25519. The receiver verifies the signature using the public key, the endpoint identifier shared when the endpoint was created, and the message identifier, timestamp and payload from the request.

#### Pros
- Form processors do not need to handle any secrets
- We don't need secrets per webhook that are shared between forms-admin and forms-runner

#### Cons
- There isn't widespread library support for creating signatures using asymmetric keys that are not vulnerable to quantum attacks
- Not widely used as it is a more recent scheme
- Rotating the single private key requires all endpoint receivers to use the new public key

### Multiple signing schemes

We will need to sign webhook requests using one of the above schemes, but this does not mean we are excluded from using both schemes simultaneously in the future. We will follow the [Standard Webhooks Specification](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md), which allows for attaching multiple signatures, using different signing schemes.

## Decision

We will use a symmetric signing scheme to generate signatures for webhook requests. 

There isn't widespread library support for asymmetric signing that uses post quantum algorithms, and we want to avoid having to update the scheme imminently to account for this. The algorithm used for symmetric signing is out of scope for PQC migration.

We will follow the [Standard Webhooks Specification](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md) which sends the signature in the `webhook-signature` header. 

The signature will be generated using HMAC-SHA256 from:
- a unique identifier for the webhook message
- the timestamp 
- the payload
- the secret signing key

```
base64(HMAC-SHA256(key=secret, msg="msg_id.timestamp.payload"))
```

## Consequences

- We will store and share secret signing keys with form processors for each webhook endpoint
- Form processors will need to securely handle signing secrets
- The secret signing keys will be shared between forms-admin and forms-runner
