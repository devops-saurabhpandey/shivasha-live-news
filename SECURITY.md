# Security and installation status

## Current Android package

- Application ID: `com.shivasha.livenews`
- Android minimum SDK: 23
- The Android app is a WebView wrapper for the public GitHub Pages news directory.
- The manifest currently requests only the Internet permission.
- External links are handed to the device browser.

## Important status

The current GitHub Actions debug APK was blocked by Google Play Protect with the message
" harmful app blocked ". This warning has not been independently diagnosed and must not
be described as a false positive or proof of malware.

Do not ask users to bypass Play Protect or disable device security. Do not distribute
the debug APK as a production installer.

The release workflow currently runs Android lint and creates an **unsigned review APK**.
That artifact is for engineering review only and cannot be installed as a production app.
A production release requires a protected, persistent signing key, secure GitHub Actions
secrets, signing verification, and further security review. Never commit a keystore or
password to this repository.

## App behavior and limitations

- News streams and websites are supplied by third-party publishers.
- The app does not host, scrape, proxy, record, or redistribute publisher video.
- Network access is required.
- Third-party websites control their own content, availability, and privacy practices.
