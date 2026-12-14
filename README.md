<p align="center">
  <img src="assets/banner.svg" alt="KeyTrek: learn to type without looking, one camp at a time" width="100%">
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.8.0-22e4ff">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-1d2d63">
  <img alt="Built with" src="https://img.shields.io/badge/built%20with-Electron%20%2B%20React%20%2B%20TypeScript-a6ff4d">
  <img alt="Microsoft Store" src="https://img.shields.io/badge/Microsoft%20Store-coming%20soon-lightgrey">
</p>

# KeyTrek

**KeyTrek** is a desktop touch-typing tutor that turns learning to type into a climb up Everest.
You start at **Base Camp** on the home row and work up through six zones to the **Summit**, where you type full paragraphs at speed.
The lessons are short, the feedback is honest, and you earn altitude by practising carefully.

> KeyTrek was called **Ridgeline Typing** before version 1.6. Progress, settings and shortcuts carried over when it was renamed.

---

## Highlights

| | |
|---|---|
| 🏔️ **The Expedition course** | A six-zone touch-typing course with real mountain photos. It starts at Base Camp on the home row, reaches numbers in Camp 4 and ends at the Summit with full-speed paragraphs. |
| ⏱️ **1-minute baseline check** | A quick placement test suggests where to start. Strong typists can open every lesson and go straight to what they need. |
| ⭐ **Star score + Pro tip** | Every run ends with a 0 to 5 star score and a tip written for that run. |
| 🎖️ **Skill ranks** | A ladder from **Iron** to **Legend**, based on your best speed in tests at 95%+ accuracy. You also get levels, altitude in metres, day streaks and a daily practice goal. |
| 🎹 **Grand-piano typing** | Each correct key plays the next note of one of six classic pieces, and a wrong key buzzes. Every sound can be adjusted or switched off. |
| 🎯 **Weak-keys review** | Drills built from the keys and words you miss most. |
| 🕹️ **Challenges & typing tests** | Timed tests and game-style challenges with an accuracy aim of 92%. |
| 📝 **Custom text** | Practise on any text you paste in. |
| 📈 **Progress** | Speed, accuracy and practice-time history, plus badges. |
| ☁️ **Free account & sync** | Sign in with Google or a 6-digit email code (no password) and your progress follows you to any computer. KeyTrek works offline after the first sign-in. |
| 🔄 **In-app updates** | New versions download in the background and install in place with one click. You keep your progress. |
| ♿ **Accessible by design** | Atkinson Hyperlegible fonts, light/dark/system themes, text sizes, reduced motion, an on-screen keyboard colour-coded by finger, an optional blank-keycap mode and a skip-to-content link. |

## How it works

```
 Baseline check ──▶ Base Camp ──▶ … ──▶ Camp 4 ──▶ Summit
   (1 minute)       home row            numbers    speed
                        │
                        └── every run: stars ★★★★★ · Pro tip · altitude (m) · rank progress
```

1. **Place yourself.** You can take the 1-minute baseline check or start at Base Camp.
2. **Climb.** Lessons unlock as you pass them. The pass targets are 88, 90 and 92% accuracy, and the speed targets are gentle.
3. **Test.** Typing tests at 95%+ accuracy set your rank.
4. **Fix weak spots.** The Weak keys screen drills the keys you miss most.
5. **Keep the streak.** Set a daily goal in minutes and watch the ring fill in the sidebar.

### How results are measured

- **Net speed (wpm):** correctly typed characters, spaces included, divided by five, per minute. Five characters count as one word.
- **Gross speed:** every character keystroke, right or wrong.
- **Accuracy:** correct keystrokes divided by all character keystrokes. Backspace is not counted.
- The clock starts on your first keystroke and pauses if the typing area loses focus.

## Tech stack

| Layer | Tools |
|---|---|
| Desktop shell | Electron 33, electron-builder (NSIS installer, portable zip, AppImage, MSIX/AppX for the Microsoft Store) |
| UI | React 18, TypeScript, Vite 6, hand-written CSS |
| Typography | Archivo (display), Atkinson Hyperlegible + Atkinson Hyperlegible Mono |
| Accounts & sync | Supabase (Google OAuth via a `keytrek://` deep link, email one-time codes) |
| Input | `uiohook-napi` for low-level keyboard hooks |
| Security | Sign-in session encrypted by Windows on the device |
| Testing | Vitest (unit + integration), plus an end-to-end suite that drives the real Electron app with Playwright |

### App structure

```
src/
├── App.tsx              # shell, sidebar (rank, streak, daily goal), routing, sign-up gate
├── core/
│   ├── engine.ts        # typing session: keystrokes, metrics, missed words
│   ├── store.ts         # local progress, settings, attempts, streaks
│   ├── ranks.ts         # Iron → Legend ladder, levels & altitude
│   └── cloud.ts         # account, sign-in and automatic progress sync
├── screens/             # Home, Expedition map, Lesson, Tests, Weak keys,
│                        # Challenges, Custom text, Progress, Account, Settings, Onboarding
├── components/          # TypingSurface, on-screen keyboard, icons, update banner
├── content/             # lessons, passages, badges
└── styles/app.css
electron/main.cjs        # window, auto-updates, deep links, secure storage
```

## Download

| Platform | Package |
|---|---|
| Windows 10/11 (x64) | `KeyTrek-Setup-1.8.0.exe` installer, plus a portable zip |
| Microsoft Store | Coming soon |
| Linux | AppImage |

Installers will be attached to this repository's [Releases](../../releases).
Once KeyTrek is installed it updates itself.

## Release history

| Version | Highlights |
|---|---|
| **1.8.0** | KeyTrek now starts with a free account (Google or email code), and progress already on the computer is added to it. Microsoft Store packaging added. |
| 1.7.0 | Easier lesson targets, automatic saving, instant Google sign-in, simpler account page. |
| 1.6.0 | **Ridgeline Typing becomes KeyTrek.** Email-code and Google sign-in, sign-in encrypted by Windows. |
| 1.5.0 | Star scores, Pro tips, grand-piano typing, Iron to Legend ranks, the Everest expedition. |
| 1.4.0 | Animated grades and result sounds. |
| 1.3.0 | In-app one-click updates. |
| 1.2.0 | Optional accounts to sync progress. |

See [CHANGELOG.md](CHANGELOG.md) for the full notes.

## Tips for learners

- Sit upright with your feet flat and the screen at eye level.
- Rest your fingers on **A S D F** and **J K L ;**. The bumps on **F** and **J** tell you where you are.
- Accuracy comes first. Speed comes from clean, even keystrokes.
- Ten minutes a day beats an hour once a week.

## Credits

- **Piano:** Salamander Grand Piano by Alexander Holm, licensed CC BY 3.0. Notes were trimmed and shortened for KeyTrek.
- **Orchestra (star and result sounds):** rendered from the FluidR3 GM sound font by Frank Wen, licensed CC BY 3.0, via the midi-js-soundfonts collection by Benjamin Gleitzman.
- **Music:** the piano pieces are in the public domain. Every other sound is original to KeyTrek.
- **Expedition photos:** from Wikimedia Commons, colour-graded for KeyTrek and shared under their original licences. The full per-photo credits are in the app under *Settings → Credits*.

## License

KeyTrek is proprietary software. © 2026 AKraft. All rights reserved. See [LICENSE](LICENSE).
This repository is the project's public home for its overview, release notes and downloads.

---

<p align="center">Made with ⌨️ by <a href="https://github.com/arshadrabbanipune-bot">@arshadrabbanipune-bot</a></p>
