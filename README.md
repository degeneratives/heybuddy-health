# HeyBuddy Health Profile

> A portable, encrypted health profile you can bring to any hospital, clinic, or ER — no more paper forms.

**Live prototype:** Open `index.html` in any browser. No build step, no dependencies, no server required.

---

## What it is

HeyBuddy lets patients store their complete medical history once and share it instantly with any healthcare provider via QR code. The provider gets a time-limited, read-only view of exactly what the patient chooses to share — allergies, medications, conditions, insurance, emergency contacts — all structured the way clinicians actually need it.

**Core problem it solves:** Patients fill out the same paper intake forms at every clinic visit. Providers spend hours per shift manually transcribing and transferring that information. HeyBuddy eliminates both.

---

## Pages

| File | Description |
|---|---|
| `index.html` | Marketing landing page — value proposition, features, security, waitlist CTA |
| `app.html` | Full patient-facing platform — health profile management, sharing, emergency card |

---

## App Features

### Patient Platform (`app.html`)
- **Overview Dashboard** — completeness score, latest vitals, critical allergy banner, quick share
- **My Profile** — personal info, blood type, height/weight, insurance, primary doctor — all editable
- **Allergies** — full CRUD, severity levels (Critical / Severe / Moderate / Mild), reaction types
- **Medications** — active vs. stopped, dose, frequency, prescriber, linked condition
- **Conditions** — diagnoses with ICD codes, active/resolved/remission status
- **Vitals** — log readings over time (BP, HR, weight, glucose, O₂ sat, temp)
- **Vaccinations** — with lot numbers, due-date tracking, overdue alerts
- **Emergency Contacts** — primary contact designation, relationship, phone, email
- **Share Profile** — live QR code, toggle what to include, auto-expiring links, access audit log
- **Emergency Card** — stripped-down read-only view for first responders, printable
- **Settings** — privacy toggles, JSON data export, data reset/delete

### Landing Page (`index.html`)
- Animated hero with live-looking profile card mockup
- HIPAA / SOC 2 / FHIR / HL7 / GDPR trust bar
- How it works, features grid, security deep-dive, testimonials
- Waitlist email capture → redirects to app

---

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| UI | Vanilla HTML + CSS + JS | Zero build step, works offline, easy to hand off |
| Fonts | Google Fonts (Inter) | Single CDN link |
| QR Code | `api.qrserver.com` | Free, zero-setup QR generation |
| Storage | `localStorage` | Runs fully in-browser, no backend needed for prototype |
| Encryption | Simulated (AES-256 UI indicators) | Real crypto would use WebCrypto API in production |

No npm. No framework. No server. Just open the file.

---

## Running Locally

```bash
git clone https://github.com/YOUR_USERNAME/heybuddy-health.git
cd heybuddy-health
open index.html        # macOS
# or: start index.html  (Windows)
# or: xdg-open index.html (Linux)
```

Or just double-click `index.html`.

---

## Data Model

All patient data is stored in `localStorage` under the key `heybuddy_v1` as a single JSON object:

```json
{
  "profile":      { "firstName", "lastName", "dob", "bloodType", "insurance", ... },
  "allergies":    [ { "id", "name", "type", "severity", "reaction", "notes" } ],
  "medications":  [ { "id", "name", "dose", "frequency", "condition", "active", ... } ],
  "conditions":   [ { "id", "name", "icd", "status", "since", "doctor", ... } ],
  "vitals":       [ { "id", "date", "bp", "hr", "weight", "glucose", "o2sat", "temp" } ],
  "vaccinations": [ { "id", "name", "date", "nextDue", "lot", "site" } ],
  "contacts":     [ { "id", "name", "relationship", "phone", "email", "primary" } ],
  "accessLog":    [ { "id", "who", "when", "what", "revoked" } ],
  "shareSettings": { "includeAllergies", "includeMeds", "includeConditions", ... }
}
```

Export your data anytime via **Settings → Export My Data (JSON)**.

---

## Roadmap

### MVP (this repo)
- [x] Patient health profile — full CRUD
- [x] QR code sharing with access controls
- [x] Emergency card view
- [x] localStorage persistence + JSON export

### Next: Provider-Side
- [ ] Clinic intake screen — look up patient by QR / phone / email
- [ ] Last visit summary + chief complaint log
- [ ] Lightweight CRM for clinic staff (Google Sheets-compatible MVP)
- [ ] SMS verification for patient identity

### Future
- [ ] Real AES-256 encryption via WebCrypto API
- [ ] FHIR R4 import/export (Epic, Cerner, Athena)
- [ ] Apple Health / Google Fit sync
- [ ] Automated medication reminders (push notifications)
- [ ] Digital receipts and e-prescription delivery
- [ ] Multi-language support (Filipino, Spanish, etc.)

---

## Security Notes (Prototype)

This is a **UI prototype**. For production:
- Encryption should use the browser's [WebCrypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API) with keys derived from biometric auth
- Share links should be server-issued tokens with server-enforced expiry
- All PHI at rest and in transit must comply with HIPAA Security Rule (45 CFR §164.312)
- A signed Business Associate Agreement (BAA) is required for any covered entity integration

---

## License

MIT — free to use, modify, and build on.

---

*Built with ❤️ — HeyBuddy Inc. © 2026*
