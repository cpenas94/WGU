# D320 Cloud Security — Autosave Practice Quiz

A small, AI-assisted browser study tool created while preparing for **WGU D320: Managing Cloud Security**.

**[Open the live D320 quiz](https://cpenas94.github.io/WGU/D320%20Managing%20Cloud%20Security%20CCSP/quiz-autosave/)** · [Study Hub](https://cpenas94.github.io/WGU/) · [Cloud Security notes](../)

## Why this exists

The [WGUEXAMS Cloud Security practice quiz](https://wguexams.github.io/cloud-security/) does not retain an unfinished test across page reloads. This companion tool adds:

- Browser-based autosave and resume for unfinished attempts
- Randomized 20-, 40-, or 117-question sessions
- Flagging, question navigation, scoring, and missed-answer review
- A manual **Choose File** option if the browser blocks fetching the source question bank

## How to use

1. Open the [live quiz on GitHub Pages](https://cpenas94.github.io/WGU/D320%20Managing%20Cloud%20Security%20CCSP/quiz-autosave/), or download [index.html](index.html) to run it locally.
2. The quiz automatically fetches the **pinned 117-question source revision** from WGUEXAMS. An internet connection is required when opening/reloading the quiz.
3. Choose a 20-, 40-, or 117-question session. Answers save to the browser after each selection.
4. Return using the same browser and website address (or same local file location) to resume.
5. If loading fails, the **Choose File** option can import a *compatible historical 117-question-format* HTML copy; the latest original site may use a different format.

**Note:** The question bank is **not included** in this repository. The app reads it from a **pinned historical source revision** (WGUEXAMS commit `bcca625cff8673d8a053068010caeb780fede915`) or from a locally selected compatible HTML file. Internet access is needed for automatic loading; browsers may block cross-origin requests from local files. A fresh question bank must be loaded each time the app opens. Avoid simultaneous tabs and private browsing for reliable progress saving.

## Attribution and scope

- Original questions and explanations: [WGUEXAMS/cloud-security](https://github.com/WGUEXAMS/cloud-security). All rights to that material remain with its creators.
- Companion autosave interface: AI-assisted adaptation developed for personal study.
- No affiliation with WGU, ISC2, or WGUEXAMS.
- This is a study aid, not an official assessment or a verified predictor of exam performance.

## Known limitations

- The application is pinned to a compatible upstream source revision to avoid changes to the latest source format; the pinned URL must remain accessible. The latest WGUEXAMS HTML may not be compatible with the manual import.
- Saved progress is browser/profile-specific and is not synced across devices.
- The current version has not been comprehensively browser-tested.
