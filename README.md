<div align="center">

<img src="assets/banner.svg" alt="Store Rejection Shield — iOS & Android" width="100%">

# Store Rejection Shield — iOS & Android

**Find what App Store and Google Play will reject, fix it, and send the build with the review notes already written.**

Three agent skills for Flutter, React Native, Expo and native apps. $15, one-time.

### [Get it on Agensi →](https://agensi.io/skills/store-rejection-shield-ios-android)

</div>

> This is the public showcase. The skills and source code are delivered through Agensi and are not in this repository.

---

## What's inside

| | Skill | You get |
|---|---|---|
| 🍎 | **App Store Preflight** | Privacy manifest, permission texts, Sign in with Apple, account deletion, external payments, placeholder content, with guideline or upload rule, file and line |
| 🤖 | **Google Play Preflight** | Target API 36, restricted permissions, debug signing, package name, exported components, ad IDs, Data safety SDK inventory |
| 📝 | **Release Fix & Review Notes** | Patch plan by file, copy-paste fixes, App Review Notes, draft App Privacy and Data safety answers |

## Real output

Actual run on a test Flutter app with mistakes planted on purpose:

```text
iOS      BLOCKED   10 blockers   6 high risk   1 warning
Android  BLOCKED   11 blockers   6 high risk   6 warnings
```

| Severity | Finding | Where |
|---|---|---|
| BLOCKER | Google/Facebook login without Sign in with Apple (Guideline 4.8) | `pubspec.yaml:16` |
| BLOCKER | No in-app account deletion (Guideline 5.1.1(v)) | `lib/auth_screen.dart:34` |
| BLOCKER | Camera permission text is just "Camera" | `ios/Runner/Info.plist:42` |
| BLOCKER | targetSdk 33, Play requires API 36 | `android/app/build.gradle:14` |
| BLOCKER | Release signed with the debug key | `android/app/build.gradle:22` |
| BLOCKER | API points at `http://localhost:3000` | `lib/config.dart:3` |

After applying the pack's own fixes to a copy of the app: **iOS CLEAR, Android 0 blockers** (one Data safety reminder left).

## Who it's for

- **Indie developers** about to submit a first or major release
- **Flutter, React Native and Expo teams** shipping one codebase to two stores
- **Agencies and freelancers** who hand over client apps and want the review notes done

## What it does not do

It reads your project files. It cannot see App Store Connect, Play Console or your backend, and it does not promise approval. Not affiliated with Apple or Google, and not legal advice.

## Try before you buy

The free sibling audits your app's Firebase backend for open rules, leaked keys and surprise-bill traps:

**[Firebase Cost & Security Auditor (free) →](https://github.com/hguler-bit/firebase-cost-security-auditor)**

---

<div align="center">

### [Get the full pack for $15 →](https://agensi.io/skills/store-rejection-shield-ios-android)

</div>
