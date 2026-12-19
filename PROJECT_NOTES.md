# Pickleball Tracker / Dill Pickle Club — Project Notes

_Last updated: 19 December 2026. Prepared from the 31 prior conversation turns and nine supplied images. This is a continuity record, not proof that a particular code version has been deployed or validated._

## Project identity and locations

- Project owner: Eldon Roberts; GitHub username: `EldonRNZ`.
- GitHub repository named in the conversation: `EldonRNZ/Pickleball-Tracker-App` (repository URL: `https://github.com/EldonRNZ/Pickleball-Tracker-App`). Eldon originally referred to it in lowercase as `pickleball-tracker-app`, but later screenshots and conversation used the capitalized name.
- Publishing branch shown in the prior conversation: `EldonRNZ-Pickleball-v1` (not necessarily the repository's default branch).
- Published GitHub Pages address reported working by Eldon: `https://eldonrnz.github.io/Pickleball-Tracker-App/`. Earlier lowercase variants produced a 404; use the exact address provided by GitHub Pages when verifying.
- Product naming: initially **Pickleball Tracker**; the latest requested main menu uses the **Dill Pickle Club** logo, and the latest assistant referred to **Dill Pickle Club Tracker**.
- Intended delivery: installable, offline-capable Progressive Web App (PWA) on an iPhone; editable from a PC through GitHub and deployable with GitHub Pages.

## Product goals and interaction decisions

1. Score **standard doubles pickleball**, normally traditional side-out scoring to 11, win by two. Only the serving team scores. The opening service turn is the second-server exception, announced `0–0–2`. On each subsequent side's first turn, first and second servers have their opportunities as appropriate.
2. Track **every shot in every rally**, rather than recording only the point-ending shot. Primary user objective: identify individual players' strengths and weaknesses. A spectator records the action from the sideline, rather than a player having to operate the phone mid-rally. Eldon's early choices were `Q1: B`, `Q2: C`, `Q3: A`, then **court-based** interface and **offline operation**.
3. Four players in two doubles teams: Player 1 and Player 2 on Team A; Player 3 and Player 4 on Team B. The live court is **rotated 90 degrees** to match the view of a spectator seated on the sideline near the net: net runs vertically, Team A at left, Team B at right. The setup form should also show Team A's name fields in the left column and Team B's on the right.
4. Keep **Game Setup** and **Live Shot Tracking** as separate pages. Shot tracking must fit on an iPhone screen without vertical scrolling. Court is deliberately smaller to make shot controls and large **Record Shot**, **Undo** and **Clear** controls visible **at the bottom** for rapid use. The iPhone file preview's white toolbar was covering controls in early tests; use the website-installed PWA, not local HTML preview, to avoid that UI.
5. Show scoreboard, score call, serving player and receiving player on the court. A player's outline can indicate the server, but the **currently selected shot-recording player** is a distinct state. At the start of a rally, auto-select the current server so that tapping **Winner → Record Shot** works even without an explicit player tap. Permit selecting another hitter when required.
6. **Pickleball rotation and scoring:** first serve of a service turn comes from the right service court; at the illustrated opening `0–0–2` with Team A serving, Player 2 serves at bottom-left and Player 4 receives at top-right (diagonally opposite). The receiving player must always be diagonally opposite the serving player. When the serving team wins the rally, award a point and swap its players' service courts; when the receiving team wins, no point is awarded and service advances to the next eligible server/side. Do not swap courts solely because the serve changes. Undo must correctly reconstruct score, server and positions.
7. Per-shot inputs: select hitter, shot type and result. Discussed shot types include serve, return, drive, drop (including third-shot drop), dink, volley, lob and overhead. **Remove the `In Play` result**. Position **Winner** first and add **Kitchen error**, alongside net/out and other errors. Leaving a shot outcome unselected denotes a continuing shot; selecting a terminal outcome completes the rally. The earlier proposal included distinguishing winners and forced/unforced errors; exact implemented categories should be checked against code.
8. Record shots once as event data so player statistics can be derived later. Desired analytics include winners/errors, shot types and counts, player strengths/weaknesses, match/rally history and possibly third-shot-drop success; note that final-shot-only data cannot establish a meaningful third-shot-drop success rate. Allow rapid Undo/edit and, in the longer-term concept, rally replay.
9. Offline-first PWA: service worker/cache for offline opening; local browser storage for matches, shots and saved players, plus backup/export/import. Earlier drafts discussed IndexedDB; actual current storage implementation must be inspected before claiming it uses a particular API. The PWA should continue functioning without network after installation. Protect data before updates: browser data can be lost if local storage is cleared, so back up first.
10. Updates should normally replace application files on the **Pages publishing branch**, with `index.html` in the correct publishing root and appropriate service-worker (`sw.js`) cache version changes. Prior instructions advised not creating competing pages such as `index-v2.html`. After publishing, reconnect iPhone, reopen installed app, and verify updates and preserved data.

## Latest change register (five changes; last reported prepared, not deployed)

| # | Requested change | Acceptance notes | Last reported state |
| --- | --- | --- | --- |
| 1 | Remove introductory sentence beginning “Offline-first…” under the **Pickleball Tracker** heading. | Keep the same empty gap/spacing. | Included in reported updated ZIP, not confirmed live. |
| 2 | Team A player names on left; Team B on right. | Setup layout: left column P1/P2; right column P3/P4. | Included in reported updated ZIP, not confirmed live. |
| 3 | Click/tap player name to replace it or select from saved names. | Clear/default text for entry; editable local player list; add/rename/delete; available offline. | Included in reported updated ZIP, not confirmed live. |
| 4 | Simplify landing page into Main Menu. | Four large buttons: **Game Setup**, **Manage Players**, **Player Statistics**, **Backup**; navigate into dedicated pages with return to menu; live shot tracking stays separate. | Included in reported updated ZIP, not confirmed live. |
| 5 | Add supplied **Dill Pickle Club** logo. | Center above four Main Menu buttons. | Included in reported updated ZIP, not confirmed live. |

## Last known delivery and validation status

- In response to **“Implement changes”**, the prior assistant **reported** implementing all five changes and preparing `dill_pickle_tracker_update_v2.zip`, with installation instructions in its `README.txt`. The legacy sandbox link was `sandbox://mnt/data/dill_pickle_tracker_update_v2.zip`; that historical link is not a GitHub commit and may not remain accessible in another session.
- The previous assistant said the JavaScript passed a **syntax check**, but expressly said the updated version was **not yet tested on Eldon's iPhone**. The live GitHub site **had not been updated by that assistant**; Eldon was instructed to manually replace application files, add the logo asset, and commit to `EldonRNZ-Pickleball-v1`.
- Earlier in the conversation Eldon confirmed the GitHub Pages website **“worked perfectly”** after the 404 troubleshooting. This confirms website access at that point, **not** correct scoring, offline persistence, or deployment of the subsequent five changes.
- Do not assume the latest ZIP is in the GitHub repository. Do not claim the five changes were committed or that offline storage survived an upgrade without verification.
- Critical verification scenarios: opening score `0–0–2`; right-court serving and diagonal receiver; serving-side Winner increments score and rotates its players; receiving-side Winner advances service without scoring; no need to manually tap server before recording; Undo recalculates; no scrolling or obstructed Record Shot button; offline launch, recording, saved names, stats and backup; preserved data after updating the service-worker cache.

## Evolution of prototypes and fixes

| Stage | Reported change or issue |
| --- | --- |
| Initial prototype | Court-based shot entry, four players, winners/errors and local backup; originally an HTML file, not installed PWA. |
| V2 | Separate setup/statistics and live tracker screens; prioritize no scrolling. |
| V3 | Record Shot moved near top to avoid iPhone file-preview toolbar; file-preview storage warning remained. |
| V4 | Eldon overrode that placement: smaller court, Record Shot/Undo/Clear back at bottom. |
| V5 | Revise incorrect doubles scoring, side-out sequence, automatic rotation and server/receiver, opening `0–0–2`. |
| V6 | Rotate court 90°: teams left and right, vertical net, first serve from right service court. |
| V7 | Correct diagonal receiving player; opening illustration P2 bottom-left serving, P4 top-right receiving. |
| V8 | Attempted repair of Winner tally/rotation and clearer scoring feedback; Eldon reported it still did not work. |
| V9 | Fix underlying selected-hitter issue by auto-selecting server at start of each rally; script passed syntax check, still required device testing. |
| V10 | Remove `In Play`, move `Winner` to first position, add `Kitchen error`; blank outcome records non-terminal shot. |
| PWA package | Offline-capable PWA files prepared for GitHub Pages; Eldon created account/repo, debugged 404, then confirmed live site worked. |
| Proposed updated app (`dill_pickle_tracker_update_v2.zip`) | Combined five UI/player-menu/logo changes; previous assistant said it was prepared but **not published to GitHub**. |

## Known attached visual references

The earlier conversation included screenshots of setup and tracker layouts, GitHub Pages settings, and a club logo. These references were available as user attachments while preparing these notes, **not** automatically committed to the repository:

- `IMG_7203.jpg`, `IMG_7202.jpg`, `IMG_7204.jpg`, `IMG_7205.jpg`, `IMG_7207.jpg`: iPhone screenshots showing court/shot tracker iterations and the iOS preview toolbar; use to cross-check layout, orientation and tap targets.
- `image.png` (three separate attachments): GitHub Pages settings/deployment views and the original Pickleball Tracker Game Setup mockup. Duplicate filenames refer to distinct attachment contents.
- `IMG_3393.PNG`: supplied square **Dill Pickle Club** logo, showing green pickle/ball artwork and club name. The correct eventual asset name in the app must be checked against the latest ZIP or repository.

## Working conventions / decisions to preserve

- Eldon prefers to **send multiple modifications one by one**. Log each change and hold file generation until he explicitly says **“Implement changes”** or equivalent. Then bundle the entire change set into one tested update rather than repeated deployments.
- Don't change scoring or rotation behavior as a side effect of menu/UI redesign. Ensure a large, fast single-screen tracker and no need to scroll.
- Because the app is intended for live rallies, avoiding unnecessary taps and supporting corrections are more important than visually enlarging the court.
- Retain offline usability and local saved records through upgrades; perform/encourage export backup before replacing files.
- Follow exact repository capitalization and check actual Pages settings before assuming default branch or root folder.

## Verbatim user comment log (chronological)

This section preserves the user's own 31 prior comments so future sessions can distinguish requirements from assistant proposals. Assistant response details are summarized above rather than treated as verified code changes.

<!-- The numbered log below was extracted from the supplied prior conversation context. -->

1. Would I be able to build a customised pickleball scoring app with si
   Par features to the Pickleball Scorecard iOS app I have on my phone but with the ability to add features as to whether a player won or lost a shot and select options as to why?

2. Q1: B
   Q2: C
   Q3: A

3. B, court-based
   Must be able to operate off-line

4. Proceed. Will this occur on my phone or can I log in from my PC to make changes to the app at a later date

5. Separate the setup of the game from the shot tracker input and tracking onto separate pages. Ensure the shot tracking does not require any page scrolling as there will not be time during the game to do that

6. When I select the winner option the record button is blocked by that section at the bottom

7. The panel at the top of the screen should definitely go back to the bottom as it will be faster for the user during the game. Make the court smaller to enable this to occur

8. The scoring is incorrect in v4. Use standard pickleball scoring method and automatically swap players according to pickleball rules

9. Rotate the court 90 degrees as the scorer will be sitting on the sideline at the net so will be more intuitive if layout on the phone matches the layout physically in front of them. Remember to follow the pickleball rules on where the first serve should always be served from.

10. The receiving player always is diagonally opposite the serving player

11. When I record the shot as a winner the score is not updating and the serving player is not swapping to the other side of the court for their next serve.

12. No - score not updating or player moving when I press winner and record shot

13. Proceed

14. Remove ‘In Play’ outcome and put ‘Winner’ in that position then add ‘Kitchen error’ as an outcome

15. That bottom whit box keeps coming up on the phone

16. Will we still be able to modify the app?

17. Explain the PWA installation steps

18. I'll create a GitHub account

19. GitHub account created

20. What is my website address?

21. I named it pickleball-tracker-app

22. I’m getting a 404 error—help me troubleshoot

23. image.png

24. worked perfectly. How do I do modifications to the website now?

25. I will have multiple changes - shall I tell you them one by one then tell when to reload the files?

26. Remove the sentence beginning "offline-first. Leave the same gap.

27. Set up the player names so Team A on LHS / Team B on RHS

28. When click on the player name blank out the existing details so can enter a name or alternatively select from a list of ready loaded names that can be modified at any time

29. Add a new main page that has large buttons for: Game setup; Manage Players; Player Statistics; Backup i.e. simiplify the current starting page.

30. Use this logo at the top of the new main page

31. Implement changes

## Continuity note for future maintainers

This file is a record of requirements and **assistant-reported** historical progress, not a snapshot of the current repository code. Before coding, check the actual `EldonRNZ-Pickleball-v1` branch and live deployment. Historical `sandbox://` downloads are not retained here. Append new dated decisions, changes and testing outcomes to this document when future changes are committed.
