# Policy Sync Log — Google Play Policy Review Skill
> Maintained automatically by the skill during Phase 0 live sync runs.
> Preserves all historical policy evolutions across multi-year cycles. Never delete entries.

---

## [2026-12-15] Policy Sync — December 9, 2026 Developer Program announcement, Product Requirements
Sources checked:
- https://support.google.com/googleplay/android-developer/announcements/13412212 (Announcements: December 9, 2026 is the only one newer than October 29, 2026)
- https://support.google.com/googleplay/android-developer/answer/19029379 (Developer Program announcement: December 9, 2026)
- https://support.google.com/googleplay/android-developer/topic/18850941 (Product Requirements topic)
- https://support.google.com/googleplay/android-developer/answer/18852573 (Memory usage and DEX code optimization)
- https://support.google.com/googleplay/android-developer/answer/18948494 (Product Requirements enforcement)
- https://support.google.com/googleplay/android-developer/answer/17492799 (Technical quality requirements, to be deprecated)
- https://support.google.com/googleplay/android-developer/answer/17006354 (Deceptive Behavior)
- https://android-developers.googleblog.com/2026/08/app-broader-memory-limits.html (Android 17 memory limits, 2026-08-19)

### Merged into references/policy-core.md (3 updates) and SKILL.md:
1. **§5 Content**: Deceptive Behavior now names government seals among the fake documents an app may not generate or help create (3.1 Enabling Dishonest Behavior). The ban on falsely claiming government affiliation (Misleading Claims) is unchanged.
2. **§10 Technical quality**: memory and DEX are now Product Requirements with a 2027-02-15 deadline. Memory is the daily P90 over a rolling 7 days on Android 16+; games have their own higher table; the Store settings category decides app or game; DEX applies on every form factor; enforcement can go as far as removal; AEP and Level Up eligibility depend on meeting the memory thresholds.
3. **§9 URLs**: the announcement, the Product Requirements topic, 18852573, 18948494, Deceptive Behavior and the Android memory limits post. 17492799 is marked as being deprecated.
4. **SKILL.md**: Phase 0 searches for "Developer Program announcement" and "Product Requirements" and reads the announcements list directly; two new 🟠 High checks (Product Requirements, fake documents and government affiliation); the R8 check moves up to High above 10 MB of DEX from 2027-02-15.

### Superseded:
- "Measured at P90 over a rolling 28 days on Android 13+" in §10 (2026-11-07 entry) is outdated; it is the daily P90 over a rolling 7 days, reported on Android 16+.
- "They are not removed" in §10 (2026-11-07 entry) is outdated; removal from Google Play is one of the listed enforcement actions.
- "February 2027" for memory, bitmap and DEX is now the exact date 2027-02-15.

---

## [2026-11-11] Policy Sync — full Policy Center read, Play Academy collections
Sources checked:
- https://play.google/developer-content-policy/ and every policy page it links (about 45, including the Functionality page read in a browser because a plain fetch truncates it)
- https://support.google.com/googleplay/android-developer/answer/6320428 (Advance notice to App Review)
- https://support.google.com/googleplay/android-developer/answer/113770 (Export compliance)
- https://support.google.com/googleplay/android-developer/answer/10787469 (Data safety)
- https://support.google.com/googleplay/android-developer/answer/17594752 (Trader status)
- https://play.google/developer-distribution-agreement.html
- Play Academy: Prepare, Launch, Grow, Earn and Google Play policy collections plus the Play Console features path (113 courses, 21 videos)

