# Purpose

Developers and everyone interested meet **every Tuesday from 4:00 to 4:30 PM CET**, to discuss anything related to the development of Theia. If you want to bring up a specific topic at the next meeting, please add it to the agenda below.

# Meeting details
https://eclipse.zoom.us/j/87062337291?pwd=S0JzVEdOS0NkNFJ0VU1rbzZURUtKQT09

# 2026-12-29, 2027-01-05
_No meeting_

# 2026-12-22
- [Nina] Eclipse Theia v1.78.x release updates: Theia IDE 1.78.100 promoted to stable

# 2026-12-15
- [Nina]
  - Release updates 1.78.x: [Theia IDE 1.78.x Preview Testing](https://github.com/eclipse-theia/theia/discussions/18562) ongoing - please join the preview testing!
    - New: The Theia agent (planned to become default agent eventually, including some clean ups, see also https://github.com/eclipse-theia/theia/issues/18539)
  - Proposal: Strengthen contribution guidelines and PR moderation
    - Make the existing recommendation to discuss larger contributions upfront more explicit and mandatory; reinforce this expectation in the feature request and PR templates
    - Enable GitHub PR limits for contributors without write access
    - **==>** We decided to apply both items starting with updating the contribution guide first and then applying the new workflow and the PR limits.
- [Stefan]
  - Agentic Review Update
  - Security Analysis Update

# 2026-12-01
- [Nina]
  - Eclipse Theia v1.78.0 release scheduled for Thursday, 2026-12-10

# 2026-11-24
- [Stefan] Theia Security Model Proposal ([#18438](https://github.com/eclipse-theia/theia/pull/18438))
- [Nina/Thomas] Discuss development of preferences (session preferences, [context-specific layers](https://github.com/eclipse-theia/theia/issues/18382) - Breakout discussion?

# 2026-11-17
- [Nina] Eclipse Theia v1.77.x release updates: Theia IDE 1.77.0 promoted to stable
- [Stefan] [AI Assisted Review Flow](https://github.com/eclipse-theia/theia/blob/master/doc/pull-requests.md#review-flow) was merged and started to apply to new PRs

# 2026-11-10
- [Nina]
  - Release updates 1.77.x (CR candidate for 2026-11): [Theia IDE 1.77.x Preview Testing](https://github.com/eclipse-theia/theia/discussions/18335) ongoing - please join the preview testing!
  - Tauri POC
    - https://github.com/eclipsesource/theia/tree/tauri-int
    - https://github.com/eclipsesource/theia/tree/tauri-int/eval
  - Follow up electron updates: patch stable version back for CR
- [Stefan] AI Review Proposal [#18356](https://github.com/eclipse-theia/theia/pull/18356)

# 2026-11-03
- [Stefan]
  - AI supported review concept for Theia
  - AI powered security reviews for Theia
- [Nina]
  - Eclipse Theia v1.77.0 release scheduled for Thursday, 2026-11-05
  - Switch to ESM modules merged today (will do an announcement in discussions and mailing list)

# 2026-10-13
- [Nina]
  - [Roadmap for Q4/2026](https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap) has been updated, please review and contribute or update if needed.

# 2026-10-06
- [Nina]
  - Eclipse Theia v1.76.x release updates: Theia IDE 1.76.0 promoted to stable
  - Patch release for 2026-08: v1.74.2 - Electron version bumped to 42.11.8 due to Nodejs security report  (details see https://github.com/eclipse-theia/theia/pull/18106)
  - Electron updates - current 42 (EOL Oct 20th)
    - Q: update to 43 or 44 (diff: newer chromium and newer node 24 version)
      - previously we aligned with VS Code to benefit from their testing, they just recently updated to 43
      - on the other hand better to stay on the newest stable one
    - Follow up Q: should we switch to a monthly electron update by default?
    - --> we decided to go to 44 and to a monthly update cycle (together with the usual npm upgrade after the release) and observe

# 2026-09-29
- [Nina]
   - Eclipse Theia v1.76.0: [Theia IDE 1.76.x Preview Testing](https://github.com/eclipse-theia/theia/discussions/18083) ongoing - please join the preview testing!
   - Release schedule 2026: Updates for the remaining 2026 releases
     - 1.77.x (CR 2026-11)
        - Extend release cycle to November 5th, 2026 (to one week after TheiaCon)
     - 1.78.x (November release)
        - Extend release cycle to December 10th, 2026 (regular December release will be skipped)
     - Resulting schedule:
       <img alt="image" src="https://github.com/user-attachments/assets/655b24b4-423b-4b11-9c1e-4a5eb33bc988" />
     - If anyone has concerns or objections to this schedule, please raise them.
- [Stefan]
  - Nodejs security reports like https://nodejs.org/en/blog/vulnerability/june-2026-security-releases
  - Q: Should we patch CR versions (bump Electron version to consume fixed node versions) - rediscuss in one or two weeks
  

# 2026-09-22
- [Nina]
   - Eclipse Theia v1.76.0 release scheduled for Thursday, 2026-09-24
      - [Endgame Plan for 1.76.x](https://github.com/eclipse-theia/theia/issues/18059)
- [Stefan] Serve frontend from a different host/cdn? [#17927](https://github.com/eclipse-theia/theia/pull/17927)

# 2026-09-15
_Light attendance expected:_ Mark, Jonas, Thomas are away


# 2026-09-08
- [Nina]
  - Release updates 1.75.x: Theia IDE 1.75.0 promoted to stable

# 2026-09-01
- [Nina]
   - Release updates 1.75.x: [Theia IDE 1.75.x Preview Testing](https://github.com/eclipse-theia/theia/discussions/17968) ongoing - please join the preview testing! Check the preview dicussion for a few highlights.
   - Planned for September: complete switch to ESM modules - Q: Should we go to version 2.x after switch to ESM modules? ==> we stay on 1.x also for this breaking change
- [Matthew]
   - Discuss PRs for [MCP hooks](https://github.com/eclipse-theia/theia/pull/17498) & [MCP uplift](https://github.com/eclipse-theia/theia/pull/17910) ==> Matthew will first continue with the MCP uplift PR
- [Stefan]
   - Ankit concluded his Eclipse Theia centric Google Summer of Code 2026 project. You can find his final report [here](https://docs.google.com/document/d/1yycuDkx62c6HbTSakUiOMdyOMB1xRs8swMUvoMvJdb8).

# 2026-08-25
- [Nina]
   - Eclipse Theia v1.75.0 release scheduled for Thursday, 2026-08-27
      - [Endgame Plan for 1.75.x](https://github.com/eclipse-theia/theia/issues/17948)

# 2026-08-18
Light attendance due to summer vacation period. No topics to discuss.

# 2026-08-11

- [Nina]
   - Release updates 1.74.x: Theia IDE 1.74.100 promoted to stable
   - Scheduled for August: drop React 18, remove webpack build support, add node 26 support, prepare switch to ESM modules (and monaco editor and builtin extension update)

# 2026-08-04

- [Nina]
   - Release updates 1.74.x (CR candidate 2026-08): [Theia IDE 1.74.x Preview Testing](https://github.com/eclipse-theia/theia/discussions/17862) ongoing - please join the preview testing!
      - Patch planned for the next days (https://github.com/eclipse-theia/theia/issues/17891)
   - Feedback to the new perspectives features please here: https://github.com/eclipse-theia/theia/issues/17860

# 2026-07-28
- [Nina]
   - Eclipse Theia v1.74.0 release scheduled for Thursday, 2026-07-30
      - [Endgame Plan for 1.74.x](https://github.com/eclipse-theia/theia/issues/17818)
- [Stefan] CJS forces Theia patching for LSP Update ([#17822](https://github.com/eclipse-theia/theia/pull/17822)) ([LSP Docs](https://github.com/Microsoft/vscode-languageserver-node#implementation))

# 2026-07-21
- [Stefan] Discuss coding guideline for classes versus interfaces + symbols ([#17792](https://github.com/eclipse-theia/theia/pull/17792))

# 2026-07-14
- [Nina]
  - Release updates 1.73.x: Promoted to stable on July 3rd
  - Theia AI: We have a few WIPs on our side (e.g., updated AI Config view, AI First perspective)
- [Matthew]
- [Stefan] External API support for Theia

# 2026-06-30
- [Nina]
   - Release updates 1.73.x: [Theia IDE 1.73.x Preview Testing](https://github.com/eclipse-theia/theia/discussions/17727) ongoing - please join the preview testing!
      - Small patch planned for tomorrow (custom agent migration / ai-registry)
   - [Roadmap for Q3/2026](https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap) has been updated, please review and contribute or update if needed.
   - Switch from CommonJS to ESM modules: we can take this over, starting in August
   - Remove webpack build support: in July for CR candidate or right afterwards in August?
     - ==> Will be done in release after CR candidate, so August (1.75.x)

# 2026-06-23
- [Nina]
   - Eclipse Theia v1.73.0 release scheduled for Thursday, 2026-06-25
      - [Endgame Plan for 1.73.x](https://github.com/eclipse-theia/theia/issues/17691)
   - We discussed the switch from commonJs to esm and concluded to plan this soon (ideally right after the next CR candidate July 1.74.x) -  see also https://github.com/eclipse-theia/theia/issues/13272

# 2026-06-16
- [Nina]
   - Release updates 1.72.x: Theia IDE 1.72.300 promoted to stable
   - New vulnerability report, scheduled to fix with 1.73.x (perhaps also follow ups)
- [Stefan] React 19 compatibility and React 19 switch ([#17567](https://github.com/eclipse-theia/theia/pull/17567))
   - Update: as discussed the full switch to React 19 is now scheduled for 1.75.x (see also https://github.com/eclipse-theia/theia/issues/17673)

# 2026-06-09
- [Nina]:
   - Release updates 1.72.x: [Theia IDE 1.72.x Preview Testing](https://github.com/eclipse-theia/theia/discussions/17582) ongoing
     - 1.72.2 patch includes fix for file watcher issue, 1.72.3 planned, promote to stable expected end of the week
- [Ankit] Onboarding experience ([#17639](https://github.com/eclipse-theia/theia/discussions/17639))

# 2026-06-02
- [Jonas]: Great news: Nina is a new project lead, congratulations!
- [Nina]:
   - Release updates 1.72.x: [Theia IDE 1.72.x Preview Testing](https://github.com/eclipse-theia/theia/discussions/17582) ongoing
   - Some reports, one severe about file watcher issues (https://github.com/eclipse-theia/theia/discussions/17595)
   - Ad merge queues from last week about bypassing the queue:
      - bypass actors: small trusted group can skip the queue. Risk: weakens queue guarantees
      - Temporary relax rule in EclipseFdn Otterdog config: needs Eclipse Foundation team member merge. Risk: too slow for urgent cases / may stay relaxed.
      - ==> decided to introduce the merge queues without bypassing option. We can re evaluate in 1-2 months if it causes any friction and revert if needed.
        ==> update: during implementation it turned out we need to define one merge method for all prs, so either squash or rebase, since we tend to use both methods we would loose a function for only very few cases where the merge queue would be useful. So will skip this feature. We can rediscuss in case this becomes more important again.

# 2026-05-26
- [Nina]
    - Eclipse Theia v1.72.0 release scheduled for Thursday, 2026-05-28
      - [Endgame Plan for 1.72.x](https://github.com/eclipse-theia/theia/issues/17551)
    - Proposal: Merge queues
      - GitHub [merge queues](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) re-run CI on each approved PR against the latest `master` (plus any earlier queued PRs) before merging, instead of trusting the PR's stale base. Today we only check merge conflicts, not build compatibility against current `master`
      - Catches semantic conflicts where two PRs are green in isolation but break when combined, keeping `master` continuously green for everyone branching off it
      - Concrete recent example: #17521 (adding tests for the code completion agent) and #17447 (white-labeling of the product name in AI features) each passed CI on their own branches, but together broke the code completion agent test on `master` and required a follow-up (#17527)
      - Queue check is intentionally lightweight (lint, build, test on single Ubuntu/Node ~15-20 min). Full matrix already passed on the PR and isn't repeated, so per-PR cost is not too high
      - Requires an repo config change (via Otterdog, `allows_merge_queue: true` + status checks on `master`)
      - I already drafted workflow + Otterdog changes a while back, but at the time it didn't seem too urgent enough to continue

# 2026-05-19
- [Nina]
  - Release updates 1.71.x: Theia IDE 1.71.101 promoted to stable

# 2026-05-12
- [Nina]
  - Release updates 1.71.x: Patch release 1.71.1 completed (dev container issue), ETA for promotion to stable tomorrow, 2026-05-13
- [Stefan]
  - Logging proposal [#15359](https://github.com/eclipse-theia/theia/pull/15359) update: Name all loggers according to this scheme: `[optional-purpose]package-name:class-name#optional-suffix`, e.g. `remote:BackendRemoteServiceImpl`
  - Combined with a regex or wildcard (`*`) based logger configuration [#17466](https://github.com/eclipse-theia/theia/issues/17466)
  - Enforced via ESLint rule [#17468](https://github.com/eclipse-theia/theia/issues/17468)
- [Colin]
  - Connecting Disposable & Inversify lifecycles [#17384](https://github.com/eclipse-theia/theia/pull/17384), [#17450](https://github.com/eclipse-theia/theia/pull/17450) and [#17476](https://github.com/eclipse-theia/theia/issues/17476)
- [Matthew]: Support for MCP Apps (and sorry to Nina :-)

# 2026-05-05
- [Nina]
  - Release updates 1.71.x: [Theia IDE 1.71.x Preview Testing](https://github.com/eclipse-theia/theia/discussions/17444) ongoing

# 2026-04-28

- [Nina]
    - Eclipse Theia v1.71.0 (RC for 2026-05) release scheduled for Thursday, 2026-04-30
      - [Endgame Plan for 1.71.x](https://github.com/eclipse-theia/theia/issues/17398)

# 2026-04-21

No meeting (OCX 2026)

# 2026-04-14
- [Nina]
  - Release updates 1.70.x:
     - Patch releases [1.70.1](https://github.com/eclipse-theia/theia/releases/tag/v1.70.1) and [1.70.2](https://github.com/eclipse-theia/theia/releases/tag/v1.70.2) published last week
     - [Theia IDE 1.70.200 promoted to stable](https://github.com/eclipse-theia/theia/discussions/17237) today
  - Discussed during the meeting that we aim for merging the [esbuild PR](https://github.com/eclipse-theia/theia/pull/14414) this week (before the OCX), then we also have enough time to adapt the theia-ide repo too.

# 2026-04-07
- [Nina]
  - Release updates 1.70.x: [Patch release 1.70.1](https://github.com/eclipse-theia/theia/issues/17267) planned, ETA tomorrow, 2026-04-08

# 2026-03-31
- [Nina]
  - Release updates 1.70.x: [Theia IDE 1.70.x Preview Testing](https://github.com/eclipse-theia/theia/discussions/17237) ongoing, patch release planned
  - [Roadmap for Q2/2026](https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap) has been updated, please review and contribute or update if needed.
- [Mark] Looked at bundling improvements:
  - Vite doesn't fit our usecase well and required too many workarounds
  - I've updated the [ESBuild PR](https://github.com/eclipse-theia/theia/pull/14414). It should be ready for testing - I'll try to fix the CI failures

# 2026-03-24
- [Nina]
    - Eclipse Theia v1.70.0 release scheduled for Thursday, 2026-03-26
      - [Endgame Plan for 1.70.x](https://github.com/eclipse-theia/theia/issues/17201)
- [Mark] Will to look into bundling improvements (Vite 8)

# 2026-03-17
- [Nina]
  - Monaco uplift 1.108.x merged, please report if you find any issues.
  - 3PP License check fails currently, as the jar cannot be download from the wrapper we are using, but it is already worked on https://github.com/eclipse-theia/theia/pull/17169

# 2026-03-10
- Growing number of Pull Requests to review [Stefan]
  - Main issues:
    - Reviewing takes considerable time
    - Reviewing is much less "publicly" awarded compared to original authorship
    - LLMs accelerate the mismatch between development time / review time.
    - Reviewing some of the pull requests feels like LLM development
  - Suggestions:
    - Split reviewing into multiple aspects (high-level/architecture, code review, testing)
    - Make reviewing more prominent, for example via git trailers, like in the Linux kernel, e.g. `Tested-by`, `Reviewed-by`, `Acked-by`, `Co-developed-by`, `Co-authored-by` (_Github/Gitlab special UI_).
    - Allow "AI reviews" to catch/improve low-mid quality contributions before non-trivial "review time" is spent
    - Other ideas?
- [Nina]
  - Monaco uplift 1.108.x: reviews welcome https://github.com/eclipse-theia/theia/pull/17140
     - Also prepared built-in extension update to 1.108.x (pending IP review)
  - @theia/preview package deprecation https://github.com/eclipse-theia/theia/issues/17143

# 2026-03-03
- [Nina]
  - Release updates 1.69.x: [Theia IDE 1.69.x Preview Testing](https://github.com/eclipse-theia/theia/discussions/17080) ongoing, promotion to stable expected Friday, Mar 3rd
  - Electron update to 39.x requires Node 24
    - PR https://github.com/eclipse-theia/theia/pull/17079 (currently adds 24 to CI matrix, increases checks per PR by 3)
    - https://nodejs.org/en/about/previous-releases
    - https://github.com/nodejs/release#release-schedule
    - End support for Node 20 already? EOL is 2026-04-30
    - ==> Result: drop already with this PR, make it explicit in the changelog that node 20 was dropped

# 2026-02-24
- [Nina]
  - Eclipse Theia v1.69.0 release scheduled for Thursday, 2026-02-24
  - l10n/localization - we added a context to the DeepL calls to improve translation quality
    - If you still find issues with certain translations starting with the new release, please let us know!

# 2026-02-17
- [Nina]
  - Release updates 1.68.x: Theia IDE promoted to stable last week, today another stable update to 1.68.201 due to a urgent fix for Mac users: https://github.com/eclipse-theia/theia/discussions/16921#discussioncomment-15832503
  - High number of open PRs at the moment, we are working on getting reviews done - many PRs from the community 🎉

# 2026-02-10
- [Nina]
  - Release updates 1.68.x: [Theia IDE 1.68.x Preview Testing](https://github.com/eclipse-theia/theia/discussions/16921) ongoing, promotion to stable expected tomorrow, Feb 11th
  - Windows Defender issue: resolved for the new version for now, Microsoft submission for detected file still pending (although current state says no malware detected) - relevant for older versions

# 2026-02-03
- [Nina]
  - Release updates 1.68.x: [Theia IDE 1.68.x Preview Testing](https://github.com/eclipse-theia/theia/discussions/16921) started
  - Update on the Windows issues from last week:
    - We decided to try to go back to the asar packaging for the Theia IDE product. (Details see https://github.com/eclipse-theia/theia-ide/pull/649 and https://github.com/eclipse-theia/theia-ide/pull/651). This was already done for the Preview 1.68.x - any feedback on that would be very welcome!

# 2026-01-27

- [Mark] Do we want to have an AI tool policy? Does the Eclipse Foundation care about this? ([reference](https://discourse.llvm.org/t/rfc-llvm-ai-tool-policy-human-in-the-loop/89159))
- [Nina]
  - Eclipse Theia v1.68.0 release scheduled for Thursday, 2026-01-29
    - [Endgame Plan for 1.68.x](https://github.com/eclipse-theia/theia/issues/16875)
  - [Theia IDE Fails to start on Windows](https://github.com/eclipse-theia/theia-ide/issues/643): we are currently working on addressing this: https://learn.microsoft.com/en-us/defender-endpoint/defender-endpoint-false-positives-negatives#false-positives-and-how-to-address-them

# 2026-01-13
- [Nina] - update built-in extensions
  - Temporarily as GH release: https://github.com/eclipse-theia/vscode-builtin-extensions/releases/tag/1.104.0
  - Ongoing PR: https://github.com/eclipse-theia/vscode-builtin-extensions/releases/tag/1.104.0

# 2026-01-06
- No meeting