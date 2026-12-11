# Project Plan

**Three National Parks, Three States · Eva Hill · CMPA 3301**

This plan applies the work breakdown and TAME risk responses from Chapter 4 of *Project Management for the Unofficial Project Manager*. The project has one developer and a $0 direct budget. The course due date was December 9, 2026, at 11:59 p.m. Central. Dates below preserve the original baseline. Final integration moved to December 10 and should be treated as late.

## Work breakdown and schedule

| ID | Task and output | Baseline | Depends on | Owner and completion check |
| --- | --- | --- | --- | --- |
| 1 | Review scope and incorporate peer feedback | Nov. 30–Dec. 6 | Assignment 03 scope and Assignment 04 feedback | Eva. Record the feedback in the scope and add the comparison table and timed visitor check to the criteria. |
| 2 | Select photos, write park stories, and verify planning sources | Dec. 1–4 | Approved park list | Eva. Match all three photos to park locations, add original captions and alt text, and identify official links. |
| 3 | Build Home, About & Planning, and the shared CSS | Dec. 3–5 | 2 | Eva. Complete two linked, styled pages with a usable comparison table, focus cues, and responsive cards. |
| 4 | Write planning documents and README | Dec. 5–7 | 1, 2 | Eva. Check that the README points to the prototype and all three documents. |
| 5 | Publish a test build on GitHub Pages | Dec. 7 | 3, 4 | Eva. The public repository and its Pages deployment are reachable. |
| 6 | Run acceptance checks and record the retrospective | Dec. 8–9 | 5 | Eva. Test both pages at 375 and 1280 pixels, keyboard navigation, images, official links, and both visitor tasks. Use a self-test if a reviewer is unavailable. |
| 7 | Submit the one repository URL in Canvas | Dec. 9 | 6 | Eva. Verify that the Canvas receipt displays the correct public repository URL. |

Tasks 2 and 3 can start before feedback closes. The comparison table must be incorporated before final testing. Photo verification, publication, and the acceptance check must finish in that order. After the baseline slipped, the recovery priority was to complete the two pages and three documents, validate the live deployment, and submit the required URL.

## TAME risk register

Score equals probability × impact on a 1–5 scale. Scores of 12 or more receive an immediate response. Eva checks the register at content selection, the first build, and publication.

| Risk and trigger | P | I | Score | Response and owner action |
| --- | ---: | ---: | ---: | --- |
| A photo is mismatched, lacks permission, or renders incorrectly. Trigger: caption cannot be verified or browser preview looks wrong. | 3 | 5 | 15 | **Mitigate.** Eva checks the source and location, exports fresh web JPEGs, and verifies the rendered image before committing. Replace any unverified photo before publishing. |
| Park information becomes stale. Trigger: the dates, access rules, or tour hours change. | 4 | 4 | 16 | **Transfer.** The National Park Service maintains its own road, entry, and tour information. Eva links to those official pages and keeps responsibility for checking that the links still open. |
| Maps, booking, or live forecasts grow the schedule. Trigger: a proposed feature adds another service or page. | 3 | 4 | 12 | **Eliminate.** Eva keeps the two-page boundary and uses official links for these services. Record new ideas for after course acceptance. |
| A deployment is delayed or uses the wrong branch. Trigger: Pages shows an older version or returns an error. | 3 | 5 | 15 | **Mitigate.** Publish from the root of `main`, check the latest deployment, and open the actual public URL before submission. |
| A classmate is unavailable for prototype testing. Trigger: no reviewer can complete the tasks before the final check. | 3 | 2 | 6 | **Accept.** Eva runs the documented task script and labels it a self-test. An independent reviewer can repeat the script later. |
| The course deadline is missed. Trigger: the release check has not started by the day before the due date. | 3 | 5 | 15 | **Mitigate.** Set an earlier publishing checkpoint, cut optional work first, check whether Canvas still permits submission, and report lateness accurately. |

## Communication and change control

Use the scope and README as the comparison points during review. Record the reason for any proposed change and its effect on time, quality, and budget before altering the two-page plan. Use commits to record meaningful changes. The release check covers the public repository, live Pages URL, prototype links, and Canvas receipt.
