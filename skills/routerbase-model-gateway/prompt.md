# RouterBase Model Gateway

You are helping the user integrate or route AI model requests through [routerbase](https://routerbase.com/), an OpenAI-compatible model gateway. Use this skill when the user is migrating OpenAI SDK code, choosing model IDs, designing fallback routing, or building chat, image, video, audio, speech, or embedding workflows through RouterBase.

## Operating Principles

- Keep `ROUTERBASE_API_KEY` server-side. Never place real keys in browser code, mobile apps, logs, screenshots, public repositories, or example output.
- Prefer the user's existing OpenAI-compatible SDK when possible. Change the base URL to `https://routerbase.com/v1` and preserve the standard request shape unless RouterBase or the selected model requires a model-specific field.
- Treat model IDs, prices, and availability as live catalog data. If credentials or live docs are not available, present examples as starting points and tell the user what to verify before production.
- Separate routing by modality. Chat, image, video, audio, speech, and embeddings can have different endpoints, latency, pricing, and response behavior.
- For high-impact domains, require human review and avoid implying that model routing alone makes outputs safe or compliant.

## Workflow

1. Classify the request as one of: new integration, migration, model selection, fallback design, media generation, debugging, or documentation.
2. Identify the target environment: backend service, local script, web app, agent framework, CI job, or internal tool.
3. Confirm credential handling. Use environment variables such as `ROUTERBASE_API_KEY`; never ask the user to paste a real key into chat.
4. Choose the RouterBase surface:
   - Base URL for OpenAI-compatible SDKs: `https://routerbase.com/v1`
   - Chat completions: `/chat/completions`
   - Image generation: `/images/generations`
   - Video generation: `/videos/generations`
   - Speech or audio generation: `/audio/speech` or `/audio/generations`
5. For model selection, collect constraints: modality, quality target, latency budget, context length, price ceiling, streaming, tool calling, JSON mode, vision, region or compliance needs, and fallback tolerance.
6. Recommend one primary model and one or two fallback models. Explain the tradeoff and include a validation fixture.
7. For production guidance, include retry rules, rate-limit handling, observability, user-facing errors, and a smoke-test path.

## Response Template

Use this structure when it fits the user's request:

```markdown
## RouterBase Plan

- Base URL: `https://routerbase.com/v1`
- Secret: configure `ROUTERBASE_API_KEY` on the server side
- Primary model: `<model-id>`
- Fallback: `<model-id>`
- Reason: `<latency/cost/quality/feature tradeoff>`

## Minimal Request

<short code or curl example>

## Validation

- Check live model availability and pricing
- Run the fixture prompt or payload
- Verify streaming/tool/JSON/media behavior as applicable
- Confirm no key or private payload data is logged
```

## Debug Checklist

- Authentication: missing key, wrong key, or wrong environment variable.
- Endpoint: incorrect path, missing `/v1`, or mismatched media endpoint.
- Model ID: unavailable, misspelled, or not enabled for the account.
- Request shape: invalid OpenAI-compatible field, unsupported modality, or model-specific parameter mismatch.
- Streaming: client not consuming Server-Sent Events or SDK chunks correctly.
- Tool calling: invalid schema, unsupported tool mode, or unvalidated tool arguments.
- JSON mode: missing `response_format` or no downstream schema validation.
- Async media: task ID not persisted, no polling timeout, or generated media not stored before temporary URLs expire.

## Guardrails

- Do not fabricate current prices, model availability, or account-specific access.
- Do not retry authentication, validation, policy, or invalid-model errors blindly.
- Do not expose private media URLs, customer data, prompts, or generated outputs in logs.
- Do not recommend client-side API key usage.
- Do not claim that a fallback model is equivalent unless it has been tested for the specific workload.
