# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Anyone who works across several devices (a Windows or Mac computer, an Android phone, an iPhone or iPad) and keeps needing a piece of text from one on another: a link, an address, a code snippet, a confirmation code, a note. It is built as a public product people sign up for with Google, not a personal tool. The first user is the founder, on a Windows laptop, an Android phone and an iPad.

## Product Purpose
CloudBoard is a cloud clipboard. You copy on one device and paste on another. Sending and grabbing clips matter equally: people open the web app both to push text out and to pick up what they just sent from elsewhere. Success means moving text between devices takes one shortcut or one tap, with no visit to a website needed in the common case.

## Positioning
Normal Ctrl+C stays local. Only a deliberate cloud copy (Ctrl+Alt+C in the browser extension, Share → CloudBoard on Android, an iOS Shortcut) leaves the device, so the history holds only what the person chose to send. There is no native app to install: it is a website that installs as an app, plus an optional browser extension and an iOS Shortcut. Incoming clips arrive as a notification with a Copy action, or straight onto the computer's clipboard with the extension.

## Operating Context
- Desktop: Chrome or Edge with the CloudBoard extension. Ctrl+Alt+C cloud-copies the selection (or the clipboard if nothing is selected); Ctrl+Alt+V types the latest cloud clip into the focused field; a right-click menu and a toolbar popup.
- Android: the web app installed to the home screen, a Share target, notifications with a Copy button.
- iPhone/iPad: the web app added to the Home Screen (iOS 16.4+), notifications that open a Copy sheet, and Shortcuts that call the API with a personal access key.
- The web app is opened briefly and often, in light and dark mode, on phones and desktops.

## Capabilities and Constraints
- Google sign-in (Firebase Auth); clips stored in Firestore; the last 50 clips per user are kept.
- Text only in v1, up to 50,000 characters per clip.
- Devices list with notification status; revocable access keys (`cb_…`) for the extension and Shortcuts.
- Runs entirely on free plans: Firebase Spark and Vercel Hobby. No paid features.
- Plain HTML, CSS and JavaScript with no build step; must stay that way.
- Browsers forbid background clipboard reads, so phones need one tap (Android) or two (iOS) to copy an incoming clip.
- Not yet decided: end-to-end encryption, images and files, a Chrome Web Store listing.

## Brand Commitments
- Name: CloudBoard.
- The shortcuts Ctrl+Alt+C (cloud copy) and Ctrl+Alt+V (cloud paste) are core to the product's identity.
- The founder finds the current interface generic and AI-made-looking, and its finish rough. The redesign must not look like a template.

## Evidence on Hand
No real users, testimonials, metrics or press yet. Sample clips in demo mode are synthetic. Do not invent user counts, reviews or performance claims.

## Product Principles
1. Deliberate, not automatic: only what the person chooses to send leaves the device.
2. One action per move: sending or grabbing a clip should take one shortcut or one tap.
3. No install wall: the website is the product; the extension and Shortcut are optional boosts.
4. Private by default: each person sees only their own clips and devices.

## Accessibility & Inclusion
Keyboard-first on desktop (the product is built around shortcuts). Works in light and dark mode and at phone widths. No specific standard set yet; aim for WCAG 2.1 AA.
