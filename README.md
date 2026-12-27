# Trial Room — Apne Bazaar Ki Dukaanen Online

Local bazaar online shopping MVP. Vichaar: graahak dukaan par samaan dekh-parakh
kar baad me online order kar deta hai — Trial Room me poore bazaar ki dukaanen
ek website par hain, graahak wahi se order karta hai aur order seedha usi
dukaan ke WhatsApp par jaata hai.

## Kya hai (v1.1.0, 27 Dec 2026)

- Homepage Hindi/English toggle ke saath, mobile-first look, bottom navigation
- Market khoj: local market/area ka naam likho, us market ki dukaanen aur
  samaan dikhe; market chips bhi hain (demo market DEMO label ke saath)
- Har product par 3D Trial: samaan 3D me ghoomta hai (drag se ghumao,
  auto-rotate), rang aur size badal kar "kaise lagega" ka andaza —
  kapde/jute mannequin/silhouette par. Saaf likha hai: ye andaza hai,
  asal photo nahi. Free CSS 3D, koi paid 3D API nahi
- Dukaan location ke saath: market naam, area, shehar, pura pata;
  dukandaar samaan price/photo link/size/colour ke saath jode
- Dukaanen list — abhi 6 DEMO dukaanen saaf DEMO label ke saath (asal dukaanen nahi)
- Product catalog: search + 7 category, 12 demo product
- Cart, order form (naam/mobile/pata, cash ya UPI)
- Order dukaan ke WhatsApp par (wa.me) — demo dukaan ka number khali hai,
  dukaan apna number dukaan-jodne wale form me setup karti hai
- Dukaan jodne ka form + dukaan me samaan jodne ka form
- Admin panel: order, kul bikri, commission dar (%) badal sakte ho,
  commission aur dukaanon ko milne wali rakam ka hisaab
- Android APK download website se, size + SHA-256 ke saath,
  unknown-apps warning saaf likhi hai
- PWA manifest + service worker (home screen par app jaisa)

## Seema (saaf baat)

- Abhi data isi phone/browser (localStorage) me rehta hai. Dukaan jodna,
  order aur commission hisaab usi device par dikhta hai. Sab graahakon ko
  ek hi dukaanen dikhane ke liye online database (jaise Neon/Supabase free)
  jodna hoga — agla kadam wahi hai.
- Koi nakli dukaan/order/review asal nahi dikhaya gaya. Demo par DEMO label hai.
- Website par koi sampark number nahi hai.
- Kamai commission ya dukaan shulk se hogi, jab asal dukaanen aur graahak
  judenge. Koi kamai ki guarantee nahi hai.
- APK website (trialroom-zeta.vercel.app) kholta hai, isliye internet chahiye.
  Asal phone par test abhi baki hai.

## APK

- Package: `com.trialroom.app`, version 1.1.0 (versionCode 3)
- Internet permission sirf website kholne ke liye; WhatsApp link bahari app me khulta hai
- Signing key: `src-android/trialroom-release.keystore` (alag key) aur
  `src-android/.keystore-pass` — **dono kabhi upload mat karo** (.gitignore me hain).
  Aage ke update isi key se sign honge.
- Dobara banana: `src-android/build-apk.sh` (JDK 17 + Android build-tools 34)

## Test

`node tests/check.js` — 31/31 pass (features, DEMO label, sampark number
nahi, APK size/SHA milan, manifest, permission).

## Deploy

Static site hai: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`,
`icon-192.png`, `icon-512.png`, `vercel.json`, `download/TrialRoom.apk`.
Live: https://trialroom-zeta.vercel.app (trialroom.vercel.app kisi aur ka tha).
