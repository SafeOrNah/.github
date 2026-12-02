<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png" />
        <img src="assets/banner-light.png" alt="SafeOrNah" width="100%" />
    </picture>
</p>

<p align="center">
    <a href="https://safeornah.app">SafeOrNah</a> tells you whether a link or a file is safe before you open it. Up to 22 security services, the community and an AI give one free verdict: Safe, Meh or Nah.
</p>

<p align="center">
    <a href="https://safeornah.app"><img alt="Website" src="https://img.shields.io/badge/Website-safeornah.app-0a0a0a?style=flat-square" /></a>
    <a href="https://chromewebstore.google.com/detail/safeornah/lcmofijbbcigoeijaedikeppfopigdhp"><img alt="Chrome Web Store" src="https://img.shields.io/badge/Chrome-extension-4285F4?style=flat-square&logo=googlechrome&logoColor=white" /></a>
    <a href="https://addons.mozilla.org/firefox/addon/safeornah/"><img alt="Firefox Add-ons" src="https://img.shields.io/badge/Firefox-add--on-FF7139?style=flat-square&logo=firefoxbrowser&logoColor=white" /></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/safeornah/jnijndophgmhodgndhbegfjdphndbfjb"><img alt="Edge Add-ons" src="https://img.shields.io/badge/Edge-add--on-0078D7?style=flat-square&logo=microsoftedge&logoColor=white" /></a>
</p>

## How it works

- **Many sources, one check.** A link or a file is checked by up to 22 of our 26 security services in parallel, among them VirusTotal, Google Safe Browsing, URLhaus, PhishTank and Quad9. They cover malware, phishing, crypto scams and the warning lists of financial regulators.
- **An AI that investigates.** It looks at the page, the domain registration and GitHub, then sums up what it found, with its sources.
- **The community.** People who already opened the file or visited the site vote Safe or Nah.
- **A browser extension.** It warns you before a dangerous site loads and checks attachments in Gmail and Outlook.
- **One score out of 100.** The services count for 60%, the community for 25% and the AI for 15%. One service finding the target malicious is enough for a Nah, apart from a few lists anyone can add to. The [formula](https://safeornah.app/blog/how-the-score-works) is public.

No account is needed for a first check. The site and the extension speak English, French, German, Spanish, Italian and Portuguese.

## Privacy

- **Files stay on your device by default.** Their SHA-256 fingerprint is computed in the browser, and only the fingerprint is sent to the services. Programs are also scanned with YARA rules right in the browser. A file is uploaded only if VirusTotal does not know it and you choose to send it.
- **Browsing stays private.** The extension checks the sites you visit against a local list of known dangers. A full address only leaves your browser when you ask for an analysis.
- **No ads, no third-party trackers.** Visits are counted by the site itself, without cookies.

## Links

- [safeornah.app](https://safeornah.app)
- [Blog](https://safeornah.app/blog)
- [Service status](https://safeornah.app/status)
- [contact@safeornah.app](mailto:contact@safeornah.app)
