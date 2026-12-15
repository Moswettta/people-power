# Women in Tech (WIT)

Independent citizen Form 34A verification and parallel tally platform.

**Legal notice**

Women in Tech (WIT) is not affiliated with, endorsed by, or part of the Independent Electoral and Boundaries Commission (IEBC) of Kenya. It does not declare election results and has no official status. Official results are determined solely by the IEBC under the Constitution and electoral laws of Kenya.

This tool allows members of the public who observe the count at polling stations to register, upload observed Form 34A documents, and make them available for public download and scrutiny.

## Features

- Agent registration and login (password authentication)
- Role-based workflow: Intake user → Review user → Approval user
- Secure session management
- Form 34A / Form 34 evidence upload with image/document attachment
- Device-camera capture for Form 34A evidence (HTTPS required in production)
- Public results table with download links for submitted forms
- Live countdown to 10 August 2027
- National tally summary
- Clear disclaimers on every page
- Clean professional interface (no gradients, no decorative icons)

## Security features

- bcrypt password hashing (cost 12)
- HttpOnly + SameSite session cookies
- Session regeneration on login (anti-session-fixation)
- Rate limiting:
  - Global: 300 requests / 15 min
  - Auth endpoints: 20 / 15 min
  - Uploads: 30 / hour
  - Downloads: 60 / 15 min
- Helmet security headers (CSP, HSTS, X-Frame-Options, nosniff, etc.)
- Input sanitisation and length limits
- File type and size restrictions
- Path traversal protection on file downloads
- SHA-256 hash stored for each uploaded file
- Security event logging

## Requirements

- Node.js 18 or higher
- npm

## How to run

```bash
npm install
npm start
```

Then open http://localhost:3000

Data is stored in `data/store.json`. Uploaded files go to `public/uploads/`.

**Important notes for this repository:**
- `node_modules/` is not included (run `npm install`).
- The large `data/electoral_locations.json` (~9 MB IEBC 2022 polling-station data) is **not** included in the initial commit due to size limits. Please download it from your original zip and place it in `data/` for full County → Constituency → Polling Station dropdowns to work.
- `data/store.json` is gitignored (contains runtime data and should not be committed with real credentials).

For production, set:

```bash
export NODE_ENV=production
export SESSION_SECRET=your-long-random-secret
export PORT=3000
```

and run behind HTTPS (reverse proxy such as nginx or Caddy).

## Using the system

1. Open **Login / Register** and create an agent account (password min 8 characters).
2. Log in.
3. Go to **Upload Form 34A**, enter the station details and vote figures exactly as on the official form, and attach a clear photo or scan.
4. Submissions appear under **Results**. Anyone can download the attached Form 34A files.

## License

MIT
