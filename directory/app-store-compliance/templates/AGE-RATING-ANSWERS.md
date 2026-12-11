# Apple age rating answers

Fill one row per item from the code and the listing, then copy the answers into App Store Connect (App Information, Age Ratings). Every row needs a reason the reviewer could check. Answer for what the app does, not for what it is about. A scorekeeper for a betting game is not itself gambling unless money is wagered through the app.

Apple's help pages name the items below but do not quote the question text. Match each row to the item of the same name in App Store Connect. Gambling and Loot Boxes are Yes or No. The others take a frequency (None, Infrequent, Frequent) or, for capabilities and controls, a tick when present.

Sources. [Age ratings values and definitions](https://developer.apple.com/help/app-store-connect/reference/app-information/age-ratings-values-and-definitions/), [Set an app age rating](https://developer.apple.com/help/app-store-connect/manage-app-information/set-an-app-age-rating/).

| Section | Item | Answer | Reason (evidence in code or listing) |
|---|---|---|---|
| In-App Controls | Parental Controls | | |
| In-App Controls | Age Assurance | | Separate from the law. The US state App Store Accountability Acts (Texas in force, Utah, then Louisiana, Alabama, California) make every developer ask the store for the account's age range (Declared Age Range on iOS, Play Age Signals on Android) whatever this answer is. See `docs/GLOBAL-REGULATORY-2026.md` sections 1.1 and 2.2. Apple has told at least one app shipping that API to answer No here; follow Apple's word for your app if review raises it. |
| Capabilities | Unrestricted Web Access | | An in-app browser or web view that can reach any site. Links that open only your own pages do not count. |
| Capabilities | User-Generated Content | | Content users create that other users can see. If Yes, guideline 1.2 expects filtering, reporting and blocking. |
| Capabilities | Social Media | | Feeds, followers, public profiles. Guideline 2.3.6. |
| Capabilities | Social Media Disabled for Users Under 13 | | Only when Social Media applies. |
| Capabilities | Messaging and Chat | | |
| Capabilities | Shared Location | | |
| Capabilities | Advertising | | Any ad SDK counts. |
| Mature Themes | Profanity or Crude Humor | | |
| Mature Themes | Horror/Fear Themes | | |
| Mature Themes | Alcohol, Tobacco, or Drug Use or References | | |
| Mature Themes | Dating and Relationships | | |
| Medical or Wellness | Medical or Treatment Information | | |
| Medical or Wellness | Health or Wellness Topics | | |
| Sexuality or Nudity | Mature or Suggestive Themes | | |
| Sexuality or Nudity | Sexual Content or Nudity | | |
| Sexuality or Nudity | Graphic Sexual Content and Nudity | | |
| Violence | Cartoon or Fantasy Violence | | |
| Violence | Realistic Violence | | |
| Violence | Prolonged Graphic or Sadistic Realistic Violence | | |
| Violence | Guns or Other Weapons | | |
| Chance-Based Activities | Gambling | | Real-money wagering in the app. Yes needs a licence per storefront and sets Brazil to A18. |
| Chance-Based Activities | Simulated Gambling | | Casino, cards, slots with no real money. |
| Chance-Based Activities | Contests | | Prizes or sweepstakes run by the app. |
| Chance-Based Activities | Loot Boxes | | Paid random rewards. |
| Age Categories and Override | Made for Kids, or Override to Higher Age Rating | | Made for Kids only at 4+ or 9+, and cannot be changed after approval. |
| Age Suitability URL | | | Optional. |

Expected rating: ____

## How the answers map to a rating

Summarised from Apple's reference page. Confirm the result App Store Connect calculates.

- 4+. Nothing below.
- 9+. Infrequent profanity, horror, mild fantasy violence, infrequent guns, loot boxes, health topics.
- 13+. Social media, frequent profanity or horror, frequent cartoon violence, frequent guns, infrequent realistic violence, frequent contests.
- 16+. Unrestricted web access, frequent medical content, frequent mature or suggestive themes.
- 18+. Frequent alcohol, tobacco or drug references, dating and relationships, frequent sexual content, frequent realistic violence, gambling, frequent simulated gambling.

## Checks before you save

- Every Yes or frequency above None has evidence. Every No survives a grep of the code for the matching SDK or feature (ads, web views, chat, location).
- The answers agree with the listing text and screenshots. A listing that talks about betting while Gambling is No needs the reason stated in the review notes.
- Re-answer after any change that adds a capability.
