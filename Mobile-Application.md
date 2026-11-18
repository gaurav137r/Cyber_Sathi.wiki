# Mobile Application

## Current state

The current user experience is a React/Vite browser prototype. An **Expo / React Native WebView shell** exists in `apps/mobile/App.tsx` that loads the Vite preview (`http://<host>:8443`), forwards microphone permission requests to Android, and provides a phone-number picker bridge. It is not a released native app and does not yet call the API.

## Intended responsibilities

- Provide microphone permissions and voice capture.
- Offer English/Hindi interaction with a typing fallback.
- Store authentication tokens using platform-secure storage.
- Present review, confirmation, case tracking, and privacy controls.
- Support accessible touch targets and reduced-motion preferences.

## Prototype boundary

The browser prototype demonstrates the journey with simulated transcript, OTP, CAPTCHA, tracking, cases, and community content. It currently does not call the API.

`[TO BE DEFINED]` Expo project structure, supported OS versions, native permission behavior, offline behavior, release process, and device test matrix.

See [Prototype & Project Flow](Prototype-and-Project-Flow), [Technology Stack](Technology-Stack), and [Authentication & Security](Authentication-and-Security).
