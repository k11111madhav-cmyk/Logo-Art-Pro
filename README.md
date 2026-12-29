# Logo Art Pro

A browser-based logo and apparel design studio.

## Sign-in demo

The current Gmail-only sign-in is a **visual demo**, not real authentication. It accepts a typed address ending in `@gmail.com`, stores it in the current tab's `sessionStorage`, and reveals the studio. It does not contact Google, verify control of an account, or securely protect the editor. Do not use it to protect private data or production features.

For production, connect a real authentication provider with Google sign-in and enforce authorization on a trusted backend. This repository is a static single-page app and does not include that backend or provider configuration.

The homepage includes sample logo styles and an animated, in-page studio walkthrough. The walkthrough is not a recorded video.
