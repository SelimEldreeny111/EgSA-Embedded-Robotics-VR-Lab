# Meta Quest 2 / 3 & Offline PWA Deployment Guide
## دليل نشر المعمل وتثبيته كتطبيق مستقل أوفلاين على نظارات Meta Quest 2 / 3

This folder (`quest_pwa/`) is a **ready-to-deploy HTTPS WebXR Progressive Web App (PWA)**.
Once opened **one time** in **Meta Quest Browser** over `https://` and installed, **the entire 10 MB 4-Pillar Robotics & VR Lab works 100% offline** directly from the Quest App Library — no PC, no cable, no classroom server required!

---

## Option 1 — Fastest Free `https://` Hosting (1–2 Minutes)

### A. Netlify Drop (30 Seconds — Drag & Drop)
1. Go to `https://app.netlify.com/drop`
2. Drag and drop this entire `quest_pwa/` folder onto the page.
3. Copy the generated `https://....netlify.app` URL.

### B. GitHub Pages (Free Permanent Organization URL)
1. Create a GitHub repository (e.g., `egsa-robotics-vr-lab`) and upload all files inside `quest_pwa/` (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `lab.ico`, `.nojekyll`).
2. Open **Settings → Pages → Source: Deploy from a branch (`main` / `/root`)**.
3. Open `https://<your-org>.github.io/egsa-robotics-vr-lab/`.

### C. Cloudflare Pages
1. Open Cloudflare Pages → **Direct Upload** → drop `quest_pwa/` folder (`_headers` is already preconfigured for WebXR & `manifest.webmanifest`).

### D. Firebase Hosting
1. Inside `quest_pwa/`, run `firebase init` (or link your project) and `firebase deploy --only hosting` (`firebase.json` is already preconfigured).

---

## Installing as a Standalone Offline App on Meta Quest 2 / 3

1. Put on the **Meta Quest 2 / 3** (connected to Wi-Fi once for the initial download).
2. Open **Meta Quest Browser** and go to your `https://...` URL.
3. Wait ~5 seconds for the Service Worker (`sw.js`) to cache the lab offline.
4. Click the **Install App / Add to Library** icon on the right side of the Meta Quest Browser address bar (or Menu → *Install*).
5. Open **EgSA Robotics** anytime from the **Quest App Library** — even with Wi-Fi completely turned OFF!
6. Open **Walk 3D Space Base (`#worlds/base`)**, **3D CAD (`#cad`)**, **PCB 3D (`#pcb`)**, or **3D Breadboard (`#lab`)** and press **Enter VR**.

---

## Option 2 — Zero-Internet Classroom Deployment (No Cloud Needed)

If you have no internet at the academy at all:
1. Double-click `../classroom/Start classroom.cmd` on the instructor's Windows laptop.
2. Connect the Quest headsets to the same Wi-Fi / laptop hotspot.
3. Open the `https://192.168.x.x:8443` address shown on the classroom screen in **Meta Quest Browser** → click **Advanced → Proceed** → press **Enter VR**.

---

## Updating After Editing the Lab

Whenever you rebuild `EgSA_Embedded_Robotics_Virtual_Lab_v2.html`, run:
```powershell
powershell -ExecutionPolicy Bypass -File .\sync_from_lab.ps1
```
Then re-upload `quest_pwa/`. Every installed Quest headset automatically updates its offline cache on the next online launch.
