# Meditačná aplikácia

Aplikácia na meditáciu a dýchacie cvičenia v Reacte. Beží ako webová PWA a ako Android aplikácia (Capacitor).

## Čo obsahuje

- hovorené meditácie a hudbu s audio prehrávačom (wavesurfer.js)
- dýchacie cvičenie s nastaviteľným rytmom, dĺžkou, prípravou a vlastnými profilmi
- prihlásenie cez Google, históriu aktivity a nastavenia
- offline režim (service worker, lokálna cache)
- jazyky: slovenčina, čeština, angličtina
- administráciu obsahu

## Technológie

React 18, Vite, Tailwind CSS, Framer Motion, Zustand, Firebase (Auth, Firestore, Realtime Database, Storage, Cloud Functions, Hosting), Capacitor, Vitest.

## Spustenie

Konfiguráciu Firebase doplňte do `.env` podľa `.env.example`.

```bash
npm install
npm run dev
```

Vývojový server beží na `http://localhost:3000`.

## Ostatné príkazy

```bash
npm run build      # produkčný build do dist/ (použije .env.production)
npm run test:run   # testy
npm run lint       # ESLint
```

Android projekt je v `android/`. Cloud Functions sú vo `functions/`.
