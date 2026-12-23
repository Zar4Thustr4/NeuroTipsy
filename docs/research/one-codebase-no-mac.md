# One codebase for web and iPhone, without a Mac

Checked on 2026-12-23, then re-checked the same day against the primary sources. "Inference" marks my own reasoning; everything else is stated by the linked source.

## Answer

Four routes are possible on paper: a web app wrapped with Capacitor, Expo / React Native, Flutter, or a web app alone with no App Store presence. In each of the first three the iPhone app must be compiled and signed on macOS, and a hosted Mac can do that: GitHub's standard macOS runners are free for public repositories and carry Xcode versions Apple accepts. Nothing reaches the App Store or TestFlight without the paid Apple Developer Program (99 USD a year), but the web version can be tested on a real iPhone for free from day one.

**The largest risk is not the framework.** Apple's guideline 4.3(b) [names drinking games](https://developer.apple.com/app-store/review/guidelines/) among app types it calls low-quality and of no value to the App Store, and warns that repeated submissions can lead to removal from the developer programme. This applies to all three App Store routes.

**Recommendation (a person decides):** build a small web app (TypeScript, Vite, a service worker), host it on GitHub Pages, and add Capacitor if and when the iPhone app starts. The web version comes first, does not depend on Apple, and is reused by the iPhone app. Before paying Apple, decide whether the iPhone version can honestly be presented as a party game about everyday traits, not a drinking game. It also needs real app-like features.

## Comparison

