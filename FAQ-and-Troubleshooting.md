# FAQ & Troubleshooting

## Is CyberSathi an official cybercrime portal?

No. It is specified as a companion that guides users toward official channels. The current prototype does not submit real complaints.

## Are the tracking numbers and OTP values real?

No. Values visible in the prototype are demo constants.

## Does the current UI use the backend?

No. The prototype and API are in the same workspace but are not currently integrated.

## What should a user do with an uncertain category?

Review or change the category. The product must not auto-file an uncertain classification.

## Where is evidence stored?

The local backend scaffold includes MinIO/S3-compatible storage plumbing and evidence metadata models. The complete upload, OCR, retention, and production security workflow is planned.

## What does a failing `/health` response mean?

The API reports `503` when PostgreSQL, Redis, or MinIO is unavailable and identifies the failing dependency. Check the local Compose services and environment configuration.

## Why are some pages marked `[TODO]` or `[DATA REQUIRED]`?

Those markers identify information that the current repository does not establish, such as the community partner, field-test evidence, approved SDGs, and measured outcomes. They prevent the wiki from presenting assumptions as facts.

## How should a missing official URL be handled?

Do not hard-code an unverified destination into a production workflow. Confirm the current official source and record it in [Data & Resources](Data-and-Resources).
