# AQX Characters launch checklist

- [ ] Point `characters.alqurmanix.com` to this repository.
- [ ] Preserve the root path for the separately built main interface.
- [ ] Configure AQX Identity login handoff to return to the requested character URL.
- [ ] Confirm Supabase Auth session and `aqx_session_token` are present after central login.
- [ ] Verify the deployed HTTPS origin is allowed by the API CORS policy.
- [ ] Test create/update/publish/unpublish/archive/restore/delete/media upload against production.
- [ ] Test expired, missing, restricted, and rate-limited sessions.
- [ ] Verify all 200 character routes resolve.
