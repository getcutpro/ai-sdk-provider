# Changelog

## 0.3.2 (2027-01-02)

- Updated `@cutpro/sdk` to `^0.7.0`.
- Image bytes passed to `generateImage` are now uploaded through a presigned upload URL (create, upload, complete) instead of a multipart form request. If you use a custom `fetch`, proxy or network allowlist, it must allow that upload URL.

## 0.3.1 (2026-12-31)

- Updated the `@cutpro/sdk` dependency from `^0.5.0` to `^0.6.0`.

## 0.3.0 (2026-12-31)

- Added chat through `generateText` and `streamText` (for example `cutpro("anthropic/claude-sonnet-5-5")`), with tools and structured output where the model supports them.
- Added embeddings through `embed` with `cutpro.embedding(...)`, such as `baai/bge-m3`, using the same API key.
- A failed result download now releases its connection before throwing `DOWNLOAD_FAILED`.

## 0.2.2 (2026-12-31)

- Updated the `@cutpro/sdk` dependency from `^0.1.2` to `^0.4.0`.

## 0.2.1 (2026-12-16)

- No changes to the API or behavior. This release only reformats the README tables and the source code.

## 0.2.0 (2026-11-16)

- Requires Node.js 20.3 or newer; Node 18 is no longer supported.
- Requests to the API now send a `User-Agent: cutpro-ai-sdk/<version>` header. Passing your own `User-Agent` in `headers` replaces it.
- Updated to `@cutpro/sdk` 0.1.2 and `@ai-sdk/provider` 4.0.38.

## 0.1.2 (2026-11-07)

- Identifies itself to the API as `cutpro-ai-sdk/<version>`.

## 0.1.1 (2026-11-06)

- Published from GitHub Actions with npm provenance.

## 0.1.0 (2026-11-06)

- First release for AI SDK 7 (provider specification v4): `cutpro.image()` for `generateImage`, `cutpro.speech()` for `generateSpeech` and `cutpro.video()` for `experimental_generateVideo`.
- Image references and first and last frames from links or bytes; any `POST /generations` field under `providerOptions.cutpro`.
