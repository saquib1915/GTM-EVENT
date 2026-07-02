# Task 1 — GTM Event Schema (OrthoNow)

Deliverable for: full event tracking implementation before paid campaigns go live.

---

## 1. Full Event Schema

| # | Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|---|---|---|---|---|
| 1 | `call_now_click` | Click – All Elements, filtered on Click URL contains `tel:` (one trigger covers homepage, all 9 clinic pages, and the landing page) | `cta_location` (homepage / clinic_page / landing_page), `clinic_name`, `phone_number` | Events report; feeds "High-Intent Call Clickers" remarketing audience |
| 2 | `whatsapp_chat_click` | Click – All Elements, filtered on Click URL contains `wa.me` | `page_location`, `page_type`, `widget_position` | Events report; "WhatsApp Engaged" retargeting audience |
| 3 | `clinic_page_view` | Page View trigger scoped to `/clinics/*` (or History Change trigger if SPA-routed) | `clinic_id`, `clinic_name`, `clinic_locality` | Engagement → Pages and screens report, `clinic_name` as secondary dimension; "Clinic Viewed, Not Booked" audience |
| 4 | `patient_guide_form_submit` | **Custom Event** — dataLayer push fired by dev on validated submit (not GTM's native Form Submission trigger, since the download only happens after JS validation, not a raw POST) | `form_location`, `lead_type: 'patient_guide'`, `guide_topic` | GA4 Key Event; feeds "Guide Downloaders / Nurture" audience |
| 5 | `file_download` | GA4 Enhanced Measurement (built-in, auto-tracked) | `file_name`, `file_extension`, `link_url` | Engagement report; cross-referenced against #4 to confirm form→download completion rate |
| 6 | `blog_scroll_depth` | GTM built-in Scroll Depth trigger, thresholds 25/50/75/90% | `percent_scrolled`, `article_title`, `article_category` | Engagement report; "Engaged Readers 75%+" audience |
| 7 | `blog_read_complete` | Trigger Group: Scroll Depth ≥90% AND Timer ≥30s on page | `article_title`, `article_category`, `time_on_page` | High-intent content audience, lookalike seed for paid |
| 8 | `booking_step_complete` (step 1) | **Custom Event** — dataLayer push fired by dev on "Continue," step 1 | `step_number: 1`, `step_name`, `clinic_location`, `specialty` | Funnel Exploration, step 1 |
| 9 | `booking_step_complete` (step 2) | **Custom Event** — dataLayer push fired by dev on "Continue," step 2 | `step_number: 2`, `step_name`, `clinic_location`, `preferred_date` | Funnel Exploration, step 2 |
| 10 | `booking_confirmed` | **Custom Event** — dataLayer push fired by dev on final "Confirm Booking" click | `booking_id`, `clinic_location`, `specialty`, `appointment_date` | GA4 Key Event (conversion); Funnel Exploration, step 3; **imported to Google Ads** |

Rule applied throughout: name and raw phone number never enter the `dataLayer`. GTM fans data
out to third-party ad tags — PII has no business sitting in that layer.

Two categories, because they get built completely differently in GTM:
- **Rows 1–3, 5–7 (auto-triggerable):** GTM detects these natively off the DOM/URL. No dev
  work beyond stable selectors/CSS classes.
- **Rows 4, 8–10 (app-state events):** GTM has zero visibility into JS state changes or
  multi-step component transitions that never touch the URL or fire a native `submit` event.
  These **require the front-end dev to write explicit `dataLayer.push()` calls.** GTM's only
  job is a Custom Event trigger listening for the event name the dev pushes.

---

## 2. Booking Form Funnel — dataLayer JSON (exactly as implemented, not pseudocode)

Live, working implementation of all three pushes below: `/booking-form/index.html` — open it,
open DevTools console, step through the form.

**Step 1 — clinic + specialty selected, "Continue" clicked:**
```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar",
  "specialty": "Knee & Sports Injury"
}
```

**Step 2 — preferred date entered (name/phone excluded), "Continue" clicked:**
```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "contact_details_entered",
  "clinic_location": "Indiranagar",
  "specialty": "Knee & Sports Injury",
  "preferred_date": "2026-07-08"
}
```

**Step 3 — booking confirmed. Distinct event name (not a third `booking_step_complete`) so it
can be unambiguously marked as the GA4 Key Event / Google Ads conversion:**
```json
{
  "event": "booking_confirmed",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "Indiranagar",
  "specialty": "Knee & Sports Injury",
  "preferred_date": "2026-07-08",
  "booking_id": "BK-48213"
}
```

### GTM trigger config for these pushes
- **Trigger A:** Custom Event, `{{_event}}` equals `booking_step_complete` → one GA4 Event tag
  reads `step_number` / `step_name` / `clinic_location` / `specialty` / `preferred_date`
  dynamically. Handles both step 1 and step 2 with a single trigger + tag pair.
- **Trigger B:** Custom Event, `{{_event}}` equals `booking_confirmed` → its own GA4 Event tag,
  marked as a **Key Event** in GA4 Admin — this is the one imported into Google Ads.

Both triggers, the six Data Layer Variables they depend on, and both GA4 event tags are built
out in `gtm-export/container.json` in this repo (real, importable GTM export — see that
folder's note on scope).

### Surfacing drop-off in GA4 Funnel Exploration
Closed funnel, three steps:
- Step 1: `event = booking_step_complete` AND `step_number = 1`
- Step 2: `event = booking_step_complete` AND `step_number = 2`
- Step 3: `event = booking_confirmed`

Closed (not open) so a user must have hit step 1 before counting in step 2 — true sequential
drop-off, not inflated by mid-flow entries. Add `clinic_location` as a breakdown dimension:
turns "38% drop off at step 2" into "Whitefield drops 61% at step 2 vs 22% elsewhere" — the
version marketing can actually act on.

Full dev-briefing text for exactly how step 2's push gets specced to the front-end team is in
`docs/funnel-tracking-plan.md`.

---

## 3. Google Ads Conversion Import

**Import `booking_confirmed`** — not `call_now_click`, not `patient_guide_form_submit`, not
the intermediate `booking_step_complete` events.

- It's the only event representing a completed appointment — closest to revenue that's
  measurable client-side. Everything else is intent, not outcome.
- Smart Bidding is only as good as the signal it's fed. Importing a high-volume, low-intent
  event like `call_now_click` teaches the algorithm to optimize toward cheap clicks on that
  event, not toward booked patients — CPA looks great, appointments don't move.
- `booking_confirmed` carries a `booking_id`, the hook for offline conversion import later
  once OrthoNow's CRM can confirm which bookings actually showed up.

`call_now_click` and `patient_guide_form_submit` stay in Google Ads as **secondary conversion
actions** — visible for attribution, excluded from the bidding-driving "Conversions" column.
