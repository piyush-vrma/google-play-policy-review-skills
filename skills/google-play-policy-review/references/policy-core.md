# Google Play Core Policy Reference & Dynamic Multi-Year Baseline
> Dynamically maintained baseline. Future policy changes are appended in-place via the Self-Update Protocol.
> Sources: support.google.com/googleplay/android-developer, developer.android.com

---

## Self-Update Protocol Instructions
When Phase 0 web search identifies new policy rules, shifted deadlines, or new API constraints:
1. Prepend a dated update section at the top of the relevant section below:
   ```markdown
   ### [YYYY-MM-DD] POLICY UPDATE
   Source: [Official Google URL]
   Change: [Plain-English explanation of the change]
   Effective Date: [Date]
   ```
2. Annotate any superseded text with strike-through notation:
   `~~[superseded text]~~ ← OUTDATED as of [YYYY-MM-DD], see update above`
3. Append a summary entry to `../policy-sync-log.md`.
4. **Never delete existing entries** — maintain historical records for multi-version compliance auditing.

---

## Table of Contents
1. [Dynamic Rolling Target SDK Engine & Multi-Year Timeline](#rolling-targetsdk)
2. [High-Risk Behaviors & Account Termination Triggers](#high-risk)
3. [Data Privacy, Consent & Data Safety Form](#privacy-data-safety)
4. [Permissions & Restricted APIs](#permissions-apis)
5. [Content Policy & Intellectual Property](#content-ip)
6. [Monetization, Financial & Billing Policies](#monetization-financial)
7. [AI-Generated Content Safeguards](#ai-content)
8. [Special Categories: Status Savers, Media Downloaders & Monitoring](#special-categories)
9. [Official Policy URLs for Live Sync](#policy-urls)
10. [Technical Quality Requirements (Android vitals)](#technical-quality)
11. [Play Console App Content, Testing & Launch Process](#launch-process)

Store listing text and graphics rules live in `store-listing.md`.

---

## 1. Dynamic Rolling Target SDK Engine & Multi-Year Timeline {#rolling-targetsdk}

### [2026-11-07] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/11926878
Change: The optional extension to November 1, 2026 has expired. Every new phone app and every phone app update now has to target API 36 or higher, with no extension left. Wear OS and Automotive need API 35, and Android XR and TV need API 34.
Effective Date: 2026-11-01

### [2026-10-21] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/11926878
Change: The API 36 floor is now live. New phone apps and app updates must target Android 16 (API 36) or higher to be submitted. Existing apps must target API 35 or higher to stay discoverable to users on newer Android versions; they are not removed. Wear OS and Automotive new apps and updates need API 35, Android TV and XR need API 34. ~~An extension to November 1, 2026 can be requested in Play Console.~~ ← OUTDATED as of 2026-11-07, see update above (the extension window has closed)
Effective Date: 2026-08-31

### Google's Rolling One-Year Rule:
New apps and app updates submitted to Google Play must target an API level within **one year of the latest major Android release**:
- Google shifts the minimum accepted target SDK floor annually on **August 31**.
- Submissions targeting an API level below the rolling floor are blocked from Play Console release pipelines.
- Existing live apps targeting legacy APIs become unavailable to new users running newer Android OS versions.

### Multi-Year Target SDK Progression:
| Submission Date Window | Minimum Target SDK Floor | Supported / Future-Proof Target SDKs | Notes |
|---|---|---|---|
| **Aug 31, 2024 – Aug 30, 2025** | API 34 (Android 14) | API 35 | Legacy window |
| **Aug 31, 2025 – Aug 30, 2026** | **API 35 (Android 15)** | API 36, API 37 | ~~Current hard minimum floor~~ ← OUTDATED as of 2026-08-31, see update above |
| **Aug 31, 2026 – Aug 30, 2027** | **API 36 (Android 16)** | API 37, API 38 | ~~Upcoming floor shift~~ Current hard minimum floor (since 2026-08-31) |
| **Post August 31, 2027** | **API 37 (Android 17)** | API 38+ | Rolling forward annually |

### API 37 (Android 17) Behavior Notice:
- Android 17 reached stable release on June 16, 2026. Target SDK 37 is valid, supported, and accepted by Play Console.
- **Large-Screen Behavior Change**: Targeting API 37 removes developer opt-out for orientation and resizability restrictions on displays with `sw > 600dp`. Applications targeting 37 MUST support multi-window and adaptive layouts gracefully.

---

## 2. High-Risk Behaviors & Account Termination Triggers {#high-risk}

### [2026-11-11] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/9899816, https://support.google.com/googleplay/android-developer/answer/9899234, https://support.google.com/googleplay/android-developer/answer/10788890 and https://play.google/developer-distribution-agreement.html
Change: Verified against a full read of the Policy Center. No change in enforcement; these points were missing here:
- **Policy coverage** includes publicly shown developer account details: the developer name and the **landing page of the developer website** listed in Play Console. A website you list is reviewed like app content.
- **Enforcement ladder**: rejection (fix and resubmit; the old version stays live), removal (users, stats and ratings kept after a compliant update), suspension (a strike; users, stats and ratings are lost, and a new package name is needed), termination (all apps removed; never register a new account). Google is not required to warn before suspension or termination. Previously approved apps can be actioned when policies change.
- **Organization accounts are mandatory** for financial products, health apps (medical, human-subjects research), apps approved for `VpnService`, and government apps. Everyone else may use a personal account.
- **Before submission** Play Console Requirements ask for accurate metadata, a privacy policy, a completed Data safety section, working demo credentials for anything behind a login, and registered package names (developer verification).
- **Trader status**: a free app with no ads, purchases or business setup usually fits non-trader. Google's criteria are profit motive, transaction volume, business setup, and legal status such as a D-U-N-S number. Revisit the declaration when monetization starts.
- **Developer Distribution Agreement**: 3.7, an app first offered free must stay free; charging needs a new package (in-app purchases may be added). 4.7, keep a valid support contact; reply within 3 business days (the DDA ties this to paid products; Play Academy applies it to all user questions) and within 24 hours to issues Google marks urgent. 4.6 and 16.5, US export and sanctions law applies to every app.
Effective Date: in force (clarification)

### [2026-11-07] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/17594752 and https://support.google.com/googleplay/android-developer/answer/18100766
Change: Every active developer account, wherever its apps are distributed, must declare trader or non-trader status (EEA and UK consumer law) in Play Console, under Manage account > Account details. New accounts declare when the account is created. Traders also confirm their status for each app under App content. A personal account that declares as a trader has its address and phone number shown on Google Play. If the deadline is missed, Google may block app updates and remove apps globally. Declaring non-trader falsely to avoid verification breaches the Developer Distribution Agreement. Google Play moves to an online marketplace model in the EEA and UK on 2027-03-01. The October 29, 2026 announcement also clarifies Deceptive Behavior: developers and apps may not manipulate the app review process. Android developer verification began in Brazil, Indonesia, Singapore and Thailand on 2026-09-30 and expands globally in 2027, with no exact date yet. Play Console registers about 99% of Play apps automatically.
Effective Date: declarations open November 2026; deadline 2027-02-01

### [2026-10-21] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/17134731 and https://support.google.com/googleplay/android-developer/table/12921780
Change: Under Play Console Requirements, developers must register their Play apps in Play Console to meet Android developer verification requirements. Unregistered apps risk global removal from Google Play. Apps distributed outside Play can also be registered so they install on certified Android devices.
Effective Date: 2026-09-30

### [2026-10-21] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/16926792
Change: New Account Transfer policy. App ownership may only move between developer accounts through the official "Transfer ownership" workflow in Play Console.
Effective Date: announced 2026-04-15

Google deploys automated AI pattern detection across the entire developer ecosystem. Detection of any of the following patterns triggers permanent account-level termination without prior warning:

### Automated Identity & Association Mapping:
- **Hardware Association**: Device fingerprints (MAC, hardware serials) associated with previously terminated accounts.
- **Network Association**: Shared corporate or residential IP subnets linked to bad actors.
- **Financial & Registration Association**: Reusing credit cards, billing addresses, bank accounts, or phone numbers from a banned account.
- **Signing Key Reuse**: Signing APKs/AABs with a keystore associated with a removed app or banned account.
- **Bulk Updating**: Uploading 10+ app updates across an account in a 24-hour window flags automated spam/bot detection.
- **AdMob Interlock**: An account termination on AdMob propagates to the associated Google Play Developer Account.

### Severe Source & Behavioral Triggers:
- **Cloaking / Conditional Execution**: Showing compliant screens during Play review and dynamically unlocking undisclosed features live via Firebase Remote Config or server responses.
- **Dynamic Code Loading (DCL)**: Downloading and executing executable code (`.dex`, `.jar`, `.so`, or native ELF binaries) from outside Google Play via `DexClassLoader` or `System.load()`.
- **Accessibility Service Abuse**: Using `AccessibilityService` for autonomous AI agent action execution (strictly prohibited since Oct 2025). Only bona fide accessibility tools (`isAccessibilityTool=true`) or deterministic rule-based triggers are permitted.

---

## 3. Data Privacy, Consent & Data Safety Form {#privacy-data-safety}

### [2026-11-11] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/9888076, https://support.google.com/googleplay/android-developer/answer/10787469 and https://support.google.com/googleplay/android-developer/answer/9878878
Change: Clarifications verified on the live pages; enforcement is unchanged.
- **Privacy policy format**: an active, public, non-geofenced URL, **not a PDF**, not editable by visitors, clearly titled as a privacy policy, and naming the developer entity shown on the store listing (or the app). It must give a privacy contact, the data accessed, collected, used and shared, the parties it goes to, secure handling, and retention and deletion. It must cover everything, not just what the Data safety label lists.
- **No-data apps still need** both a privacy policy link (Console field plus in-app link or text) and a completed Data safety form, where they answer that no data is collected or shared.
- **Meaning of "collect"**: data sent off the device, including by bundled libraries or SDKs, even when it never reaches the developer. Data processed only on the device is not collected and is not declared. Settings stored only in app storage count as on-device. The encryption-in-transit and deletion questions appear only after answering Yes to collection.
- **Health apps declaration**: *all* developers must complete it under Policy > App content, including apps with no health features, which declare that.
Effective Date: in force (clarification)

### [2026-11-07] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/18100766 and https://support.google.com/googleplay/android-developer/answer/16706838
Change: The Play Age Signals API is launching globally, after Brazil and some US states, then Australia and Canada. Using it is optional under Play policy, though local laws may require it. An app that uses it may use the age data only to give age-appropriate experiences in the app that received it, not for ads, profiling or analytics. This rule has applied since 2026-01-01.
Effective Date: global rollout announced 2026-10-29

### [2026-10-21] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/17134731
Change: Clarifications with no change in enforcement. User Data requirements (limited use, disclosure, consent) also apply to third-party AI integrations, and the developer stays responsible. Unrated apps are not allowed on Google Play, so the content rating questionnaire is mandatory. The Data safety form has new guidance on disclosing precise and approximate location.
Effective Date: announced 2026-07-15

### Privacy Policy Requirements:
- A valid, publicly accessible HTTPS privacy policy URL must be linked **both** in the Play Console store listing **and** inside the app UI (e.g. Settings, About, or Onboarding screen).
- Must explicitly disclose: data collected, processing purpose, retention period, third-party SDK sharing, and account/data deletion methods.

### Data Safety Form Consistency (Top Cause of Rejections):
- Every piece of personal or sensitive user data collected by the app or third-party SDKs must be declared in the Play Console Data Safety form.
- **Common Omissions Causing Removal**:
  - Failing to declare Google Mobile Ads (AdMob) collecting Device IDs (`AD_ID`) and App Activity.
  - Failing to declare Firebase Analytics or Crashlytics collecting crash logs, device diagnostics, and instance IDs.
  - Failing to declare location data accessed by mediation SDKs.

### Prominent In-App Disclosure & Consent:
- When personal or sensitive data (precise location, contacts, phone state, media files) is collected for reasons not intuitively obvious from the app's core purpose, a prominent disclosure dialog must be displayed **before** the OS permission prompt.
- The disclosure must:
  1. Appear in the normal flow of the app without requiring navigation to a menu.
  2. Describe the exact data being accessed and the specific feature benefiting.
  3. Require affirmative, explicit user action (e.g., "Accept", "Grant") — dismissing on outside tap is prohibited.

### Mandatory Account Deletion (Play Policy & Apple 5.1.1v Equivalent):
- If the app enables users to create an account, it MUST provide:
  1. An in-app mechanism for users to delete their account and associated data.
  2. A dedicated web URL deletion request form declared in the Play Console Data Safety section.

---

## 4. Permissions & Restricted APIs {#permissions-apis}

### [2026-11-07] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/18100766 and https://support.google.com/googleplay/android-developer/table/12921780
Change: Changes from the October 29, 2026 policy announcement:
- **Local Network permission (new):** Only for apps that need it for core functionality when device pickers are not enough. Apps targeting Android 17 (API 37) or higher must file a Play Console declaration. Deadline 2027-08-25.
- **Manage Contacts permission (new):** Only for core functionality when system pickers are not enough, with a Play Console declaration. Other apps must use narrowly scoped platform intents. Deadline 2027-08-25.
- **AppFunctions API (new):** AppFunctions must follow every Play policy. They must not deceive or manipulate AI agents, bypass security controls, or interfere with other apps. Deadline 2027-04-14.
- **Location (clarified, mandatory 2027-01-27):** Request the minimum scope. Apps targeting API 37 or higher must use the location button for one-time or infrequent precise location, and declare the `onlyForLocationButton` flag. An app that keeps `ACCESS_FINE_LOCATION` must explain in a Play Console declaration why coarse location or the button is not enough.
- **SMS and call log (updated):** New exception for government or authorized mobile network operator apps that use `READ_CALL_LOG` for Quality of Service reporting. The SMS User Consent API is added as a verification alternative. Apps using the backup-and-restore exception must show they restore to the default handler. Phone-call verification stops being a permitted use on 2027-01-27.
- **All Files Access (`MANAGE_EXTERNAL_STORAGE`) and Accessibility API (`isAccessibilityTool`):** The text is clarified, and enforcement does not change.
Effective Date: at least 30 days from 2026-10-29 unless a later date is listed

### [2026-10-21] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/table/12921780
Change: The Contacts and Location enforcement date is **January 27, 2027**, not October 2026. Two more changes take effect on the same date. Account verification by phone call is no longer an allowed use of `READ_CALL_LOG`; use the Digital Credentials API or the SMS Retriever API instead. Geofencing is removed as an approved foreground service use case; use the Geofence API instead.
Effective Date: 2027-01-27

All permissions must adhere to the principle of minimum privilege. Declaring unused or unjustified permissions is a direct violation of the Permissions Policy.

### High-Risk & Restricted Permissions:

```xml
<!-- 🔴 Prohibited without core-function justification & approved Declaration Form -->
<uses-permission android:name="android.permission.READ_SMS" />
<uses-permission android:name="android.permission.RECEIVE_SMS" />
<uses-permission android:name="android.permission.SEND_SMS" />
<uses-permission android:name="android.permission.READ_CALL_LOG" />
<uses-permission android:name="android.permission.WRITE_CALL_LOG" />
<uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />
<uses-permission android:name="android.permission.MANAGE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.BIND_ACCESSIBILITY_SERVICE" />
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
```

### Permission Specifics:
- **SMS / Call Log**: Permitted only if the app is the default SMS/Phone handler. If used solely for OTP SMS verification, you MUST use the **SMS Retriever API** or **SMS User Consent API** (zero permissions required).
- **Photo & Video Access**:
  - `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO` are prohibited for one-time or infrequent photo access (e.g. uploading a profile picture).
  - Apps MUST use the system **Photo Picker** (`ActivityResultContracts.PickVisualMedia`).
- **Contacts (~~October 2026~~ ← OUTDATED as of 2026-10-21, see update above; January 27, 2027 Enforcement)**:
  - Apps targeting Android 17+ (API 37+) must utilize the new **Contact Picker** (`Intent.ACTION_PICK_CONTACTS`).
  - `READ_CONTACTS` is restricted to apps whose primary core function requires full address book access, subject to Play Console declaration.
- **Location & Location Button (~~October 2026~~ ← OUTDATED as of 2026-10-21, see update above; January 27, 2027 Enforcement)**:
  - Apps requiring one-time precise location must utilize the OS **Location Button**.
  - `ACCESS_BACKGROUND_LOCATION` requires rigorous proof that background tracking is indispensable to the core service, a comprehensive declaration form, and a walkthrough video demonstration.
- **Package Visibility (`QUERY_ALL_PACKAGES`)**:
  - Prohibited for standard apps. Apps must specify exact target packages using the `<queries>` element in `AndroidManifest.xml`.
- **Foreground Services (API 34+)**:
  - Every foreground service must declare an explicit `android:foregroundServiceType` in the manifest and request the corresponding `FOREGROUND_SERVICE_<TYPE>` permission. The runtime service invocation must strictly match declared types.

---

## 5. Content Policy & Intellectual Property {#content-ip}

### [2026-12-15] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/19029379 (Developer Program announcement: December 9, 2026) and https://support.google.com/googleplay/android-developer/answer/17006354 (Deceptive Behavior)
Change: The Deceptive Behavior policy now names **government seals** among the fake documents an app may not generate or help create, next to identity cards and driver's licences (section 3.1, Enabling Dishonest Behavior). This is about apps that produce or edit documents, for example ID, certificate or letter makers, not about an app's own graphics. A separate rule in the same policy (Misleading Claims) still bans falsely claiming affiliation with a government entity, which covers seals or emblems used in an icon, listing or app to imply official status.
Effective Date: in force (clarification; the announcement gives no separate date)

### [2026-11-11] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/9888072, https://support.google.com/googleplay/android-developer/answer/6320428, https://support.google.com/googleplay/android-developer/answer/9898783 and Play Academy "Introduction to Intellectual Property"
Change: Clarifications; enforcement is unchanged.
- **Copyright basics**: ideas, facts, processes, names, titles and short phrases are not copyrightable (trademark may still apply). Secure rights to every element you didn't create, background music included. A credit line or "no infringement intended" is not permission. Naming a source (for example a problem title and number from a coding site) is not copying it.
- **Advance notice to App Review** (6320428) is accepted only for: licensed third-party IP, government authorization (sent by the government entity), a healthcare organization's permission, a Korea GRAC certificate for casino-style games, an accessibility service explanation, validated non-profit status, law enforcement documentation, or regulator documentation. Other requests may get no reply.
- **Functionality, Content, and User Experience** has exactly two sections: Limited Functionality and Content (no static text-only or PDF-style apps, no do-nothing apps, no near-empty single-asset apps) and Broken Functionality (no apps that fail to install, load or respond). An app with real interaction (navigation, quizzes, search, diagrams) clears the first section.
- **Store listing rules**: see `store-listing.md` for the Metadata policy and the Play Academy listing courses.
Effective Date: in force (clarification)

### [2026-10-21] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/table/12921780
Change: The Age-Restricted Content and Functionality and Child Safety Standards policies now cover anonymous and random chat apps, and the Families policy forbids anonymous chat apps from targeting children.
Effective Date: 2026-08-26

### Absolute Zero Tolerance:
- **CSAM (Child Sexual Abuse Material)**: Instant termination and criminal referral.
- **Hate Speech & Terrorist Promotion**: Severe discrimination or violent extremism.

### Intellectual Property (IP) & Impersonation:
- **No Trademark Infringement**: Never use registered trademarks (e.g., "WhatsApp", "Instagram", "TikTok", "YouTube") in the app title, package name, or launcher icon.
  - ❌ "WhatsApp Status Saver" → ✅ "Status Saver for WA Media" or "Media Saver Pro"
- **App Icons & Assets**: Do not mimic the iconography, color schemes, or assets of official apps.
- **Store Listing Metadata**:
  - Title: 30 characters maximum, no promotional buzzwords ("Free", "Best", "#1", ALL CAPS, emoji).
  - Description: Accurate representation without keyword stuffing.

---

## 6. Monetization, Financial & Billing Policies {#monetization-financial}

### [2026-11-11] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/9876821 and https://support.google.com/googleplay/android-developer/answer/9858738
Change: The Financial Services policy text says "any app that contains any financial features must complete the Financial features declaration". It is not stated as mandatory for every app. If Play Console lists the form under App content for an app without financial features, answer it with "no financial features" rather than skipping it. Free apps with no purchases, tips, donations or payment links have no Payments-policy obligations.
Effective Date: in force (clarification)

### [2026-11-07] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/18100766 and https://support.google.com/googleplay/android-developer/table/12921780
Change:
- **Subscriptions with ongoing eligibility-based discounts** (for example student plans) must clearly state who is eligible, how eligibility is verified, and how the price and benefits change when eligibility ends. Deadline 2027-01-27.
- **Payments:** New guidance on how the Payments policy applies to apps that make digital purchases through AI or agentic experiences.
- **Cryptocurrency:** The Hong Kong Virtual Asset Trading Platform licence is now accepted, and a new "Additional Options" section covers apps that qualify for local regulatory exemptions.
- **Japan:** Developers who sell into or out of Japan must complete the authorization form by 2026-12-01, or their payments are held globally.
- **Families Self-Certified Ads SDK Program:** Open to new applicants. The SDKs that take part are listed in the Help Center and the SDK Index.
Effective Date: see each item

### Google Play Billing vs. External Gateways:
- **Digital Goods & Services**: Unlocking app functionality, virtual currencies, digital content, subscriptions, or cloud features MUST use **Google Play Billing Library v7+**.
- **External Payment Gateways (Stripe, PayPal, Braintree, Crypto)**:
  - Allowed ONLY for physical goods (e-commerce, food delivery, physical rides) or real-world physical services.
  - Using Stripe/PayPal to unlock digital features is an instant removal/termination trigger.

### Subscription Transparency:
- Paywall screens must display explicit terms before any purchase button:
  1. Exact price per billing period (e.g., "$4.99 / month").
  2. Renewal terms and grace period details.
  3. Free trial duration and the exact billing charge when the trial concludes.
  4. Clear instructions on how to cancel in Google Play Subscriptions Center.

### Financial Services & Loan Requirements:
- ~~**Mandatory Declaration**: ALL apps must submit the Financial Features Declaration in Play Console (declare "None" if inapplicable).~~ ← OUTDATED as of 2026-11-11, see update above (required for apps with financial features; answer it if Console shows it)
- Personal loans with APR >= 36% (US) or loan terms < 60 days are banned.
- Loan apps are strictly forbidden from accessing contacts, photos, or media storage permissions.

---

## 7. AI-Generated Content Safeguards {#ai-content}

For applications generating text, images, code, or audio via generative AI (OpenAI, Gemini, Anthropic, local LLMs):
1. **User Interface Disclosure**: Clearly inform users when content is AI-generated.
2. **Content Safeguards**: Implement content filtering against prohibited content (CSAM, malware generation, election disinformation).
3. **In-App Reporting**: Provide an immediate in-app flagging/reporting mechanism for offensive AI output.
4. **Data Safety**: Disclose prompt transmission to third-party AI APIs in the Data Safety form.

---

## 8. Special Categories: Status Savers, Media Downloaders & Monitoring {#special-categories}

### Status Savers & Downloaders:
- Must only access media files already stored on the device using scoped storage or MediaStore.
- Banned from making HTTP requests or web scraping private social network APIs.
  - *Deep link distinction*: Passing `wa.me/<number>` to `Intent(ACTION_VIEW)` to launch the official app is permitted, provided no network HTTP request is performed by the helper app.
- Must not facilitate downloading DRM-protected copyright streams (e.g. YouTube video downloaders are banned under Developer Distribution Agreement section 3.3).

### Monitoring & Stalkerware:
- Covert surveillance or adult tracking apps are banned.
- Legitimate parental controls or enterprise device management must:
  1. Declare `isMonitoringTool="true"` metadata in the manifest.
  2. Display a persistent user-visible notification whenever monitoring is active.

---

## 9. Official Policy URLs for Live Sync {#policy-urls}

- **Policy Announcements (Real-time updates)**:
  `https://support.google.com/googleplay/android-developer/announcements/13412212`
- **Developer Program Policies**:
  `https://support.google.com/googleplay/android-developer/answer/9904549`
- **Target API Level Requirements**:
  `https://support.google.com/googleplay/android-developer/answer/11926878`
- **Permissions & Sensitive APIs**:
  `https://support.google.com/googleplay/android-developer/answer/16558241`
- **Contacts Permissions Policy**:
  `https://support.google.com/googleplay/android-developer/answer/16935362`
- **180-Day Appeal Policy**:
  `https://support.google.com/googleplay/android-developer/answer/16659089`
- **Data Safety Requirements**:
  `https://support.google.com/googleplay/android-developer/answer/10787469`
- **AdMob IAB TCF Compliance**:
  `https://support.google.com/admob/answer/15269273`
- **Policy Deadlines table**:
  `https://support.google.com/googleplay/android-developer/table/12921780`
- **Policy announcement: October 29, 2026**:
  `https://support.google.com/googleplay/android-developer/answer/18100766`
- **Trader status declaration**:
  `https://support.google.com/googleplay/android-developer/answer/17594752`
- **Technical quality requirements (memory, DEX, zero-tap sign-in)**:
  `https://support.google.com/googleplay/android-developer/answer/17492799` (Google says it will soon be deprecated; memory and DEX details have moved to the Product Requirements pages below)
- **Developer Program announcement: December 9, 2026**:
  `https://support.google.com/googleplay/android-developer/answer/19029379`
- **Product Requirements (topic)**:
  `https://support.google.com/googleplay/android-developer/topic/18850941`
- **Product Requirements: memory usage and DEX code optimization**:
  `https://support.google.com/googleplay/android-developer/answer/18852573`
- **Product Requirements enforcement**:
  `https://support.google.com/googleplay/android-developer/answer/18948494`
- **Deceptive Behavior policy**:
  `https://support.google.com/googleplay/android-developer/answer/17006354`
- **Android memory limits (Android 17, platform side)**:
  `https://android-developers.googleblog.com/2026/08/app-broader-memory-limits.html`
- **App testing requirements for new personal accounts (12 testers / 14 days)**:
  `https://support.google.com/googleplay/android-developer/answer/14151465`
- **Policy Center (all policy pages)**:
  `https://play.google/developer-content-policy/`
- **Advance notice to App Review**:
  `https://support.google.com/googleplay/android-developer/answer/6320428`
- **Export compliance**:
  `https://support.google.com/googleplay/android-developer/answer/113770`
- **Metadata policy**:
  `https://support.google.com/googleplay/android-developer/answer/9898842`
- **Functionality, Content, and User Experience**:
  `https://support.google.com/googleplay/android-developer/answer/9898783`
- **Financial Services policy**:
  `https://support.google.com/googleplay/android-developer/answer/9876821`
- **Health Content and Services (Health apps declaration)**:
  `https://support.google.com/googleplay/android-developer/answer/9878878`
- **Play Academy collections (sign-in needed for course content)**:
  `https://playacademy.exceedlms.com/student/collection/260728-prepare`, `.../260730-launch`, `.../260732-grow`, `.../261491-earn`, `.../263275-google-play-policy`, and `https://playacademy.exceedlms.com/student/path/265136-play-console-features`

---

## 10. Technical Quality Requirements (Android vitals) {#technical-quality}

### [2026-12-15] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/19029379 (Developer Program announcement: December 9, 2026), https://support.google.com/googleplay/android-developer/answer/18852573 (memory and DEX), https://support.google.com/googleplay/android-developer/answer/18948494 (enforcement) and https://android-developers.googleblog.com/2026/08/app-broader-memory-limits.html
Change: Memory and DEX are now **Product Requirements**, a new part of the Developer Program, with a fixed deadline. The measurement rules and enforcement differ from the 2026-11-07 entry below.
- **Deadline**: apps and games must comply by **2027-02-15**. Enforcement starts on that date.
- **Memory measurement**: the daily 90th percentile (P90) over a **rolling 7 days**, on phones and tablets, reported from devices on **Android 16+**. Every app version with data is evaluated. Anonymous RSS covers the Java or Kotlin heap and native allocations; swap is compressed memory (zRAM). Check it in Play Console under Android vitals > overview > Memory, or through the Play Developer Reporting API.
- **Tiers with no memory limit**: devices with under 4 GB of physical RAM (total memory below 3200 MB), devices above 16 GB (total memory above 18432 MB), and the cached state. Each tier includes its lowest value, and a device's total memory can be lower than its advertised RAM.
- **Games have their own, higher memory limits** (P90, Anon RSS + Swap):

  | RAM tier | Foreground | User-perceived service | Background |
  |---|---|---|---|
  | 4 GB | 2.25 GB | 2.0 GB | 2.0 GB |
  | 6 GB | 2.75 GB | 2.5 GB | 2.5 GB |
  | 8 GB | 3.5 GB | 2.75 GB | 2.75 GB |
  | 12 GB | 4 GB | 3.2 GB | 3.2 GB |
  | 16 GB | 5 GB | 3.5 GB | 3.5 GB |

- **App or game** is decided by the category chosen in Store settings. Choosing a category that doesn't match the app's core function to get the game limits violates the Metadata policy.
- **Bitmap memory**: no limit in the foreground. Apps should release bitmaps when not in the foreground (on `TRIM_MEMORY_UI_HIDDEN`), decode images at display size, use a memory-aware image loader (Coil, Glide), and keep no static references to `Bitmap` or `View` objects.
- **DEX**: the 25% optimization, shrinking and obfuscation minimum applies on **all form factors** to apps with more than 10 MB of DEX code and games with more than 50 MB. A metric Play can't compute for a build isn't evaluated. R8 is strongly recommended but not mandatory; the R8 Configuration Analyzer helps tune keep rules. CI builds can measure slightly differently from local ones. Local estimate: unzip the release APK or AAB and add up the sizes of the `classes*.dex` files.
- **Enforcement** (18948494): one or more of Play Console warnings, limited visibility (reachable only by direct link), limited regions (existing users elsewhere stop getting updates), update limits (fewer review submissions for production, listings, open testing and pre-registration), paused acquisitions (no new installs), rejection of a new app or update, and **removal from Google Play**. Google emails the action with steps to fix or appeal.
- **Programs**: the requirements apply whatever the app's Apps Experience Program or Level Up status. Meeting every memory threshold becomes a condition for keeping that eligibility.
- **Platform side**: Android 17 also enforces per-app memory limits, starting with Pixel and spreading to devices with 4 GB to 16 GB+ of RAM. An app over its limit is swapped to zRAM (jank) and then killed. These kills show in `ApplicationExitInfo` as `REASON_OTHER` with "MemoryLimiter:AnonSwap" in the description.
Effective Date: 2027-02-15 (memory, bitmap, DEX)

### [2026-11-07] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/17492799 and https://developer.android.com/blog/posts/elevating-app-quality-reducing-memory-usage-and-improving-device-migration
Change: New quality requirements were announced on 2026-08-26. Apps that miss them may lose visibility and publishing capabilities, and lose eligibility for the Apps Experience Program and the Level Up program. ~~They are not removed.~~ ← OUTDATED as of 2026-12-15, see update above (removal from Google Play is one of the listed enforcement actions)
Effective Date: ~~February 2027~~ ← OUTDATED as of 2026-12-15, see update above (2027-02-15) (memory, bitmap, DEX); April 2027 (zero-tap sign-in)

**Memory (Anon RSS + Swap), apps:** measured at P90 ~~over a rolling 28 days on Android 13+~~ ← OUTDATED as of 2026-12-15, see update above (daily P90 over a rolling 7 days, reported on Android 16+), phones and tablets only.

| RAM tier | Foreground | User-perceived service | Background |
|---|---|---|---|
| 4 GB | 2 GB | 1 GB | 1 GB |
| 6 GB | 2.25 GB | 1.25 GB | 1.25 GB |
| 8 GB | 2.25 GB | 1.5 GB | 1.5 GB |
| 12 GB | 3.25 GB | 1.75 GB | 1.75 GB |
| 16 GB | 4.25 GB | 2 GB | 2 GB |

**Bitmap memory (P90):** above 200 MB in a user-perceived service or in the background, or above 400 MB when cached, breaks the threshold.

**DEX code optimization:** at least 25% optimization, shrinking and obfuscation (R8 or an equivalent tool). It is enforced only for apps with more than 10 MB of DEX code (games: 50 MB). The App bundle explorer in Play Console shows the values.

**Zero-tap sign-in restoration:** any app with sign-in, optional or mandatory, must restore the signed-in state on a new device using the Restore Credentials API. Apps without accounts, games and permanently private apps are exempt.

**Already enforced:** user-perceived crash rate 1.09% overall (8% per phone model), user-perceived ANR rate 0.47% overall (8% per phone model), excessive partial wake locks 5%, and 64-bit plus 16 KB page-size support for apps with native code.

**16 KB check**: a pure Kotlin or Compose app can still ship native code from a library, for example Compose's `libandroidx.graphics.path.so`. Unzip the AAB or APK and confirm that every `.so` has LOAD segments with `p_align` of at least 16384.

---

## 11. Play Console App Content, Testing & Launch Process {#launch-process}

### [2026-11-11] POLICY UPDATE
Source: https://support.google.com/googleplay/android-developer/answer/14151465, https://support.google.com/googleplay/android-developer/answer/9898843, https://support.google.com/googleplay/android-developer/answer/9893335 and the Play Academy Prepare, Launch and Play Console features courses
Change: New section collecting what every submission must complete. Enforcement is unchanged.

**App content forms (Policy > App content)**, all answered before the first release:
| Form | Required for | Notes |
|---|---|---|
| Privacy policy | Every app | Same URL as the in-app link |
| App access | Every app | Reusable, non-expiring English credentials for anything behind a login; otherwise "All functionality is available without any access restrictions" |
| Ads | Every app | "Contains ads" includes ads for your own other apps |
| Content rating (IARC) | Every app | Category: Game, Social or Communication, or All Other App Types. Unrated apps are removed. Retake it when content or features change. Appeal a rating through the link in the certificate email |
| Target audience and content | Every app | Only age groups the app is designed for. Any group under 13 brings in the Families policies and up to 7 extra review days. 18+ apps may restrict declared minors. Check that listing graphics don't unintentionally appeal to children |
| Data safety | Every app | "No data collected" is a valid answer only if no code or SDK sends data off the device |
| Health apps | Every developer | Declare no health features when there are none |
| Financial features | Apps with financial features | Answer it if Console lists it |
| Government apps, News apps | Every app | Usually "No" |
| Advertising ID | Apps targeting API 33+ | "No" only if the merged manifest has no `com.google.android.gms.permission.AD_ID` |
| Permission declarations | Apps with restricted permissions | Appear automatically after an upload that requests them |

**New personal accounts** (created after 2023-11-13): run a closed test with at least 12 testers who stay opted in for 14 days in a row (opting out resets the count). Then apply for production access in three parts: the closed test (recruiting, engagement, feedback and how it was collected), the app (specific audience, value, expected first-year installs), and readiness (changes made, how you decided). Google replies within 7 days. Production, pre-registration and open testing stay locked until then. The Play Academy course "Test your app with users to get feedback" still says 20 testers, which is outdated; the Help Center number is 12.

**Account setup**: identity verification takes 1 to 2 business days and payment up to 48 hours. Country, currency and the sign-in Google account can't change later. Personal accounts verify an email and a phone number and show a public developer name.

**Release mechanics**: "Create new release" stays disabled until the Dashboard setup tasks are done. Play app signing is configured on the first release; by default Google generates the app signing key, and the key that signs the first upload becomes the upload key. Each upload needs a higher `versionCode`. Release notes must not be promotional or ask users to act (no "rate us"). Changes saved in Console wait in Publishing overview > "Changes ready to send for review" until you send them. Staged rollout and managed publishing apply to updates only. Review times are longer for new accounts and for apps whose audience includes children.

**Export compliance** (113770): Play has no export declaration, but US export law can apply to any app distributed from Play. Encryption used only to protect the app's own content (for example AES-GCM on bundled assets in an app whose purpose isn't information security) usually needs no action. This isn't legal advice.

**Support after launch**: a valid contact email on the listing; reply to users within 3 business days and to urgent Google messages within 24 hours. Review replies must not contain links, email addresses or codes, and must never ask for a higher rating. Google's developer support answers in English, Chinese, Japanese and Korean.
Effective Date: in force
