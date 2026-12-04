# AQX Characters — شخصياتي

Independent service repository for AQX Personalities.

## Scope and safety
- 200 standalone personality pages live under `characters/<slug>/index.html`.
- The root application entry point is intentionally not created; the main interface is reserved for separate implementation.
- The catalog is sourced from the active AQX-Personalities database templates.
- Authenticated operations use the existing `aqx-personalities-api` v5 and AQX Identity JWT plus the central `aqx_session_token`.
- No parallel login, session, refresh token, or local account is created here.

## Runtime
- Individual page: `/characters/<slug>/`
- Shared runtime: `/assets/character-runtime.js`
- Shared styles: `/assets/character-styles.css`
- Catalog snapshot: `/catalog/characters.json`

## Session contract
The host AQX login flow must establish the Supabase Auth session and central `aqx_session_token` before protected operations. The runtime reads existing browser credentials only and never writes or renews them. Every dispatch is verified by the existing API against AQX Identity.

## Deployment
Deploy this repository to `characters.alqurmanix.com`. Configure the central login handoff to return to the requested character URL after successful sign-in. Do not replace the root main interface from this repository.
