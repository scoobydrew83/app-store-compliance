# Apple Accessibility Nutrition Labels answers

Fill one row per feature for each device the app ships on (iPhone, iPad, and so on; Mac and Vision Pro need no answers for iPhone and iPad apps). Then enter them in App Store Connect under App Accessibility. Background and the claim bar are in `docs/ACCESSIBILITY.md` section 2.

The rule. Claim a feature only if users can complete all of the app's common tasks with it. Common tasks are the app's main functions plus first launch, login, purchase and settings. If a known bug breaks a common task under that feature, do not claim it. An over-claim is a false statement on the product page (guideline 2.3). When in doubt, answer No until tested; a No can be changed at any time.

Run `python3 scripts/accessibility-audit.py <app dir>` first for the code-level signals, then test on a device.

Device: ________

Common tasks for this app (list them, they are what every claim is tested against):

1.
2.
3.

| Feature | Claim (Yes / No / Not applicable) | Evidence, or what would change the answer |
|---|---|---|
| VoiceOver | | Every control labelled and reachable; all common tasks completed with VoiceOver on. Labels in code are not enough without a full pass. |
| Voice Control | | Every control has a speakable name; all common tasks completed by voice. |
| Larger Text | | Text grows to at least 200% or the system maximum (Dynamic Type AX3 is past 200%) with no clipping or overlap. Watch fixed line heights, fixed-height rows and `allowFontScaling={false}` or `maxFontSizeMultiplier` in React Native. Not on Mac. |
| Dark Interface | | Dark by default, or follows system Dark Mode or an in-app dark setting, on every common task. A light-only app answers No. |
| Differentiate Without Color Alone | | Every state shown by color also has text, a shape or an icon (teams, errors, selected items, charts). |
| Sufficient Contrast | | Text usually 4.5:1, large text and controls 3:1, in every mode the app ships. Give the measured pairs. |
| Reduced Motion | | No autoplay or parallax motion, or it stops when Reduce Motion is on. |
| Captions | | Only for apps with video or audio content. None means leave it unclaimed. |
| Audio Descriptions | | Only for apps with video. None means leave it unclaimed. |

Optional accessibility URL: ________

## Checks before you publish

- Each Yes names the test that proved it (device, OS, date).
- Re-test claimed features on each release that changes a common task.
- You can publish only for devices that have a live version on the App Store.
