# AQX Characters — شخصياتي

Independent service repository for the AQX Personalities project.

## Boundaries
- The main application entry/interface is intentionally not included here.
- Character templates are sourced from the existing AQX-Personalities database.
- Authentication uses the existing AQX Identity JWT plus the central AQX session token.
- This repository does not create, refresh, or persist a parallel login/session.

## Runtime
- Static pages are deployed from this repository.
- Shared runtime code lives under `assets/`.
- Each catalog personality has its own standalone route under `characters/<slug>/`.
- The runtime communicates only with the existing `aqx-personalities-api` v5 dispatch endpoint.

## Required browser session
The host AQX sign-in flow must have already established:
- The Supabase Auth access token for the AQX Identity project.
- The central `aqx_session_token` value.

The service checks the central session on every protected API request. If either credential is missing or invalid, the visitor is directed to the AQX Identity login flow; no local substitute session is created.
