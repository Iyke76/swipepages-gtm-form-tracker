# SwipePages GTM Form Tracker

Outcome-based form tracking for SwipePages forms in Google Tag Manager.

This standalone tracker fires dataLayer events when SwipePages confirms a lead (its own success callback, the AMP success class or a same-domain thank-you page) or shows a visible Tatsu validation warning. It is built for GTM, GA4, server-side GTM, Meta CAPI, and Google Enhanced Conversions workflows where button-click tracking is too noisy.

## Why this exists

Most form tracking is wired to a submit button click or a thank-you page view.

Click tracking counts validation failures, repeated clicks, and rage clicks. Thank-you-page tracking can count refreshes, direct visits, and bookmarked URLs. This script watches SwipePages' actual form state so the dataLayer event is closer to a real form outcome.

## Files

| File | Use case |
| --- | --- |
| `swipepages-form-tracker.js` | Raw JavaScript for GitHub, CDN, or custom hosting. Do not wrap this file in another `<script>` tag when loading by URL. |
| `swipepages-form-tracker.gtm.html` | GTM Custom HTML paste-ready version. Includes the `<script>` wrapper. |
| `swipepages-gtm-container.json` | Ready-made GTM container to import: listener, GA4 and Google Ads tags, triggers and variables. |

## Events

The tracker pushes these events to `window.dataLayer`:

```text
swipe_form_success
swipe_form_failed
swipe_form_abandon
ec_form_interaction
ec_tracker_initialized
```

### Success event

`swipe_form_success` fires when the script detects one of these success paths:

- SwipePages' own success callback after the lead was accepted (`success_callback`). This covers in-page thank-you messages and forms that redirect.
- The native AMP success class `amp-form-submit-success` (`confirmation_class`), on AMP pages.
- A same-domain thank-you URL when a recent, submitted form is stored (`stored_recall`), for pages where the callback did not run before the redirect.

### Failure event

`swipe_form_failed` fires when the script detects one of these failure paths after the user has interacted with the form:

- `amp-form-submit-error` class
- Visible Tatsu form warning
- Visible Tatsu terms warning

By default (`failedPayload: 'minimal'`) a failed event carries no contact data, hashes or raw field values. It keeps the form metadata, `ec_detection_method`, and `ec_failed_fields` / `ec_failed_field_count` when a field can be named. Set `failedPayload: 'full'` for the v3.3.0 behaviour.

### Abandon event

