# CareMed — Every Dose, Every Time, With Care

A single-file web app that helps old-age-home caregivers see **who needs which medicine, when, and whether it was given** — built for seniors and the people who care for them.

> ⚠️ **Prototype only.** CareMed records and reminds; it does not diagnose or prescribe. It has no login, no server and no saved data. Do not use it with real resident data in production without authentication, secure storage and a privacy/compliance review.

## Features
- Roles: Caregiver, Family (sees one resident's summary only), Administrator
- Today dashboard: Due Now / Upcoming / Completed / Needs Attention, plus a medication timeline
- Resident profiles with care notes, Care Circle and adherence (based on recorded doses)
- Medication Round mode: walk through residents one by one
- Missed/due alerts with **alarm** (chime + vibration + spoken name, rings until stopped)
- English, हिन्दी, ಕನ್ನಡ with 🔊 read-aloud
- Colour-coded statuses that always include text labels

## Run it
No build step. Open `index.html` in a browser, or:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Edit residents and medicines
In `index.html`, find the `R` array. Each medicine uses the home's `morning-afternoon-night` code:

```js
mk("Levepil","500 mg","1-0-1")   // morning + night
```

Dose times are set in `const SL=["8:00 AM","2:00 PM","8:00 PM"]`.

## Roadmap
- Persistent storage and real caregiver login
- Calendar (day/week/month), reports, voice search
- Remaining Indian languages

## Layout
- `index.html` — current app (Indigo version)
- `prototypes/` — earlier design

## License
MIT
