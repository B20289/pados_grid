# PadosGrid deployment (beginner guide)

## 1. Extract
Extract this ZIP. Open the `padosgrid-release-1` folder. The Next.js website is in `apps/web`.

## 2. Run locally (Windows PowerShell)
Open PowerShell in `padosgrid-release-1/apps/web` (the folder containing `package.json`) and run:

```powershell
npm.cmd install
npm.cmd run dev
```

Open http://localhost:3000. Stop with Ctrl+C.

## 3. Deploy to Vercel
Push the complete `padosgrid-release-1` project folder to a GitHub repository. In Vercel choose Add New > Project and import the repository. Set Root Directory to `padosgrid-release-1/apps/web`. Framework should be Next.js. Leave build command (`next build` / `npm run build`) and output directory at defaults. Deploy.

If you instead make the contents of `padosgrid-release-1` the repository root, set Root Directory to `apps/web`.

## 4. QR code
After deployment, copy the public `https://....vercel.app` URL. Create a QR code from that exact URL and test it with a phone before printing.

## Prototype disclaimer
This is a demonstration prototype. Some inputs and references are collected from the team's material; most live-looking network visuals, replay values, and interactive outputs are mock, illustrative, or model-based. They are not live DISCOM telemetry, field-validated performance, or a live electrical control system.
