# Apex H&S – tap-and-talk app

A phone page that lets consultants report H&S by voice: tap a report type, tap the microphone, talk, send.
Claude fills in the form, and the Apex H&S Google Apps Script files the PDF, updates the registers and runs the reminders.

- This repository holds **only the page** (`index.html`, icons). It contains no client, worker or injury data, and no keys.
- Each consultant opens it from their personal link (`…/apex-hs/?k=<their key>`). Without a valid key it does nothing.
- Speech-to-text uses the phone browser's built-in speech recognition (free). If a browser doesn't support it, the keyboard microphone still works.
- The backend address is set in `index.html` (`const API = …`).
