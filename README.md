# GLA University — Campus Event Management System

## Quick Deploy on Netlify Drop
1. Go to https://app.netlify.com/drop
2. Drag and drop `gla-campus-events-netlify.zip` (or the extracted folder containing `index.html`) directly onto the drop zone.
3. Your site goes live immediately on an HTTPS `.netlify.app` URL.

## Database Schema & Storage
- `events(id, organizer_id, title, venue, start_at, capacity)`
- `registrations(event_id, user_id, status, checked_in_at)`
- Uses Neon Serverless Postgres schema design with an automatic `localStorage` engine (`main` and `test` branches) so static hosting works reliably with zero external setup.

## Role Permissions & AI Assistant
- **Student College ID:** Browse events, claim seats, join FIFO waitlists, cancel registrations, and view printable QR Entry Passes (`GLA-XXXX`).
- **Organizer ID:** Protected Organizer Console to create events, export rosters, and check in attendees with ISO `checked_in_at` timestamps.
- **AI Event Draft Assistant:** Operates in **Labelled Mock Mode** for deterministic offline reliability.
