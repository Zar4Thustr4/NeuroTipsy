# What Apple requires of a game like NeuroTipsy

Checked 2026-12-23, then independently re-checked against the sources the same day. Lines marked **Inference** are the researcher's reading, not Apple's statement.

## Answer

Is a new drinking game rejected outright? The current rule does not say so, but it does not promise a fair hearing either. Rule 4.3(b) names drinking games among kinds of app it calls "mediocre, low-quality, or low-effort", says they add nothing to the App Store, and gives them no stated exception for quality. Until June 2026 the rule said such apps would be rejected unless unique and high quality. That sentence is gone. The exception that remains, for a meaningfully different or improved experience, is written only for other categories (dating, flashlight and similar). The stated penalty, possible removal from the developer program, is tied to repeated submissions. In practice Apple still lets new ones through: five opened for this ticket were first released between 29 November and 17 December 2026.

**Inference:** approval is possible but not something to plan around. The best odds come from a party game about neurodivergent life in which drinking is one optional penalty, with safe dares, no diagnostic claims and a real app feel. The name works against that framing, because "Tipsy" itself suggests drinking. The web app should be able to stand alone if Apple says no. Expect an 18+ rating.

## The guidelines today

Source for the table unless noted: [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), last updated 16 October 2026. The [UK English copy](https://developer.apple.com/app-store/review/guidelines/uk/) has the same date and the same 4.3(b) position.

| Rule | Position, paraphrased | Meaning for NeuroTipsy (inference) |
|---|---|---|
| 4.3(b) Spam | Do not submit apps indistinguishable from what is widely available. Drinking games are named among low-effort kinds that add no value. Repeated submissions of this kind may end program membership. | The main risk. A reviewer can cite it at will. After a 4.3(b) rejection, do not keep resubmitting small variations. |
| 1.4.3 Alcohol | Not permitted: encouraging excessive drinking, or any drinking by minors. | Small sips, no "finish your drink", always a non-alcoholic option, adults only. |
| 1.4.5 Risky activity | Apps should not urge activities, such as bets or challenges, that risk physical harm. | Dares are not named, but the wording fits them. Keep them harmless. |
| 1.1.1 Objectionable content | No mean-spirited content about targeted groups. | Jokes must be self-ironic, never at the group's expense. Most sensitive for the BPD deck. |
| 4.2 Minimum functionality | Should go beyond a repackaged website and feel app-like. Without lasting entertainment value or adequate utility it may not be accepted. | A bare web wrapper is exposed. Bundle the game, work offline, add native touches and enough questions. |
| 1.4.1 Medical apps | Extra scrutiny for medical apps that could give inaccurate information or be used to diagnose. Accuracy claims about health measurements need a disclosed method that can be validated. | No scores presented as a trait measurement. Say it is not diagnostic. |
| 5.1.1 Data collection | Privacy policy link in the store listing and in the app, consent for any collection, minimal data, no login unless accounts are a significant feature. | No accounts and no analytics is simplest. A policy is still required. |
| 5.1.1(ix) Regulated fields | Apps providing services in highly regulated fields, healthcare included, or needing sensitive user information should come from a legal entity, not an individual developer. | Another reason to stay clearly a game and collect nothing, especially if publishing as an individual. |
| 5.1.3 Health data | Data gathered in a health context may not be used for advertising or data mining. Personal health information may not be stored in iCloud. | Keep answers on the phone and discard them after the game. |
| 2.2 TestFlight | Betas should be intended for public release and should comply with the guidelines. | TestFlight is not an exemption from 4.3(b). See the testing notes below for internal testers. |
| 2.3.1, 2.5.19 Honesty | New features must be described specifically to reviewers. Hidden or undocumented features can lead to removal. | Do not hide the drinking option to get approved. |
| 2.3.8 Metadata | Icon and screenshots should suit a 4+ audience even if the app is rated higher. | Keep drunkenness out of the store images. |

## How 4.3(b) changed

- Apple's [8 June 2026 post](https://developer.apple.com/news/?id=a233fmpw) says only that the basis of 4.3(b) was clarified and examples were added.
- [MacRumors](https://www.macrumors.com/2026/06/09/app-store-guidelines-low-quality-apps/) prints both versions, and an [archived copy of Apple's page](https://web.archive.org/web/20260531172504/https://developer.apple.com/app-store/review/guidelines/) from 31 May 2026 confirms the old one. The old text listed drinking games with dating and flashlight apps and allowed unique, high-quality entries in all of them. The new one splits the list and leaves drinking games without that allowance.
- Apple's [16 October 2026 change list](https://developer.apple.com/news/?id=92th7e5i) does not mention 4.3, and the live page still carries the June wording.

**Inference:** quality can still persuade a reviewer, since the rule's first sentence is about being indistinguishable. It is no longer a promise in the text.

## Are new drinking games on the store?

Yes. Release dates come from [Apple's public search service](https://itunes.apple.com/search?term=drinking+game&entity=software&country=us), and each listing was opened.

| App | First released | Relevant detail | Rating shown |
|---|---|---|---|
| [Mr. Drinky](https://apps.apple.com/us/app/mr-drinky-party-game/id6847368808) | 17 Dec 2026 | Caps sips per card, any drink counts | 18+ |
| [Pikko](https://apps.apple.com/us/app/pikko-party-drinking-games/id6841803710) | 14 Dec 2026 | Group picks the penalty: sips, push-ups or its own | 18+ |
| [Coaster Flip](https://apps.apple.com/us/app/coaster-flip-party-card-game/id6842143091) | 3 Dec 2026 | One phone passed round, soft-drinks mode | 18+ |
| [Sip of Truth](https://apps.apple.com/us/app/sip-of-truth-party-game/id6840354351) | 30 Nov 2026 | Says it neither requires nor encourages alcohol | 18+ |
| [Drink Arcade](https://apps.apple.com/us/app/drink-arcade-drinking-games/id6839872879) | 29 Nov 2026 | Mini-games decide who sips | 18+ |

This shows approvals happen, not how often: rejected apps are invisible. A penalty chosen by the whole group is already taken, so the neurodivergent theme has to carry the difference (**inference**). A nearby non-drinking app, [Neurospicy Meter](https://apps.apple.com/us/app/neurospicy-meter/id6769215126), is a playful trait quiz with a not-a-diagnosis notice, rated 4+.

## Age rating

Under [Apple's current definitions](https://developer.apple.com/help/app-store-connect/reference/app-information/age-ratings-values-and-definitions/), infrequent alcohol references give 13+ and frequent ones give 18+. Devices on systems older than version 26 show 12+ and 17+ instead. Some regions differ: frequent references give 19+ in Korea and A16 in Brazil. The developer answers the questionnaire, and rule 2.3.6 requires honest answers.

**Inference:** sips offered throughout a game count as frequent, so 18+. Four of the five games above declare frequent alcohol references. Sip of Truth shows 18+ without declaring alcohol.

An 18+ rating has a cost. Since 24 February 2026 Apple [blocks downloads of 18+ apps](https://developer.apple.com/news/?id=f5zj08ey) in Australia, Brazil and Singapore until the user is confirmed as an adult. Apple also says 18+ apps [must check age with its Declared Age Range API](https://developer.apple.com/support/age-assurance/) in regions where the law requires it.

Answer "none" for medical information only if no deck gives diagnoses or health guidance (**inference**). A "frequent" answer there, or a Health & Fitness or Medical category, means a new app must also state its [regulated medical device status](https://developer.apple.com/news/?id=nyqbfz1y) in the EEA, UK and US. An app that is not a device can answer no.

## Program, price and testing

- Membership costs [99 USD a year](https://developer.apple.com/programs/enroll/), or local currency where available. Individuals can enrol. They need to be of legal age and have an Apple Account with two-factor authentication.
- An individual's legal name is [shown publicly as the seller](https://developer.apple.com/help/account/membership/program-enrollment/).
- Enrolment is [available on the web](https://developer.apple.com/help/account/membership/program-enrollment/), except in India, where the Apple Developer app is required. **Inference:** a Windows browser should be enough to enrol, but Apple does not mention Windows.
- [Identity verification](https://developer.apple.com/help/account/membership/identity-verification/) is part of enrolment: legal name, phone and address, and in some cases a photo ID. If Apple asks for verification in its app, that [needs an iPhone, iPad or recent Mac](https://developer.apple.com/help/account/membership/enrolling-in-the-app/). Any other method goes through Apple support.
- Developers must [declare whether they are a trader](https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements/) under EU law, even if they do not distribute there. A trader's address, phone and email appear on the EU store page. Apple says a hobbyist with no commercial intent may not be a trader.
- TestFlight allows [up to 100 internal and 10,000 external testers](https://developer.apple.com/testflight/). The first external build needs App Review approval. Internal testers must be users on the developer's own App Store Connect team, and a build can be [marked internal only](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/). **Inference:** a small internal test may not meet a reviewer, but the guidelines still apply.
- Apple offers a [30-minute App Review video appointment](https://developer.apple.com/help/app-review/before-submitting-for-review/app-review-appointment). It cannot preapprove an app, but it is a direct way to ask about 4.3(b) before building the iPhone version.
- A rejection can be [appealed once per submission](https://developer.apple.com/distribute/app-review/). Answer any request for more information before appealing.
- Building the iPhone app without a Mac is a separate question, not covered here.

## The name

No app or site called "NeuroTipsy" turned up in App Store searches (US, UK, Ireland, Australia, Canada, Italy, Germany), a [Google Play search](https://play.google.com/store/search?q=neurotipsy&c=apps) or a web search. Registry lookups found no record for the .com, .net or .app domains on the day checked.

"Tipsy" on its own is crowded: [Tipsy - The Drinking Game](https://apps.apple.com/us/app/tipsy-the-drinking-game/id1509099225) on the App Store, and [Tipsy - Party Game](https://play.google.com/store/apps/details?id=com.sogames.onslacolle) and [Tipsy Drinking Game for Adults](https://play.google.com/store/apps/details?id=com.kanjagames.tipsy) on Google Play. [Neurotips](https://www.owenmumford.com/us/medical-devices/neuropathy/neurotips), a brand of neurological testing pins, sounds similar but is an unrelated product.

## Not confirmed

- How often Apple rejects drinking games under the new wording. Apple publishes no figure for this rule that we found.
- Whether Apple would treat NeuroTipsy as a drinking game at all if drinking is optional. No source settles this. Search summaries of [one Developer Forum thread](https://developer.apple.com/forums/thread/812849) suggest a developer lost a 4.3 appeal while arguing that a get-to-know-you party game was not a drinking game. The thread sits behind a browser check and was not read, so treat it as a lead only. If accurate, optional drinking may not be enough.
- Whether playful answers about ADHD, autism or BPD count as health data under 5.1.3, or as sensitive information under 5.1.1(ix). The text does not say.
- Whether the name is free as a trademark. An attempt to query the EU trademark search was refused, and no other register was searched.
- NeuroTipsy's actual rating, which depends on the questionnaire answers for the finished app.
- Local prices, whether web enrolment from Windows works to the end, and which people are asked for photo ID.
