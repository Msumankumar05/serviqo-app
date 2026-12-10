# SERVIQO Release Notes

## v1.2.1 — 10 December 2026

**Status:** Current public build  
**Android package:** `com.serviqo`  
**Version:** 1.2.1 (versionCode 11)  
**Web app:** https://serviqo-app-5a680.web.app  
**APK:** [Download SERVIQO-v1.2.1.apk](https://github.com/Msumankumar05/serviqo-app/releases/download/v1.2.1/SERVIQO-v1.2.1.apk)

### What's new

- **Updated Privacy Policy.** The in-app policy is now the December 10, 2026 version, with 15 sections covering collection, use, sharing, retention, deletion, permissions and user rights.
- **Official support email.** Privacy, Terms and Data Deletion now use **serviqoapp@gmail.com**.
- **PWA cache refresh.** The web app cache is now `serviqo-pwa-v13`.
- **All v1.2 features included.** Availability-first booking, broadcast requests, first acceptance wins, free launch contact unlock, manual address entry, 13 languages and the cream/forest/sage design.

### Web and Android

- Android build signed and verified as `com.serviqo`, versionCode 11, versionName 1.2.1.
- Minimum Android version: 7.0 (API 24).
- Target SDK: 36.
- APK size: 6,918,068 bytes (about 6.6 MB).
- APK SHA-256:

```text
5ce737edc6953a7158fe764e4f84b4ac358941499b63f4ebd14534134248342b
```

- Play AAB SHA-256:

```text
728f326283940f64c1a1268a4f56dc7f9ff5d4ca533a1ef29e6582eb111437bb
```

### Install or update

1. Download `SERVIQO-v1.2.1.apk` from the [release page](https://github.com/Msumankumar05/serviqo-app/releases/latest).
2. Open the file on an Android 7.0+ phone.
3. Allow installs from your browser or file manager if prompted.
4. Install and open SERVIQO.

Existing v1.2 sideload users can install this build as an update because it is signed with the same key.

For the web version, open https://serviqo-app-5a680.web.app.

---

## v1.2 — 09 December 2026

**Status:** Previous public build  
**Android package:** `com.serviqo`  
**Version:** 1.2 (versionCode 10)  
**Web app:** https://serviqo-app-5a680.web.app  
**APK:** [Download from the v1.2 release](https://github.com/Msumankumar05/serviqo-app/releases/tag/v1.2)

### Highlights

- **Availability-first booking.** Customers see only workers who are online and available in the selected service area or within 15 km.
- **Direct booking.** Choose a specific worker, date, optional time slot, address and job description.
- **Broadcast requests.** Describe the job once and notify every available worker in that category nearby.
- **First acceptance wins.** A transaction ensures that only one worker can claim a broadcast request.
- **Free contact unlock during launch.** The booking is confirmed immediately and the worker's contact is revealed. No ₹5 payment or card details are needed.
- **Manual address entry.** No Google Maps key is required; enter the house/flat, street, landmark, area and pincode.
- **Cream, forest and sage design refresh.** The updated visual system is applied across the customer, worker and admin screens.
- **13-language interface.** English, Hindi, Telugu, Tamil, Kannada, Malayalam, Marathi, Bengali, Gujarati, Punjabi, Odia, Assamese and Urdu, with right-to-left support for Urdu.
- **Public legal pages.** Terms of Service, Privacy Policy and Data Deletion are available without signing in.
- **Installable web app.** The PWA can be added to the home screen on Android and iPhone.
- **Android package `com.serviqo`.** The app identity used for the Google Play release.

### Booking and job flow

1. A customer books a worker directly or sends a broadcast request.
2. A direct booking is confirmed immediately during the free launch.
3. For a broadcast, nearby available workers are notified in the app.
4. The first worker to accept is connected to the customer.
5. The customer calls or messages the worker and pays them directly.
6. The job can be marked complete from either side.
7. The customer can leave a star rating and review.

### Web and Android

- Web app deployed on Firebase Hosting with SPA rewrites for the legal pages.
- Android build signed and verified as `com.serviqo`, versionCode 10, versionName 1.2.
- Minimum Android version: 7.0 (API 24).
- Target SDK: 36.
- APK size: 6,915,364 bytes (about 6.6 MB).
- APK SHA-256:

```text
0f64d16f17f3ac1adef25334d5731ac28053228fb989b4336c9b2c006dd5522c
```

### Verification performed

- TypeScript check and production web build pass.
- Dispatch tests cover same-area matching, the 15 km radius, live-offline overrides, on-call fallback, unknown areas and missing worker accounts.
- Web QA exercised sign-in, direct booking, completion, cancellation, broadcast dispatch, account deletion and the legal pages.
- Firestore ownership and spoofing checks passed with a disposable test account.
- Responsive layouts checked at 320, 360, 390, 412 and 430 px.
- Android APK and AAB signatures verified.

### Known limitations

- **Worker onboarding is in progress.** The public worker list may be limited or empty in some areas. The app does not show fake workers, ratings or prices.
- **Google Play release is pending.** The direct APK is the current Android download. Uninstall it before installing the Play version later because Google Play uses its own signing key.
- **Physical Android testing is pending.** The build is signed and verified, but final Google Sign-In, phone OTP and notification checks on a retail phone are still being completed.
- **Notifications are in-app at launch.** The notification bell is the primary delivery channel. Closed-app push is not enabled yet.
- **No in-app chat.** Customers and workers use phone or WhatsApp after a booking is confirmed.
- **No live GPS tracking.** Addresses are entered manually and there is no live technician map at launch.
- **No native iOS app.** The web app works in Safari on iPhone.
- **Payments are dormant.** Contact unlock is free. The ₹5 UPI/UTR flow is implemented but disabled during the launch.

### Install or update

1. Download `SERVIQO-v1.2.apk` from the [v1.2 release](https://github.com/Msumankumar05/serviqo-app/releases/tag/v1.2).
2. Open the file on an Android 7.0+ phone.
3. Allow installs from your browser or file manager if prompted.
4. Install and open SERVIQO.

For the web version, open https://serviqo-app-5a680.web.app.

### Support

- **Email:** [serviqoapp@gmail.com](mailto:serviqoapp@gmail.com)
- **Issues:** [Open a support issue](https://github.com/Msumankumar05/serviqo-app/issues)
- **User guide:** [USER_GUIDE.md](USER_GUIDE.md)
- **FAQ:** [FAQ.md](FAQ.md)

---

## Privacy policy update — 10 December 2026

The SERVIQO Privacy Policy was updated with an effective date of **December 10, 2026**. It covers the information SERVIQO collects, how it is used and shared, data retention, account deletion, permissions and user rights.

- **Hosted policy:** https://serviqo-app-5a680.web.app/privacy-policy
- **Markdown copy:** [PRIVACY_POLICY.md](PRIVACY_POLICY.md)
- **Official privacy and support email:** **serviqoapp@gmail.com**

The web app, public legal pages and the current **v1.2.1 Android build** all include the updated policy. The older v1.2 APK keeps the policy text it shipped with.

---

## About versioning

v1.2 was the first public build. v1.2.1 adds the December 10, 2026 privacy policy. Future releases will be published as new GitHub releases with updated notes, checksums and installation instructions.
