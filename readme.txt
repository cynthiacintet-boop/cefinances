SavvySave 2.1 integration prototype

Contents
- SavvyGoals2.html: existing app with an M-PESA parser prototype and WebView bridge entry point.

Important
- A web page cannot independently read Android SMS messages. The native Android application must implement a consent-based SMS receiver and pass new M-PESA messages to window.handleMpesaSms(message).
- This prototype stores transactions in browser localStorage, matching the existing application. It is not yet a cloud-sync implementation.
- The parser is an initial format-specific prototype. Validate against real, redacted Safaricom message examples before relying on it.
- No SMS permission is requested by this HTML file. Do not add broad SMS access without reviewing Google Play policy and Kenya data-protection requirements.

Next required source
The Android Studio project (Gradle files, manifest, and MainActivity) is needed to implement automatic SMS reception.
