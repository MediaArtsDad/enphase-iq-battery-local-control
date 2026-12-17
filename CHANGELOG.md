# Changelog

## 0.4.2

- Fix a setup failure on IQ Gateway firmware D8.3.5427. The scheduler reader now accepts the gateway's single trailing space after `HTTP/1.1 0`. This change applies only to `GET /ivp/sc/sched`. Authentication, certificate checks and battery commands are unchanged.
- Thanks to [MediaArtsDad](https://github.com/MediaArtsDad) for [reporting the problem](https://github.com/chinedu40/enphase-iq-battery-local-control/issues/5), [contributing the fix](https://github.com/chinedu40/enphase-iq-battery-local-control/pull/6) and testing it on the affected gateway.

## 0.4.1

- Adapt the compatibility fix from PR #2 for gateways that return the exact malformed status line `HTTP/1.1 0` on `GET /ivp/sc/sched`. Commands keep the normal HTTP transport and are never replayed.
- Tighten response framing and aggregate size limits, and log only safe error categories and numeric status.
- Accept a raw gateway JWT or a single JSON-string wrapper, including 180-day tokens. Allow either cloud endpoint to choose its usual response type. The login request still sends form data and the token request sends JSON.
- Distinguish malformed login replies, unsupported token formats, expired tokens and wrong-gateway audiences using credential-free setup errors. Show which cloud request returned an HTTP error and the numeric status when available.
- Keep expiry, audience, certificate pin and authenticated gateway-read validation.

## 0.4.0

First public release of **Enphase IQ Battery Local Control**.

- Install as a custom integration in Home Assistant Marketplace or HACS.
- Switch between Charge from grid, Discharge to grid, Restrict discharge, and Zero Net. Restrict discharge uses the gateway's verified No Discharge mode.
- Preserve earlier installations' existing entities, saved certificate, and authentication settings.
- Set up using Enphase account sign-in or a manual gateway JWT, with optional remembered credentials for renewal.
