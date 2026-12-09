# SERVIQO FAQ

Quick links: [Download](https://github.com/Msumankumar05/serviqo-app/releases/latest) · [Web app](https://serviqo-app-5a680.web.app) · [User guide](USER_GUIDE.md) · [Support](#how-do-i-get-help)

---

## Getting started

### What is SERVIQO?

SERVIQO is an availability-first local services app for Odisha, India. It connects customers with independent local workers who are available in their area or within 15 km. You can book a specific worker directly or broadcast one request to nearby available workers.

### Is SERVIQO free?

Yes during the Odisha launch. Contact unlock is free, and SERVIQO does not collect the service payment. You pay the worker directly for the work.

### Do I need an account?

Yes. You can sign up with email and password, Google, or a phone number and OTP. An account is needed to create bookings, receive notifications and manage your history.

### Which areas are supported?

The launch base is Gunupur, Odisha. The area picker also includes Rayagada, Paralakhemundi, Bhubaneswar, Cuttack, Brahmapur and All Areas. Broadcast requests reach workers in the same service area or within 15 km.

### Which services are available?

There are 15 categories: plumber, electrician, mechanic, carpenter, painter, AC technician, refrigerator technician, washing machine technician, mobile repair, computer/laptop repair, cleaning service, RO/water purifier technician, appliance repair, fitter and other services such as welder, CCTV, mason/tiles, pest control and gardener.

### Do I need Google Maps?

No. Enter your address manually. The Google Maps picker is disabled in the launch build.

### Is there an iPhone app?

There is no native iOS app at launch. The web app works in Safari on iPhone and can be added to the home screen.

### Is SERVIQO on Google Play?

The Play Store release is in preparation. The current Android build is available as a direct APK from the [release page](https://github.com/Msumankumar05/serviqo-app/releases/latest).

### What Android version do I need?

Android 7.0 (API 24) or newer.

### How big is the download?

About 6.6 MB (6,915,364 bytes) for the current APK.

### Can I use SERVIQO without giving location access?

Yes. Deny the location prompt and choose your service area manually.

---

## Booking

### How do I book a worker?

Open the worker's profile, tap **Book now**, choose a date and optional time slot, enter your address and describe the problem. During the launch, the booking is confirmed immediately and the worker's phone number is revealed.

### What is a broadcast request?

A broadcast lets you describe the job once instead of choosing a worker. SERVIQO notifies available workers in that category who are in the same area or within 15 km.

### What does "first acceptance wins" mean?

The first worker to accept the request is connected. Acceptance is handled in a transaction, so two workers cannot claim the same job.

### How far is 15 km?

Broadcast requests reach workers in your service area or within a 15 km radius of the configured area. If a distance cannot be calculated, the app does not invent one.

### Can I book for today?

Yes, if a worker is available. Choose today's date in the booking form. Availability depends on the worker being online.

### Can I book for a future date?

Yes. Choose the preferred date and, if the worker offers slots, a time slot.

### Can I choose a time slot?

Yes when the worker provides slots. Otherwise, leave it flexible and coordinate with the worker by phone.

### Can I cancel a booking?

Yes. Open **My Bookings**, select the booking and tap **Cancel**. You can also cancel a broadcast request while it is searching.

### Can I reschedule a booking?

There is no separate reschedule button. Contact the worker to agree a new time, or cancel the booking and create a new one. If you cancel, the worker's job view is updated.

### What if no worker accepts my broadcast?

Availability may be limited during the launch. You can cancel the request and try again later. Broadcast requests expire after 24 hours.

### What if the worker does not show up?

Try calling the worker from **My Bookings**. If you cannot reach them, cancel the booking and report the issue to support. Do not share your OTP or banking details with anyone.

### How do I contact the worker?

After a booking is confirmed, open **My Bookings** and use **Call** or **WhatsApp**. The worker's number is shown there.

### Does SERVIQO collect the service payment?

No at launch. SERVIQO does not collect the service payment. The contact unlock is free, and you pay the worker directly after the visit.

### Can I pay by cash or UPI?

Payment is agreed directly with the worker. Use whatever method you both agree on. SERVIQO does not process the service payment at launch.

### What if I have a problem with a worker?

Report it to **sankeryadpolaki@gmail.com**. Include the booking ID and a short description. Do not post another person's private details publicly. You can also leave an honest rating after completion.

---

## Workers and trust

### Are workers verified?

Some worker profiles show verified or background-verification badges when SERVIQO has completed that check. A badge is shown only when it has been set; not every worker has one. Always use your own judgement and agree the scope and price before work starts.

### Are reviews real?

Reviews are submitted by customers after completed bookings and can be moderated by SERVIQO. The app does not generate ratings or reviews.

### How do I become a worker?

Create an account, open **Profile → Work With Us**, and submit your name, mobile number, category, experience, service area, bio and photo. The SERVIQO team reviews the application. You will receive an in-app notification when it is approved or rejected.

### Do workers pay to receive jobs?

There is no worker subscription or commission inside the app at launch. Workers receive direct bookings and broadcast requests after approval and can turn availability on or off.

### Why do I see no workers?

Worker onboarding is in progress. The app shows only workers who are online and available in your area or within 15 km. It does not show placeholder or fake workers. Try another category, choose **All Areas**, or check back later.

---

## Privacy and account

### Who can see my phone number and address?

Your contact details are not shown publicly. For a broadcast request, workers see the request summary — your name, service area and problem description — before accepting. Your full address and phone number become available after a worker accepts. The worker assigned to your direct booking also receives your booking details.

### How do I delete my account?

Open **Profile → Delete account** and confirm with your password or Google sign-in. You can also use the public [Data Deletion](https://serviqo-app-5a680.web.app/data-deletion) page without opening the app.

### What languages are supported?

English, Hindi, Telugu, Tamil, Kannada, Malayalam, Marathi, Bengali, Gujarati, Punjabi, Odia, Assamese and Urdu. Urdu switches the interface to right-to-left.

### Does SERVIQO show ads?

No. SERVIQO does not show third-party ads in the app.

### Does the app work offline?

The web app can open its cached shell offline, but live availability, bookings and notifications need an internet connection.

### How do I report a bug or security issue?

For a bug, open a [support issue](https://github.com/Msumankumar05/serviqo-app/issues) or email **sankeryadpolaki@gmail.com**. For a security vulnerability, follow the [security policy](SECURITY.md) and do not post exploit details publicly.

### Why is the app not on Google Play yet?

The Play Store release is in preparation. The current signed Android build is distributed directly from the GitHub release page so users can try it now.

### Will I lose my data if I switch from the APK to Google Play?

Your account and booking data are stored in your SERVIQO account, not only on the phone. Uninstalling the APK removes local app data such as the saved language preference. Sign in again after installing the Play version. Uninstall the direct APK first if Google Play reports a signature conflict.

### Can I use SERVIQO on a desktop?

Yes. Open the web app in a modern desktop browser.

---

## How do I get help?

- **User guide:** [USER_GUIDE.md](USER_GUIDE.md)
- **Email:** [sankeryadpolaki@gmail.com](mailto:sankeryadpolaki@gmail.com)
- **Issues:** [Open a support issue](https://github.com/Msumankumar05/serviqo-app/issues)
- **Web app:** https://serviqo-app-5a680.web.app
- **Release notes:** [RELEASE_NOTES.md](RELEASE_NOTES.md)
