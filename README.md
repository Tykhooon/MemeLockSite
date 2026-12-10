# MemeLock website

A responsive static website made with HTML, CSS and a small native JavaScript contact-form handler. No build system, framework, private API key or backend server is needed.

## Files

- `index.html` — main landing page with embedded CSS, app explanation, FAQ and contact form.
- `privacy.html` — privacy policy for the app and website.
- `terms.html` — terms of use.
- `refunds.html` — Apple App Store refund instructions.
- `styles.css` — shared light-blue styling for legal pages.
- `Assets/mamelock_banner.png` — phone artwork supplied in this chat, trimmed to remove transparent margins.
- `Assets/logo.png` — expected logo image path; add your actual PNG. Until then, the site shows an ML fallback mark.
- `Assets/shybear.png` — expected first challenge image path; add your actual PNG. A visual fallback appears until then.
- `Assets/liedetector.png` — expected second challenge image path; add your actual PNG. A visual fallback appears until then.
- `Assets/ASSET-NOTES.txt` — asset replacement instructions.

## Contact form delivery

The homepage question form uses FormSubmit's AJAX endpoint to forward messages to `tykhooon@gmail.com`. It includes an optional reply email field, and the subject is generated from the visitor's message. It uses FormSubmit's default anti-spam/reCAPTCHA protection.

**One-time activation is required:** after the site is published, submit a test message using the form. FormSubmit will send an activation email to `tykhooon@gmail.com`. Open that email and click its activation link. Before activation, FormSubmit holds submissions pending confirmation; after activation it forwards new submissions to the inbox. Check spam/junk if the activation email is not visible.

This form service is a third-party processor for website enquiries only. It is not integrated into the MemeLock iOS app. The Privacy Policy discloses this. FormSubmit docs: https://formsubmit.co/documentation and https://formsubmit.co/ajax-documentation.

## Brand and product details

- Operator: Tykhon Garin.
- Address: Via Tavolari 28, San Benedetto Ullano, CS, 87040, Italy.
- Governing law: Italy, preserving mandatory consumer protections and jurisdiction rights in the consumer's country of residence.
- Reference subscription prices: USD $3.99 weekly and USD $14.99 annually. The actual App Store storefront price and purchase sheet control.
- No developer-operated app user database. The Privacy Policy describes Apple-provided account/device services; confirm that text matches the final app implementation.
- The onboarding age-range question is transient and not retained.
- No in-app third-party analytics, advertising, attribution or crash-reporting SDKs are declared. Open-source confetti code is a visual effect only.

## Before publishing

1. Add your actual `logo.png`, `shybear.png` and `liedetector.png` into the `Assets` folder. Filenames are case-sensitive on GitHub Pages.
2. Verify whether app profile data uses local device storage, iCloud/CloudKit or a combination; update the Privacy Policy to match the shipped code exactly.
3. Confirm the App Store age rating and target audience. “0+” is not an App Store age-rating category; Apple assigns the rating from the App Store Connect questionnaire. Child-directed marketing and processing involving children can trigger additional requirements.
4. Confirm product IDs, subscription durations, localised prices, automatic renewal and any trial terms in App Store Connect.
5. Ensure your app's actual SDKs and Screen Time APIs match the Privacy Policy and App Store privacy disclosures.
6. Confirm whether Apple's Standard EULA or a Custom EULA is selected in App Store Connect.
7. Test the form after publication and activate the recipient address through FormSubmit's confirmation email. Do not treat the form as live until activation is complete.
8. Check the policy text against the released app and obtain legal review. These pages are draft templates, not legal advice.

## Publish using GitHub Pages

For `https://memelock.github.io/`, the GitHub account or organization must be named `memelock` and the repository must be named `memelock.github.io`.

1. Sign in at https://github.com/.
2. Create a **Public** repository named `memelock.github.io` if your username is `memelock`. Otherwise create a repository named `memelock` for a project URL.
3. Extract this ZIP. Open the `memelock-site` folder and upload its **contents** to the root of the repository. `index.html`, legal pages, `styles.css` and `Assets/` must all sit at the repository root.
4. Commit the files to the `main` branch.
5. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
6. When the deployment is ready, open the URL shown on the Pages screen. Enable **Enforce HTTPS** when available.

If your username is not `memelock`, a repository named `memelock` will normally publish at `https://YOUR-USERNAME.github.io/memelock/`.

GitHub Pages publishes static files. Every commit to the selected branch/root republishes the site. Never upload secrets, private app source, signing certificates or customer data.
