# CALM CLOUD AI — Version 1 integration preview

This package contains the integrated single-file frontend as `index.html`.

## Included in this integration
- Existing CALM CLOUD AI single-page interface and Study Tracker
- AI quiz generator, quiz reports/history, wrong-question practice
- User-entered JEE Main PYQ bank and source-link search panel
- Chat image attachments (up to four per message) and camera picker
- English, Hindi and Kannada browser speech input
- Existing local-browser storage behavior

## Important deployment notes
- This is a static frontend. GitHub Pages does not provide an AI backend, OTP/SMS authentication, cloud database, cross-device sync, or scheduled push notifications.
- The built-in Claude connection works only in an environment that injects the supported `window.claude` runtime (such as the appropriate Claude preview). A public GitHub Pages site needs a separate secure backend at `/api/chat` configured for an AI provider.
- Never put an Anthropic/API key in this HTML or any public GitHub repository.
- The PYQ bank is user-entered. The AI quiz generator creates practice questions and does not retrieve genuine official PYQs.
- Tracker and quiz data are stored in the current browser only; clearing browser storage or changing devices can lose/access different data.
- Use HTTPS for microphone access. Speech recognition availability depends on the browser and language support.

## GitHub Pages quick publish
1. Create a GitHub repository.
2. Upload `index.html` to the repository root.
3. In repository Settings → Pages, select deployment from the `main` branch and `/ (root)`.
4. Save and wait for GitHub Pages to provide the site address.

Do not upload secrets, private student information, or personal documents to a public repository.
