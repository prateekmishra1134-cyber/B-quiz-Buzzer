# B-QUIZ BUZZER

A reusable live quiz buzzer for B-Quiz Club. Built with React, Vite, TypeScript and Firebase Realtime Database.

## Features
- Quizmaster creates a fresh room and shares a four-character code.
- Participants join on their phones and must enter **both team name and participant name**.
- Quizmaster starts, pauses, closes and resets rounds.
- First valid press is recorded atomically; all other buzzers lock for that round.
- Live player roster and first-buzzer display.
- Unlimited rooms and rounds; reset retains the player roster.
- Responsive host and participant interfaces.

## Run locally
```bash
npm install
npm run dev
```

## Enable real-time play across devices
1. Create a Firebase project and enable **Realtime Database**.
2. Copy the Firebase web-app configuration into a `.env` file using `.env.example`.
3. Set `VITE_ADMIN_PIN` to a private PIN.
4. Publish the rules in `firebase-database.rules.json` to the Realtime Database Rules tab.
5. Deploy the site to Vercel or Netlify (set the same environment variables in project settings).

**Important:** The included database rules are a quick-start prototype and allow public room reads/writes. Before using this for a high-stakes or public competition, add Firebase Authentication and server-enforced quizmaster permissions/rules. The admin PIN is a client-side convenience, not secure authorization.

Without Firebase configuration, the UI runs in preview mode on one browser only; separate phones will not synchronize.

## Deploy
Import this GitHub repository into Vercel. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`. Add the environment variables above.