`swipe_form_abandon` fires when someone started a form and left without submitting it. See [Form abandonment](#form-abandonment).

### Diagnostic events

`ec_form_interaction` fires once per form after the first real user input. It contains metadata only, not PII.

`ec_tracker_initialized` fires once per page load so you can confirm the script loaded even before a test submission.

## Payload example

Default (lean) success payload, `event` first:

```js
{
  event: "swipe_form_success",
  ec_name: "Jane Doe",
  ec_first_name: "Jane",
  ec_last_name: "Doe",
  ec_email: "jane@example.com",
  ec_phone: "+15551234567",
  form_name: "quote_request",
  form_cta: "Get my quote",
  form_platform: "swipepages",
  form_position: "top",
  form_index: 1,
  form_id: "form-id",
  ec_event_id: "uuid-v4",
  ec_detection_method: "success_callback",
  ec_submit_attempt: 1,
  ec_time_to_submit_s: 42,
  ec_fast_submit: false,
  ec_last_source: "google",
  ec_click_id: "Cj0KCQ...",
  ec_click_id_type: "gclid"
}
```

Lean rules (`payload: 'lean'`, the default):

- `event` is always the first key.
- No `ec_attribution` object, `ec_first_landing`, `ec_first_referrer`, `ec_first_ts` or `ec_time_to_submit_ms`. The compact attribution keys stay.
- No `form_url`. GA4 already records the page as `page_location`.
- `ec_tracker_version` and `ec_dedupe_basis` only with `debug: true`.
- Blank, null and undefined keys are removed.
- `payload: 'full'` restores the v3.3.0 key set, including `form_url`.

Other payload rules:

- `form_cta` is the submit button's label.
- Radio buttons count only when one is checked.
- `rawFields` adds `ec_raw_fields`. It also accepts an array as an allowlist, for example `rawFields: ['service_sp']`.
- `hashPii: true` adds `ec_email_sha256` and `ec_phone_sha256`.
- `form_name` comes from a hidden field (see [form_name](#form_name)).
- Before each push, keys from an earlier push that the new push does not set are cleared, so one form's raw fields or failed fields never leak into the next event.

When PII consent is denied, contact keys, hashes and raw fields are removed:

```js
{
  event: "swipe_form_success",
  form_cta: "Get my quote",
  form_platform: "swipepages",
  form_position: "top",
  form_index: 1,
  form_id: "form-id",
  ec_event_id: "uuid-v4",
  ec_detection_method: "success_callback",
  ec_pii_redacted: true
}
```

## Privacy modes

`piiMode` decides what contact data leaves the browser.

| `piiMode` | Payload | Browser storage (thank-you recall) |
| --- | --- | --- |
| `'plain'` (default) | Normalized `ec_email`, `ec_phone`, name and address keys | Full copy in localStorage and sessionStorage, as in v3.3.0 |
| `'hashed'` | No plain contact keys. Email and phone only as `ec_email_sha256` / `ec_phone_sha256` | Minimal copy in sessionStorage only (form name, allowlisted and choice fields, hashes). localStorage copy removed |
| `'none'` | No contact keys and no hashes | Minimal copy in sessionStorage only. localStorage copy removed |

- `'hashed'` turns `hashPii` on and waits up to `hashWaitMs` (300 ms) for the hash, so an instant submit still gets it.
- In `'hashed'` and `'none'` mode without an allowlist, `ec_raw_fields` keeps only select, radio and checkbox values.
- Failed events carry no contact data in any mode unless `failedPayload: 'full'`.

Recommended config when GA4 is the only consumer:

```js
window.EC_FORM_CONFIG = {
  piiMode: 'none',
  rawFields: false,
  payload: 'lean',
  failedPayload: 'minimal'
};
```

Need the v3.3.0 payload exactly? Use `payload: 'full'`, `failedPayload: 'full'`, `piiMode: 'plain'` and `trackAbandon: false`. Only the fixes marked * in the changelog stay.

### form_name

A stable label per form purpose keeps triggers working when a form is rebuilt with a new ID.

1. Add a hidden field to the SwipePages form, name it `form_name` and set its value to your label, for example `quote_request`. SwipePages adds `_sp` to field names, so the input is usually `form_name_sp`; both names work.
2. To use another name, set `formNameField` to it.

The value is pushed as `form_name` on success, failed and abandon events. It is never treated as a name or other contact field.

## Form abandonment

`swipe_form_abandon` tells you who started a form and left without submitting, which field they stopped on, how far they got and how long they spent. It never sends what was typed.

- **Started**: the first input or change that leaves a field with a value (browser autofill counts). Focus alone does not count. Hidden, redacted and `form_name` fields are ignored.
- **Exit signals**: `pagehide`, the tab going hidden (`abandonOnHidden`, catches mobile app closes), and an SPA route change to another path. The first signal wins, at most one abandon per form per page load.
- **Never fires** when the form succeeded, a final-step submit is still pending (the lead is being sent or the page is redirecting), analytics consent is denied, or `trackAbandon` is false.
- **Stages**: `before_submit` (never submitted) and `after_error` (submitted, SwipePages showed a validation warning, no success).
- If the visitor switches tabs (abandon with `visibility_hidden`), comes back and submits, the success carries `ec_resumed: true`.

```js
{
  event: "swipe_form_abandon",
  form_id: "form-id",
  form_name: "quote_request",
  form_platform: "swipepages",
  form_position: "top",
  form_index: 1,
  ec_detection_method: "pagehide",   // pagehide | visibility_hidden | spa_route
  ec_abandon_stage: "before_submit", // before_submit | after_error
  ec_abandon_field: "phone_sp",      // last field focused, same key as ec_raw_fields
  ec_fields_completed: 3,
  ec_fields_total: 8,
  ec_form_step: 2,                   // multi-step forms only
  ec_time_on_form_s: 47,
  ec_event_id: "uuid-v4"
}
```

SwipePages notes:

- Fields are counted by input name (radio groups and dropdowns count once).
- Multi-step forms report `ec_form_step` from the active Tatsu step. Clicking Next does not count as a submit.
- Turn it off with `trackAbandon: false`.

## Quick start in GTM

1. Open Google Tag Manager.
2. Create a new **Custom HTML** tag.
3. Paste the contents of `swipepages-form-tracker.gtm.html`.
4. Trigger it on **All Pages - Page View** or **Consent Initialization** if your consent setup needs the tracker available early.
5. Preview the container.
6. Submit a real SwipePages test form.
7. Confirm `swipe_form_success` or `swipe_form_failed` appears in the dataLayer. Type into a field and close the tab to see `swipe_form_abandon`.
8. Create GA4, server-side GTM, Meta CAPI, or Enhanced Conversions tags that listen for the events.

## Import a ready-made GTM container

`swipepages-gtm-container.json` holds the listener plus everything to use it, built for GTM's new tagging experience (Google Analytics and Google Ads destination tags, no legacy Google tag):

- `cHTML - SwipePages form listener v3.5.0` on All Pages
- `Google Analytics - GA4 stream` and `Google Ads - Account` destination tags on Initialization
- GA4 events `generate_lead`, `form_failed` and `form_abandon` (no contact data sent to GA4)
- `Google Ads - Lead conversion` with Enhanced Conversions from the `ec_*` keys and `ec_event_id` as the transaction ID
- Custom Event triggers for the three events, Data Layer Variables and a User-Provided Data variable, all in one folder

To use it:

1. In GTM go to Admin, Import Container, and choose the file.
2. Pick a new or existing workspace, choose **Merge**, then **Rename conflicting tags, triggers and variables**.
3. Open the three `Const -` variables and enter your GA4 Measurement ID, Google Ads conversion ID (numbers only) and lead conversion label.
4. If your container already has a Google Analytics or Google Ads tag for the same stream or account, delete the imported destination tag.
5. In the container's Settings, turn on user-provided data so Enhanced Conversions can use the lead's details.
6. Preview, submit a test form, then publish.

## Loading as raw JavaScript

If you host `swipepages-form-tracker.js` yourself, load it like this:

```html
<script src="https://your-domain.example/swipepages-form-tracker.js"></script>
```

Do not use `swipepages-form-tracker.gtm.html` as a hosted JavaScript file. It is only for GTM Custom HTML paste-in use.

## Configuration

Define `window.EC_FORM_CONFIG` before loading the tracker:

```html
<script>
window.EC_FORM_CONFIG = {
  debug: false,
  hashPii: false,
  piiMode: "plain",
  payload: "lean",
  failedPayload: "minimal",
  formNameField: "form_name",
  trackAbandon: true,
  abandonOnHidden: true,
  dedupe: true,
  allowRecoverySuccess: true,
  submitWindowMs: 15000,
  ttlMs: 600000,
  defaultCountryCode: "1",
  extraThankYouPatterns: []
};
</script>
```

| Option | Default | What it does |
| --- | --- | --- |
| `debug` | `false` | Enables `[EC]` console logs. Use in GTM Preview/testing only. |
| `hashPii` | `false` | Adds `ec_email_sha256` and `ec_phone_sha256` when possible. Forced on by `piiMode: 'hashed'`. |
| `piiMode` | `'plain'` | `'plain'`, `'hashed'` (email and phone only as SHA-256) or `'none'` (no contact data). See [Privacy modes](#privacy-modes). |
| `hashWaitMs` | `300` | In hashed mode, how long to wait for the SHA-256 before pushing. |
| `rawFields` | `false` | `true` adds `ec_raw_fields`. An array is an allowlist, e.g. `['service_sp']`. |
| `redactFields` | `[]` | Extra field names always stripped. |
| `payload` | `'lean'` | `'lean'` sends only keys with a use; `'full'` restores the v3.3.0 key set. |
| `failedPayload` | `'minimal'` | `'minimal'` keeps contact data off failed events; `'full'` is the v3.3.0 behaviour. |
| `formNameField` | `'form_name'` | Name of the hidden field pushed as `form_name` (the `_sp` suffix is matched too). |
| `trackAbandon` | `true` | Push `swipe_form_abandon` when a started form is left unsubmitted. `false` registers no listeners. |
| `abandonOnHidden` | `true` | Also treat the tab going hidden as an exit. `false` uses only `pagehide` and route changes. |
| `strictSuccess` | `false` | `true` drops inferred successes. |
| `countryCodeField` | `''` | Exact field name holding an ISO2 or dial code for phone normalization. |
| `dedupe` | `true` | Suppresses duplicate success events for the same form/email/phone within 5 minutes. |
| `allowRecoverySuccess` | `true` | Kept for config consistency across EC standalone trackers. SwipePages success can fire after a prior failure. |
| `submitWindowMs` | `15000` | How long after a submit the lead counts as in flight: abandonment waits, and the values captured before SwipePages clears the form are used. |
| `ttlMs` | `600000` | Freshness window for stored form data used by same-domain thank-you recall. |
| `defaultCountryCode` | `"1"` | Country code used for best-effort phone normalization. Set `""` to disable. |
| `extraThankYouPatterns` | `[]` | Additional URL substrings that identify thank-you pages. |

Always stripped, whatever the config: password, card, SSN and IBAN style fields, plus API key, secret, access/auth token, CSRF and nonce fields.

## Consent

The tracker checks consent before firing events or writing storage.

Auto-detected consent systems:

- Google Consent Mode v2
- OneTrust
- Cookiebot

You can override consent with `window.EC_FORM_CONSENT_CHECK` before the tracker loads:

```html
<script>
window.EC_FORM_CONSENT_CHECK = function () {
  return {
    analytics: true,
    pii: false
  };
};
</script>
```

Consent behavior:

| Consent state | Behavior |
| --- | --- |
| `analytics: false` | No events fire and no storage is written. |
| `pii: false` | Events can fire, but contact keys, hashes and raw fields are removed. Storage and recall data are redacted. |

If no CMP or override is detected, the tracker defaults to full consent. You are responsible for matching this behavior to your site and legal requirements.

## PII warning

The success and failure payloads can include:

- `ec_email`
- `ec_phone`
- `ec_name`
- `ec_raw_fields`

`form_name` is a label you choose, so keep personal data out of it.

Do not send raw PII to GA4. GA4 terms prohibit PII in event parameters.

Recommended approaches:

- Use server-side GTM and hash values before forwarding to ad platforms.
- Use `piiMode: 'hashed'` (only hashed email and phone reach the browser's dataLayer) or `piiMode: 'none'` when no tag needs contact data.
- Explicitly exclude raw PII fields from GA4 Event tags.
- Use raw fields only for first-party CRM workflows where you are allowed to process the data.
- Never send `swipe_form_abandon` to ad platforms as a conversion, and never attach contact data to it.

## GA4 reporting

Failed events:

- `failure_reason` = `{{Dlv - ec_detection_method}}`, `failed_fields` = a Custom JavaScript variable that joins `ec_failed_fields` with commas, `failed_field_count` = `{{Dlv - ec_failed_field_count}}`.
- Register `failure_reason` and `failed_fields` as event-scoped **custom dimensions**, and `failed_field_count` as an event-scoped **custom metric** (unit Standard).

Abandonment: a GA4 event tag named `form_abandon` on a Custom Event trigger matching `_form_abandon$` (regex), with:

- `form_id`, `form_name`;
- `abandon_stage` = `{{Dlv - ec_abandon_stage}}`, `abandon_field` = `{{Dlv - ec_abandon_field}}`, `abandon_trigger` = `{{Dlv - ec_detection_method}}`, `form_step` = `{{Dlv - ec_form_step}}` (multi-step forms);
- `fields_completed`, `fields_total`, `time_on_form` (from `ec_time_on_form_s`).

Register `abandon_stage`, `abandon_field`, `abandon_trigger` (and `form_step`) as event-scoped custom dimensions, and `fields_completed`, `fields_total`, `time_on_form` as event-scoped custom metrics (unit Standard; `time_on_form` can use Seconds). Then build a funnel exploration from `ec_form_interaction` (form start) to `form_abandon` / `form_submit`, broken down by `abandon_field` and `abandon_stage`.

Don't send `form_url` (GA4 has `page_location`), and drop `form_platform` on single-platform sites.

## Detection methods

Every success/failure event includes `ec_detection_method`.

Common success methods:

```text
success_callback
confirmation_class
stored_recall
```

Common failure methods:

```text
error_class
validation_message
```

SwipePages clears the form before it sends the lead. The tracker captures the values just before that happens, so a success after the reset (or on the thank-you page) still carries them.

## Debugging

Console logs are disabled by default for privacy. To enable logs in GTM Preview:

```html
<script>
window.EC_FORM_CONFIG = {
  debug: true
};
</script>
```

You can also inspect tracker status in the browser console:

```js
window._ecFormTrackers.swipe.status()
```

The status output includes:

- Tracker version
- Consent state
- Forms attached
- Last event
- Secure-context status
- Runtime config
- Per-form abandonment state

## Browser support

The script uses standard browser APIs including:

- `MutationObserver`
- `localStorage`
- `sessionStorage`
- `history.pushState`
- `crypto.randomUUID` with fallback
- `crypto.subtle` for optional hashing

Optional SHA-256 hashing requires a secure context, usually HTTPS.

## Known limitations

- SwipePages/Tatsu class names and runtime hooks can change. Always test on a real page before publishing GTM changes.
- The script supports both observed `wraning` class spelling and standard `warning` spelling for Tatsu warnings.
- Same-domain stored recall cannot run after a cross-domain redirect.
- Bot or spam submissions that pass SwipePages validation can still count as success.
- Phone normalization is best-effort. Raw values remain in `ec_raw_fields` when PII consent allows them.
- Dropdowns and text areas are counted for abandonment but are not part of the contact payload (unchanged from v3.3.0).

## Suggested GTM triggers

Success trigger:

```text
Event name equals swipe_form_success
```

Failure trigger:

```text
Event name equals swipe_form_failed
```

Abandon trigger (its own GA4 `form_abandon` tag):

```text
Event name matches RegEx _form_abandon$
```

Interaction trigger:

```text
Event name equals ec_form_interaction
```

Diagnostic trigger:

```text
Event name equals ec_tracker_initialized
```

## Version

Current version: `3.5.0`

## License

MIT. See `LICENSE`.

## Author

Iyke Abel  
LinkedIn: https://www.linkedin.com/in/iykeabel/  
Email: abeliyke05@gmail.com
