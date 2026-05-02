# GoldenHour Emergency Command

Vite + React + TypeScript project for emergency coordination across ambulance, hospital, and police roles.

## Run locally

```bash
npm install
npm run dev
```

## Push to GitHub

1. Initialize the repo if needed:

```bash
git init
git branch -M main
```

2. Add the GitHub remote you provided:

```bash
git remote add origin https://github.com/Kashyapdivakaruni/Efos-hackathon.git
```

3. Commit and push:

```bash
git add .
git commit -m "Initial commit"
git push -u origin main
```

If push fails, sign in to GitHub from your terminal or IDE first, then rerun the push command.

## Deploy

This project is a standard Vite app, so the easiest deployment targets are Vercel or Netlify.

### Vercel

1. Import the GitHub repository.
2. Framework preset: Vite.
3. Build command: `npm run build`
4. Output directory: `dist`

### Netlify

1. Connect the GitHub repository.
2. Build command: `npm run build`
3. Publish directory: `dist`

## Notes

- The app expects browser storage and role-based UI flows, so test login paths after deployment.
- Keep `node_modules` and `dist` out of git; they are already ignored.