| | Web app + Capacitor | Expo / React Native | Flutter | Web app only |
|---|---|---|---|---|
| Offline web | You add a service worker | [You add one; Expo points to Workbox and recommends native apps instead](https://docs.expo.dev/guides/progressive-web-apps/) | [You add one; Flutter no longer generates a caching worker](https://docs.flutter.dev/platform-integration/web/faq) | You add one |
| iPhone build | [macOS with Xcode](https://capacitorjs.com/docs/getting-started/environment-setup), so a hosted Mac | Hosted Mac, or [Expo's cloud build](https://docs.expo.dev/build/setup/), started from Windows | [Must be a macOS device](https://docs.flutter.dev/deployment/ios), so a hosted Mac | None |
| Native code on an iPhone before paying Apple | No official route from Windows found | Yes, inside [Expo Go](https://docs.expo.dev/troubleshooting/expo-go-version-mismatch/), though Expo's pages conflict (see Testing) | No official route from Windows found | Not applicable |
| Interface on iPhone | Web page inside a native shell | Native components | Flutter draws its own | Safari web app |
| Fit for a small card game (inference) | Smallest and simplest | More tooling; web is the secondary target | Heaviest web download | Simplest, but no iPhone app |
| Current version | [9.2.1](https://registry.npmjs.org/-/package/@capacitor/core/dist-tags) | [SDK 58](https://docs.expo.dev/versions/latest/) | [3.50.4](https://storage.googleapis.com/flutter_infra_release/releases/releases_windows.json) | Not applicable |

Tauri was not compared in depth; its iPhone builds [also need Xcode on macOS](https://v2.tauri.app/start/prerequisites/).

## Web app on iPhone today

- Since iOS 26, any site added to the Home Screen [opens as a web app by default](https://webkit.org/blog/16993/news-from-wwdc25-web-technology-coming-this-fall-in-safari-26-beta/), and the user can turn that off. Offline use still needs a service worker.
- Installation is manual: [Share, Add to Home Screen, Open as Web App](https://support.apple.com/guide/iphone/iphea86e5236/ios). Safari [does not support the install-prompt event](https://github.com/mdn/browser-compat-data/blob/main/api/BeforeInstallPromptEvent.json), so the game must explain this itself.
- Safari deletes stored data after seven days of use without interaction with the site; Home Screen apps [have their own counter, and WebKit does not expect their data to be deleted](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/) (a 2020 post, an expectation rather than a guarantee).
- Keeping the screen awake works in Home Screen apps [from iOS 18.4](https://github.com/mdn/browser-compat-data/blob/main/api/WakeLock.json). Safari has [no support for the web vibration function](https://github.com/mdn/browser-compat-data/blob/main/api/Navigator.json).

## Building and signing without a Mac

**Xcode version**

- Apple has required [Xcode 26 or later with an iOS 26 SDK](https://developer.apple.com/news/upcoming-requirements/) since 28 April 2026. No Xcode 27 deadline is listed yet. Inference: one may come in spring 2027.
- The macOS 26 runner image [has Xcode 26.0 to 26.6, with 26.6 as default](https://github.com/actions/runner-images/blob/main/images/macos/macos-26-arm64-Readme.md). The separate `xcode-27` image [has 27.0 to 27.2 (default 27.1) and a 27.3 release candidate](https://github.com/actions/runner-images/blob/main/images/macos/xcode-27-arm64-Readme.md). Both include fastlane.
- Capacitor 9 [requires Xcode 27, iOS 16 and Node 24](https://capacitorjs.com/docs/updating/9-0), so its jobs need `runs-on: xcode-27`, not `macos-latest`. It dates from 30 November 2026. Version 8 [needs only Xcode 26 and is maintained until 30 May 2027](https://capacitorjs.com/docs/main/reference/support-policy).
- Expo SDK 58 [requires Xcode 26.4 or later](https://docs.expo.dev/versions/latest/).

**Signing routes**

| Route | What it needs |
|---|---|
| GitHub's documented method | [Certificate (.p12), its password and a provisioning profile, stored as secrets](https://docs.github.com/en/actions/how-tos/deploy/deploy-to-third-party-platforms/sign-xcode-applications). The page has you export these from Xcode, and Apple's certificate request guide [uses a Mac](https://developer.apple.com/help/account/certificates/create-a-certificate-signing-request), so on Windows the certificate must be made another way, such as the routes below |
| Automatic signing | `xcodebuild` [accepts an App Store Connect API key on headless machines](https://developer.apple.com/documentation/xcode-release-notes/xcode-13-release-notes). Distribution can use a [certificate held by Apple](https://developer.apple.com/help/account/certificates/cloud-managed-certificates); the Xcode 13 notes limit access to it to the Admin role |
| fastlane | [`cert`, `sigh`, `match` and `pilot` accept the API key](https://docs.fastlane.tools/app-store-connect-api/). It must be a team key, and [its file downloads only once](https://developer.apple.com/documentation/appstoreconnectapi/creating-api-keys-for-app-store-connect-api). `match` with Git storage [needs a private repository](https://docs.fastlane.tools/actions/match/), separate from the public one |
| Codemagic | [Generates the certificate from the API key](https://docs.codemagic.io/yaml-code-signing/signing-ios/); [250 free Mac minutes a month](https://docs.codemagic.io/billing/pricing/) for individuals |
| Expo's cloud build | [Handles credentials](https://docs.expo.dev/build/setup/); [the free plan includes 15 iOS builds, at low priority](https://expo.dev/pricing), and [the quota resets on the first of each month](https://docs.expo.dev/billing/faq/) |

- Inference: for Capacitor or Flutter on GitHub's runners, fastlane or automatic signing with an API key fits better than GitHub's documented method, because neither starts from a Mac.
- Ionic Appflow, still named in Capacitor's docs as the no-Mac route, [is closed to new customers](https://ionic.io/blog/important-announcement-the-future-of-ionics-commercial-products).
- In a public repository, secrets [are not passed to workflows triggered from forks](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets). Inference: run signing only on the main branch or on tags.

## Testing on an iPhone from Windows, before paying

- **Web version:** open the Pages address in Safari and install it. Inference: this also covers most of the Capacitor option, which runs the same web code.
- **Expo Go:** [free in the App Store, with SDK 58 support](https://apps.apple.com/us/app/expo-go/id982107779), for the latest SDK only. A different SDK [needs a TestFlight build and a paid membership](https://docs.expo.dev/troubleshooting/expo-go-version-mismatch/). On a physical iPhone it also [needs a free Expo account, signed in on both phone and computer](https://docs.expo.dev/troubleshooting/expo-go-sign-in-required/). Expo's [setup page](https://docs.expo.dev/get-started/set-up-your-environment/) (August 2026) still says a paid Apple membership is needed; the version-mismatch page (November 2026) sends latest-SDK users to the App Store instead.
- **Simulator on a runner:** the macOS images [include iPhone simulators](https://github.com/actions/runner-images/blob/main/images/macos/xcode-27-arm64-Readme.md). Inference: a native build can be compiled and smoke-tested there before paying, though not on a real phone.
- **Apple's free signing:** works [through Xcode, with profiles that expire after 7 days](https://developer.apple.com/help/account/basics/about-your-developer-account), so it needs a Mac.
- **AltStore:** unofficial; it [installs apps from Windows](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows) but asks for an Apple Account password. Not recommended.
- Debugging Safari on an iPhone with Web Inspector [needs a Mac](https://webkit.org/web-inspector/enabling-web-inspector/).
- TestFlight [requires the paid programme](https://developer.apple.com/help/account/basics/about-your-developer-account), which costs [99 USD a year](https://developer.apple.com/programs/enroll/). With an individual membership, [your legal name appears as the seller](https://developer.apple.com/help/account/membership/program-enrollment).

## Going beyond a repackaged website

All from Apple's [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), last updated 16 October 2026:

- **4.3(b), spam:** drinking games are named among "mediocre, low-quality, or low-effort" app types. The text does not say every such app is rejected, but it offers them no stated exception. Inference: the name NeuroTipsy and a sips penalty invite this reading; the soft-drink and dare options, and the focus on everyday traits, are the counter-argument.
- **4.2, minimum functionality:** the app must go beyond a repackaged website and feel app-like.
- **1.4.3:** apps that encourage excessive drinking, or any drinking by minors, are not allowed, so the penalty wording matters.

Capacitor's [official plugins](https://capacitorjs.com/docs/apis) include haptics, motion, share, local notifications and screen orientation; [keep-awake](https://github.com/capacitor-community/keep-awake) is a community plugin. Useful here (inference): vibration on a penalty, shake to draw, a screen that stays on, a native share sheet. Inference: Expo and Flutter look less like a wrapped site, which helps with 4.2 but not with 4.3(b).

## What GitHub gives a public repository for free

| Item | Terms |
|---|---|
| Standard runners, macOS included | [Free and unlimited](https://docs.github.com/en/actions/reference/runners/github-hosted-runners), though GitHub [may restrict excessive use](https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features#actions). Larger runners [are billed](https://docs.github.com/en/billing/concepts/product-billing/github-actions) |
| Limits | [5 macOS jobs at once, 6 hours per job](https://docs.github.com/en/actions/reference/limits) |
| Artifact storage | The Free plan includes [500 MB, shared with Packages](https://docs.github.com/en/billing/concepts/product-billing/github-actions). GitHub [describes this allowance as being for private repositories](https://docs.github.com/en/actions/concepts/billing-and-usage) and does not say outright what applies to public ones |
| Cache | [10 GB per repository; entries unused for 7 days are removed](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching). More is billed, and only if you raise the limit |
| Git LFS | [10 GiB storage and 10 GiB bandwidth a month](https://docs.github.com/en/billing/concepts/product-billing/git-lfs), public repositories included, but it [cannot be used with Pages](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage) |
| Pages | [1 GB site, about 100 GB traffic a month, 10-minute deployments](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits), [with HTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https) |

So runners are free, while cache and LFS are free only up to a cap; for artifacts, plan on 500 MB to be safe. Inference: a text-based card game should stay far below all of these.

**Do the Pages terms fit?** GitHub describes Pages as [mainly a showcase for personal and organisational projects](https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features#pages). It excludes online businesses, shops and commercial software services, and permits donation buttons. Inference: a free game fits; a version that sells things should be hosted elsewhere.

## Trade-offs

- **Capacitor:** one web codebase and the least to learn. Risks: guideline 4.2 on top of 4.3(b), a very new major version, and native problems that are slow to debug without a Mac (Capacitor's docs strongly recommend having Apple's tools locally).
- **Expo:** the smoothest path to iPhone from Windows, with on-device testing and managed signing. Cost: the web version, which ships first, is the weaker side.
- **Flutter:** consistent drawing everywhere. Cost: a new language and a heavy web start. The standard CanvasKit engine file alone measured 2.3 MB compressed for 3.50.4, before any game code; the smaller variant for Chromium browsers measured 1.6 MB.
- **Web only:** no fees, no review and no signing, but no App Store presence. It is also the fallback if Apple rejects the game.

If native feel on iPhone matters more than the web version, Expo is the better choice.

## Not confirmed

- No build was run. The Windows-to-TestFlight path is assembled from documentation.
- Whether automatic signing on throwaway runners piles up certificates. Apple's cloud-managed distribution certificate is reused until close to expiry. For development certificates, [a 2022 user report on another build service](https://discuss.bitrise.io/t/new-development-certificates-created-with-every-build/21068) describes one new certificate per build until the account limit was reached, fixed by supplying one permanent certificate. Not tested on GitHub's runners.
- Whether an API key needs the Admin role for cloud signing. Apple's notes state the role for team members, not explicitly for keys.
- Whether artifacts in public repositories count towards the 500 MB. GitHub's wording suggests not, but no page says so directly.
- Whether Expo Go currently works on an iPhone without a paid Apple membership. Expo's newer page and the App Store listing suggest yes; the older setup page says no.
- How App Review would judge this game under 4.2 and 4.3(b), in any framework.
- Web download sizes for Capacitor and Expo versions were not measured.
