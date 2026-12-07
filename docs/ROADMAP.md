# Moodle Made Easy: roadmap

| Phase | Goal | Status |
|---|---|---|
| 1 | Refine content, Essentials path, end-of-part quizzes, UL confirmation checklist | ✅ Built. UL answers pending (see `UL-confirmation-checklist.md`) |
| 2 | Practice Lab: 5 simulations (Learn, Guided, On your own, Mastered) | ✅ Built. Real UL screenshots and live-class tool pending UL confirmation |
| — | Shorter main page (lesson menus, folding sections) | ✅ Built after student feedback |
| 3 | Formal student pilot under the UL Teaching and Learning Center (TLC) mandate: 40 students (30 phone, 10 computer), 5 rehearsals, 80% unaided target per task, 4 weeks | 🟡 Ready to start: pilot mode v2 built and tested; Pilot Test Kit updated; student data requirements to confirm |
| 4 | Institutional adoption: approval, content owner, support process, UL address | ⏳ |
| 5 | Lecturer and staff learning path, same simple design | ⏳ |

## Phase 3: pilot mode v2 (built)

- Facilitator letters (A–H) make every participant code unique across facilitators (A-01, B-01 …); duplicates on a device are refused
- Results save after every task; interrupted sessions resume, and the interrupted task restarts and is logged
- Final questions required, each with "Prefer not to say"; participation and privacy notice must be agreed before start
- Student progress, XP, badges and history on the device are frozen during a session and restored unchanged
- Timing stops at task completion; hints counted once per step; wrong taps and wrong lessons counted as mistakes
- CSV export: Excel/Google Sheets ready (UTF-8 with BOM, CRLF), formula-injection protection, Copy or Download
- Rehearsal sessions (codes R…) kept apart and never counted; can be deleted separately

## TLC wording and placeholders (done)

- Site reworded in the TLC's institutional voice: TLC resource prepared under the University's instruction, "UL e-Learning", OIT named in full, TLC and OIT contact cards
- Unconfirmed UL facts are now yellow [placeholders] filled from one settings block (`window.UL_INFO`); the pilot notice reads the TLC pilot contact from the same block
- Pilot Test Kit: document-control table (mandate, lead, dates, venue), named roles, storage and report-submission placeholders

## Open items

- Confirm student data requirements (ethics approval, consent form, storage and retention, Registrar notice)
- Switch on GitHub Pages (or the approved UL address) so facilitators can open `#pilot` from any device
- Complete the UL details in `window.UL_INFO` at the top of `index.html` (see [PLACEHOLDERS.md](PLACEHOLDERS.md)); 14 values, shown on the site as yellow [placeholders] until filled
- Real UL screenshots and the live-class tool once confirmed

## Future improvements (parked)

- **Feedback button.** Students send feedback in one tap, for example through a ready-to-send WhatsApp message or an email to the project address. Nothing is stored on the site.
- **Join a support group by link or QR code.** For example a WhatsApp or Telegram study and support group per college. Show the QR code on posters and in the site.
- **Real UL screenshots** once UL gives permission (Phase 2 follow-up).
- **Live-class simulation matched to UL's real tool** (Teams, Zoom or BigBlueButton) once confirmed.
