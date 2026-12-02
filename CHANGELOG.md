# Changelog

## 3.5.0 (2026-12-03)

Privacy and data minimisation (the v3.4.0 changes) plus form abandonment, in one release. Every change is a config option: `payload: 'full'`, `failedPayload: 'full'`, `piiMode: 'plain'` and `trackAbandon: false` reproduce the v3.3.0 payload apart from the fixes marked *.

### Privacy and payload

- `event` is the first key in every push.
- `piiMode`: `'plain'` (default, as before), `'hashed'` (email and phone only as SHA-256) or `'none'` (no contact data). `'hashed'` waits up to `hashWaitMs` (300 ms) for the hash so an instant submit still gets it.
- `rawFields` accepts an array as an allowlist. In hashed or none mode without one, `ec_raw_fields` keeps only select, radio and checkbox values.
- `formNameField`: a hidden field (`form_name`, or `form_name_sp` as SwipePages names it) pushed as `form_name`. Skipped by the contact-field classifier.
- `failedPayload: 'minimal'` (default): `swipe_form_failed` carries no contact data, hashes or raw fields. Field names and the count stay.
- `payload: 'lean'` (default): no `ec_attribution` object, first-touch detail, `ec_time_to_submit_ms` or `form_url`, debug-only keys only with `debug`, blanks removed.
- Stale keys from an earlier push are cleared before the next push, so one form's data never leaks into another event.
- In hashed and none mode the copy kept for thank-you pages has no plain contact data and lives in sessionStorage only.
- Heartbeat adds `ec_pii_mode` and `ec_abandon`; `status()` lists the new options and per-form abandon state.
- \* API key, secret, access/auth token, CSRF and nonce fields are always stripped. v3.3.0 let an `api_key` field into `ec_raw_fields` and used it as `ec_name` on a form with no name field.
- \* With PII consent denied, all contact keys are stripped. v3.3.0 still sent `ec_postal_code` and the other address keys.

### Form abandonment

- New event `swipe_form_abandon`: a started form left without submitting, on `pagehide`, the tab going hidden or an SPA route change. One per form per page load.
- Payload: form metadata, `ec_abandon_stage` (`before_submit` or `after_error`), `ec_abandon_field`, `ec_fields_completed`, `ec_fields_total`, `ec_form_step` (multi-step forms), `ec_time_on_form_s`. Never field values, contact keys, hashes or raw fields, in any mode.
- Multi-step forms report the active step. Next clicks are not submits; a final-step submit that is still in flight never counts as an abandon.
- A success after the visitor came back to a hidden tab carries `ec_resumed: true`.
- `trackAbandon` (default `true`) and `abandonOnHidden` (default `true`).

### Fixes

- \* K3: SwipePages clears the form (`form.reset()`) and unchecks every input before it sends the lead. v3.3.0 counted unchecked radio buttons as values, so a cleared form never looked empty, and any later read replaced the stored record with a blank one. A thank-you page then pushed `swipe_form_success` with every contact key empty. The values are now captured just before the reset and used after it, and radio buttons count only when one is checked.
- \* `form_cta` is the submit button's label. On multi-step forms v3.3.0 reported the Back button.
- \* Success is also read from SwipePages' own success callback (`success_callback`). The current SwipePages runtime no longer adds `amp-form-submit-success` on non-AMP pages, so v3.3.0 missed in-page thank-you messages and relied on the thank-you URL for redirects. A redirect now fires on the form page, and the thank-you page does not fire it again. A site's own `swipeFormSubmitSuccess` still runs.
- \* K1: a thank-you page only recalls a form that was submitted. v3.3.0 also recalled a form that was only typed into.
- \* K2: `form_url` no longer reaches the dataLayer in lean mode. It stays in `payload: 'full'`.

## 3.3.0 (2026-11-06)

Rebuilt from the universal tracker v3.3.0. Existing event names and keys are unchanged, so current triggers and variables keep working.

- `ec_first_name`, `ec_last_name`, `ec_company`, `ec_street`, `ec_city`, `ec_region`, `ec_postal_code` and `ec_country`
- Phone validation to E.164, with `defaultCountryCode` and `countryCodeField`
- Consent queue: events raised while analytics consent is denied replay when it is granted
- First and last touch attribution with click IDs
- Failure diagnostics: `ec_submit_attempt`, `ec_time_to_submit_s`, `ec_fast_submit`, `ec_failed_fields`
- `strictSuccess` to drop inferred successes
- `rawFields` and `redactFields`. The GTM file now ships `rawFields: false`, so `ec_raw_fields` is off unless you turn it on
- Password, card, SSN and IBAN style field names are always stripped

## 3.0.1

Initial standalone SwipePages release prepared for public GitHub publishing.

### Included

- SwipePages-only confirmation-class-based tracking.
- `swipe_form_success` and `swipe_form_failed` dataLayer events.
- First-interaction event: `ec_form_interaction`.
- Load diagnostic event: `ec_tracker_initialized`.
- Consent detection for Google Consent Mode v2, OneTrust, and Cookiebot.
- `window.EC_FORM_CONSENT_CHECK` override hook.
- PII redaction when PII consent is denied.
- Optional SHA-256 hashing for normalized email and phone values.
- Duplicate success suppression using a 5-minute session dedupe ledger.
- SPA route-change rescanning.
- GTM Custom HTML paste-ready file and raw JavaScript file.

### Privacy hardening

- Debug logging defaults to disabled.
- Dedupe runs after PII redaction.
- Analytics-denied consent prevents event firing and storage writes.
- PII-denied consent redacts both stored and in-memory recall data.

### Fixed before public release

- Corrected heartbeat tracker version reference for the SwipePages standalone.
- Removed `<script>` wrapper from the raw `.js` file.
- Added support for both `wraning` and `warning` Tatsu class spellings.
