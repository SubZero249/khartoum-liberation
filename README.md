# Khartoum Liberation | تحرير الخرطوم

A Sudanese Arabic browser adventure game, inspired by the real events of March 2025 when the Sudanese army retook central Khartoum.
لعبة مغامرة سودانية بالدارجة، مستوحاة من أحداث استعادة وسط الخرطوم في مارس 2025.

**Play:** https://subzero.github.io/khartoum-liberation

## Features | المميزات

- Five camera angles chosen by the player: third person, top-down, side, isometric, first person
- Dialogue in Sudanese Arabic dialect
- Email and password accounts (Firebase Authentication) or play as a guest
- Works on phone (touch buttons) and desktop (keyboard)
- Mission 1 playable: from the city outskirts to the Republican Palace

## Controls | التحكم

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move / turn | W A S D or arrow keys | On-screen arrows |
| Fire | Space | Fire button |
| Camera | 1 to 5, or C | Camera buttons |

## Run locally | التشغيل محلياً

    python3 -m http.server 8000

Then open http://localhost:8000

## Enable accounts | تفعيل الحسابات

1. Create a free project at https://console.firebase.google.com
2. Enable Authentication, then Email/Password
3. Paste your web app config into `FIREBASE_CONFIG` in `index.html`
4. Add your site domain under Authorized domains

## Roadmap | خارطة الطريق

- [x] Mission 1: the Palace
- [ ] Missions 2 to 7
- [ ] Progress saving
- [ ] Part 2: "The Artery" (investigation gameplay)

## Disclaimer | تنويه

This is a work of fiction inspired by real events. All characters are fictional. Allegations about outside parties appear in-game only as "according to reports", alongside denials.
عمل فني مستوحى من أحداث حقيقية، والشخصيات افتراضية.

## Credits | شكر

Built with [Three.js](https://threejs.org) and Firebase. Font: Cairo.