### Merged into references/policy-core.md (6 updates) and a new references/store-listing.md:
1. **§2 Account and enforcement**: developer website landing page in policy scope, the enforcement ladder, organization-only app types, trader criteria for free apps, and DDA 3.7 (free stays free) and 4.7 (support reply times).
2. **§3 Privacy**: privacy policy format (no PDF, not geofenced, not editable, titled, names the listing's developer), no-data apps still file both forms, "collect" means sent off the device, and the Health apps declaration is required of every developer.
3. **§5 Content and IP**: what copyright doesn't cover, the eight advance-notice cases, and the two-section Functionality policy.
4. **§6 Financial**: the Financial features declaration is for apps with financial features, not every app.
5. **§10 Quality**: how to check 16 KB alignment of a library's `.so`.
6. **New §11 Launch process**: the App content form table, the 12-tester, 14-day closed test and production application, release mechanics, export compliance and support duties.

### Superseded:
- "ALL apps must submit the Financial Features Declaration" (§6 and SKILL.md Medium checklist) is outdated; corrected to apply to apps with financial features.
- Play Academy's "Test your app with users to get feedback" course still says 20 closed testers; the Help Center figure of 12 is current.

---

## [2026-11-07] Policy Sync — October 29, 2026 announcement, trader status, 2027 quality thresholds
Sources checked:
- https://support.google.com/googleplay/android-developer/announcements/13412212 (Announcements: October 29, 2026 is the only one newer than July 15, 2026)
- https://support.google.com/googleplay/android-developer/answer/18100766 (Policy announcement: October 29, 2026)
- https://support.google.com/googleplay/android-developer/table/12921780 (Policy Deadlines)
- https://support.google.com/googleplay/android-developer/answer/11926878 (Target API level requirements)
- https://support.google.com/googleplay/android-developer/answer/17594752 (Trader status declaration)
- https://support.google.com/googleplay/android-developer/answer/17492799 (Technical quality requirements)
- https://developer.android.com/blog/posts/elevating-app-quality-reducing-memory-usage-and-improving-device-migration (2026-08-26 blog)
- https://support.google.com/googleplay/android-developer/answer/14151465 (12 testers for 14 days, still current)

### Merged into references/policy-core.md (6 updates):
1. **Target SDK**: the optional extension to 2026-11-01 has expired, so the API 36 floor now applies to every phone app update.
2. **Trader status**: every account must declare by 2027-02-01. Missing it risks update blocks and global removal. The EEA and UK marketplace model starts 2027-03-01. Also recorded here: the Deceptive Behavior clarification (no manipulating app review) and the global developer verification rollout in 2027.
3. **Play Age Signals**: rolling out globally. Using it is optional, and the age data may only be used for age-appropriate experiences.
4. **Permissions (October 29, 2026)**: Local Network and Manage Contacts declarations by 2027-08-25, AppFunctions by 2027-04-14, the Location clarification (an `ACCESS_FINE_LOCATION` declaration and the location button for API 37+, by 2027-01-27), SMS and call log updates, and the All Files Access and Accessibility clarifications.
5. **Monetization**: eligibility-based subscription discounts by 2027-01-27, guidance for agentic or AI purchases, crypto licensing in Hong Kong, the Japan authorization by 2026-12-01, and the Families Self-Certified Ads SDK program reopening.
6. **New section 10, Technical quality**: memory, bitmap and DEX thresholds from February 2027 (DEX applies only above 10 MB), and zero-tap sign-in from April 2027 (apps with sign-in only).

### Superseded:
- "An extension to November 1, 2026 can be requested" in the 2026-10-21 entry is outdated, because the window closed on 2026-11-01.

---

## [2026-10-21] Policy Sync — API 36 floor live, July 2026 announcement, 2027 deadlines
Sources checked:
- https://support.google.com/googleplay/android-developer/answer/11926878 (Target API level requirements)
- https://support.google.com/googleplay/android-developer/answer/17134731 (Policy announcement: July 15, 2026)
- https://support.google.com/googleplay/android-developer/answer/16926792 (Policy announcement: April 15, 2026)
- https://support.google.com/googleplay/android-developer/table/12921780 (Policy Deadlines)
- https://support.google.com/googleplay/android-developer/announcements/13412212 (Announcements: none newer than July 15, 2026)

### Merged into references/policy-core.md (5 updates):
1. **Target SDK**: the API 36 floor for new apps and updates has been live since 2026-08-31. Existing apps need API 35 or higher to stay discoverable, with an optional extension to 2026-11-01.
2. **App registration**: Play apps had to be registered in Play Console for Android developer verification by 2026-09-30. Unregistered apps risk global removal.
3. **Account Transfer policy**: ownership moves only through Play Console's "Transfer ownership" workflow (announced 2026-04-15).
4. **2027-01-27 deadlines**: Contacts Picker and Location button (moved from the October 2026 date recorded earlier), no phone-call verification under `READ_CALL_LOG`, and geofencing removed as a foreground service use case.
5. **Clarifications**: User Data rules apply to third-party AI integrations, unrated apps are not allowed, there is Data safety location guidance, and anonymous or random chat app restrictions apply from 2026-08-26.

### Superseded:
- "Current active hard minimum: targetSdk >= 35" in the 2026-07-04 entry below is outdated as of 2026-08-31; the floor is now 36.
- "Oct 28, 2026" for the Contacts and Location enforcement is outdated; the date is 2027-01-27.

---

## [2026-07-04] Policy Sync — Android 17 / API 37 + Rolling Rule Baseline
Sources checked:
- https://android-developers.googleblog.com/2026/03/the-third-beta-of-android-17.html (Beta 3 platform stability; API 37 apps accepted by Play)
- https://developer.android.com/blog/posts/android-17-is-here/ (Android 17 stable released June 16, 2026)
- https://android-developers.googleblog.com/2026/02/prepare-your-app-for-resizability-and.html (API 37 large-screen resizability)
- https://support.google.com/googleplay/android-developer/answer/16561298 (Target API rolling 1-year rule)
- https://support.google.com/googleplay/android-developer/answer/16659089 (180-day appeal hard window)
- https://support.google.com/googleplay/android-developer/answer/16558241 (Permissions 2026)
- https://support.google.com/googleplay/android-developer/answer/16935362 (Contacts Permissions policy Oct 2026)
- https://support.google.com/admob/answer/15269273 (AdMob IAB TCF v2.3 compliance)

### Active Multi-Year Policy Standards:

**TARGET SDK (Rolling 1-Year Rule & Annual Shifts)**
- Rolling rule: Submissions must target an API level within 1 year of the latest stable Android OS release.
- Current active hard minimum: `targetSdk >= 35` (Android 15) for all new apps and updates.
- API 36 (Android 16) and API 37 (Android 17, released stable June 16, 2026) fully accepted.
- Upcoming automatic shifts:
  - After August 31, 2026: targetSdk >= 36 floor enforced.
  - After August 31, 2027: targetSdk >= 37 floor enforced.
- API 37 behavior: targeting API 37 removes developer opt-out for orientation/resizability on large screens (`sw > 600dp`).

**180-DAY APPEAL HARD DEADLINE (Effective Jan 28, 2026 — ACTIVE)**
- Strict 180-day deadline from termination notice to file an appeal; after 180 days, cases are permanently closed.
- Automatic 30-day extension granted if appealing near the deadline.
- Formal 5-pillar "Plan of Action" (POA) document expected in all reviews (Hardware, Network, Identity, App Audit, Commitment).

**AI ENFORCEMENT & IDENTITY ASSOCIATIONS (ACTIVE)**
- Google AI actively correlates developer fingerprints across hardware, IP subnets, payment instruments, and phone numbers.
- Bulk update velocity flags (10+ updates in a single day trigger suspicious review).

**ACCESSIBILITY SERVICE (ACTIVE)**
- Autonomous AI-driven execution or planning via `AccessibilityService` is strictly banned. Only assistive tools with `isAccessibilityTool=true` or deterministic rules allowed.

**CONTACTS & LOCATION PRIVACY (Oct 28, 2026 Enforcements)**
- Apps targeting Android 17+ (API 37+) must use Android Contact Picker (`Intent.ACTION_PICK_CONTACTS`); `READ_CONTACTS` requires special Play Console declaration.
- Location Button required for one-time precise location access.

**ADMOB IAB TCF v2.3 (ACTIVE)**
- TCF v2.3 mandatory for EEA/UK traffic; non-compliance defaults to Limited Ads or dropped ad requests.
- UMP SDK updated with Cross-App Consent Syncing.

**FINANCIAL FEATURES & AI DISCLOSURES (ACTIVE)**
- Financial Features Declaration mandatory for ALL apps (even if declaring "None").
- AI-generated user-facing content requires prominent in-app disclosure and reporting mechanisms.

**PHOTO/VIDEO PICKER ENFORCEMENT (ACTIVE)**
- Broad `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` banned if the system photo picker (`PickVisualMedia`) suffices.

---

## [2026-06-11] Baseline Sync Archive
- Documented 180-day appeal hard window launch (Jan 28, 2026).
- Documented IAB TCF v2.3 enforcement (March 1, 2026).
- Documented Contacts Permission policy announcement for Android 17.
- Documented Developer Verification requirements for targeted markets.

---
*Future sync notes: Phase 0 dynamically appends new dated entries above on each live query run.*
