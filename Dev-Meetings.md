# Purpose

Developers and everyone interested meet **every Tuesday at 4 PM CET**, to discuss anything related to the development of Theia. If you want to bring up a specific topic at the next meeting, please add it to the agenda below.
We have a backup session **every Wednesday at 5 PM CET** for more detailed discussions identified on Tuesday (same meeting link)

# Meeting details 
https://eclipse.zoom.us/j/87062337291?pwd=S0JzVEdOS0NkNFJ0VU1rbzZURUtKQT09

# 2024-01-16

- [Mark] Collaboration support will be ready for an initial review starting this week
- [Mark] Does anyone know whether there's a way to "undeploy" an extension from open-vsx? See also https://github.com/EclipseFdn/open-vsx.org/issues/2294
- [Jonas] Mark Theia Git extension as deprecated now!?
- [Thomas] Outcome of ESM discussion: https://github.com/eclipse-theia/theia/issues/13272
- [Thomas] Monaco upgrade PR is ready for review: https://github.com/eclipse-theia/theia/pull/13217
- [Thomas] Community patch release. So far:
  - https://github.com/eclipse-theia/theia/pull/13250
- [Jonas] Thanks to everyone for beeing active on reviews again (after Christmas break)
- [Stefan] Phosphor.js => Lumino

# 2024-01-09
- [Jonas] Close Dicourse and use Github discussions only. Should we migrate data from discourse?
- [Thomas] Complete retirement `github.com/theia-ide` by moving `vscode` fork to `eclipe-theia`?
- [Thomas] Move Theia to ESM modules?
  - [Mark] See also [this issue](https://github.com/eclipse-theia/theia/issues/13237) that would be improved if we were to use ESM modules
- [Jonas] Who has npm access? Who wants / needs?
- [Jonas] Theia IDE published!
- [Jonas] Theia IDE release process / Update Channels

# 2023-12-19
- [Jonas] Theia IDE release process
- [Jonas] Important PRs for the release:
   - https://github.com/eclipse-theia/theia/pull/13176 => VS Code compat 
   - https://github.com/eclipse-theia/theia/pull/13178 => VS Code extension installation
   - https://github.com/eclipse-theia/theia/pull/13173 => No quit on dirty editor
   - https://github.com/eclipse-theia/theia/pull/13155 => set Electron user path
- [Jonas] [Roadmap 2024/Q1](https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap)
- [Mark] Use GitHub Actions for theia-website. See also [this issue](https://github.com/eclipse-langium/langium-website/issues/185).

# 2023-12-12
- [Jonas] [Roadmap 2024/Q1](https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap)
- [Jonas] Community release announcement THIS Thursday. Integrating technologies, please add your version to https://theia-ide.org/releases/
- [Jonas] IDE Release and [website update](https://github.com/eclipse-theia/theia-website/pull/470) next Thursday
- [Jonas] Reorganizing Dog Fooding Issue to theia IDE issue: https://github.com/eclipse-theia/theia/issues/12693

# 2023-12-05
- [Jonas] VS Code Compat: https://github.com/eclipse-theia/theia/issues/13143
- [Jonas] VS Code declarative API: https://github.com/eclipse-theia/theia/issues/13051
- [Jonas] Community release announcement this Thursday. Integrating technologies, please add your version to https://theia-ide.org/releases/
- [Matthew] TraceCompass Process report Meeting: https://www.dorsal.polymtl.ca/en/evenements/dec2023/

# 2023-11-28
- [Jonas] Delete empty repos?
  - https://github.com/eclipse/theia-java-extension
  - https://github.com/eclipse/theia-python-extension
- [Jonas] Release on Thursday, important PRs?
- [Jonas] Community release final this Thursday. Integrating technologies, please add your version to https://theia-ide.org/releases/

# 2023-11-21
- [Thomas] Large change in how we handle back end/front end connections: https://github.com/eclipse-theia/theia/pull/13082
- [Thomas] License checks are (bogusly) failing. Any clues? https://github.com/eclipse-theia/theia/actions/runs/6935431397/job/18865537817
  - [Edit] Related Information:
    - https://gitlab.eclipse.org/eclipsefdn/emo-team/emo/-/issues/616
    - https://gitlab.eclipse.org/eclipsefdn/emo-team/iplab/-/issues/11614
    - https://gitlab.eclipse.org/eclipsefdn/emo-team/iplab/-/issues/11615
- [Jonas] Reminder: Community release 2023-11 next week. Any know issues with 1.43.1?
- [Jonas] Theiacon Videos are out: https://www.youtube.com/playlist?list=PLy7t4z5SYNaQ0cajexl1uZhiZwiD93v9g

# 2023-11-14
- [Jonas] Reminder [TheiaCon](https://events.eclipse.org/2023/theiacon/) tomorrow and on Thursday
- [Jonas] Theia IDE logo: 
![TheiaIDE](https://github.com/eclipse-theia/theia/assets/1052615/774b637f-d579-4de8-960f-adccb981f682)
- [Thomas] Can I get some love for this PR? https://github.com/eclipse-theia/theia/pull/12818
- [Vlad] Quick implementation question for this PR: https://github.com/eclipse-theia/theia/pull/12995
- [Matthew] Show **the slide**

# 2023-11-07

- [Mark] We might need a 1.43.1 patch release that includes [this fix](https://github.com/eclipse-theia/theia/pull/13054).
- [Mark] The [Eclipse Oniro project](https://oniroproject.org/) will use Theia as the IDE-of-choice to develop applications for the OS.
- [Jonas] VS Code API 1.83 task created: https://github.com/eclipse-theia/theia/issues/13062
- [Jonas] Declarative API missing: https://github.com/eclipse-theia/theia/issues/13051
- [Jonas] Theia IDE:
   - Change website (add new section and rename Blueprint to Theia IDE) = https://github.com/eclipse-theia/theia-website/pull/470
   - In Blueprint, change the user visible parts
   - Suggestion for logo: TheiaCon logo
   - Silent beta in December
- [Jonas] [Theia community call](https://github.com/eclipse-theia/theia/wiki/Theia-Community-Call)


# 2023-10-31
- [Thomas] [Plugin issues upon reconnect](https://github.com/eclipse-theia/theia/issues/12823). Move to a timeout-based architecture or fix reconnect logic?
- [Thomas] Any more comments on https://github.com/eclipse-theia/theia/pull/13029?
- [Jonas] Reminder: 1.43 is the release candidate for the 2023-11 community release
- [Jonas] Establish a Theia community call? COP community of practise?

# 2023-10-24

- [Thomas] What "tags" are we using in code to mark necessary work once we've uplifted Monaco? `@monaco-uplift` in a comment, what else?
- [Thomas] What should the meaning of `@stubbed` be with respect to functionality not used by Theia/Monaco?
- [Thomas] What is the state of the built-ins upgrade? Currently latest is 1.79.0
- [Mark] A review on [#12993](https://github.com/eclipse-theia/theia/pull/12993) would be great - it contains an important i18n bugfix.
- [Jonas] Reminder: There is a community test suite: https://github.com/eclipse-theia/theia-e2e-test-suite
- [Jonas] Theia IDE : We will start this initiative. For now, contributions are very welcome on: https://github.com/eclipse-theia/theia/issues/12693 as well as testing of Blueprint
- [Jonas]: Release on Thursday, any high prio PRs?
- [Thomas]: Multi-Author PRs an squashing commits: what's the right thing to do?
- [Philip]: Moving website hosting to Eclipse infrastructure
- [Philip]: Adding MIT license to Theia Blueprint

# 2023-10-17

- Light agenda, the majority of committers are currently attending [EclipseCon 2023](https://www.eclipsecon.org/2023)

# 2023-10-10

- [Mark (on vacation)] FYI: VSCode [starts supporting floating windows](https://code.visualstudio.com/updates/v1_83#_floating-editor-windows-exploration)
- [Jonas] PRs are pilling up, any ideas on how to resolve this?

# 2023-10-03

- [Vince] potential `v1.42.1` patch release to fix regression: https://github.com/eclipse-theia/theia/pull/12964.

# 2023-09-26

- [Vince] Reminder, `v1.42.0` release is scheduled for Thursday, September 28th.
- [Matthew] Present Theia tracing diagrams.
- [Jonas] [Roadmap for Q4](https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap)
- [Jonas] Tuesday next week: public holiday in Germany

# 2023-09-19
- [Jonas] Coordination on start-up performance work (see also [epic to collect the work on start-up performance](https://github.com/eclipse-theia/theia/issues/12924))

# 2023-09-12

- [Jonas] Capturing technical debt in PRs. Suggestion to add this to the PR template. "Follow-Up": Please list potential follow-up work, including know issues, possible future work, identified technical debt and potentially introduced technical debt. If the PR introduces technical debt, specify the reason, why this is acceptable. 
- [Jonas] Maybe also introduce a label "technical debt" or something similar?
- [Jonas/Johannes] Bring back @next builds see [this issue](https://github.com/eclipse-theia/theia-blueprint/issues/278) for the discussion
- [Mark] I've nominated [Jonah Iden](https://projects.eclipse.org/projects/ecd.theia/elections/election-jonah-iden-committer-eclipse-theia%E2%84%A2) as a Theia committer. Please vote on the election :)
- [Mark] There is a longstanding PR ([#12590](https://github.com/eclipse-theia/theia/pull/12590)) that might be worthwhile to merge to improve the web-only API in the future. Also asking for further reviews on the [Remote SSH Support PR](https://github.com/eclipse-theia/theia/pull/12618) :)

# 2023-09-05

- [Vince] Time to deprecate the `@theia/git` extension? https://github.com/eclipse-theia/theia/issues/12745
- **[Jonas] Please submit to [TheiaCon](https://events.eclipse.org/2023/theiacon/) and [Community day](https://docs.google.com/forms/d/e/1FAIpQLSevu2lj_hHqM3T8DMInDVio6yT1l-zZ2xYxmQ0atYWE8ZoJYQ/viewform)**
- [Jonas] [VS Code compat 1.81](https://github.com/eclipse-theia/theia/issues/12885)
- [Kostiantyn] Is it time to make Theia IDE to be the first-class citizen in the ecosystem?
   - Give a pure open-source alternative for the developers.
   - The same usage as VS Code, but Theia.
   - Download links for the major platforms directly on Theia home page.
   - A proposition from Matthew: change structure of Theia home page to have two major sections – IDE and Framework, and move a part of the current content under Framework section.

# 2023-08-29
- [Thomas] Release endgame. Who does what? https://github.com/eclipse-theia/theia/issues/12694
- [Thomas] Bumping API versions takes too much work (NLS update, built-ins bump). Can we automate this?<br>
  There are a couple of things preventing us from having this fully automated:
  - extension version on open-vsx cannot be overridden once published, we need to be sure we get the built-ins correct before we publish
  - we need to IP-check every time we bump the built-ins. Marc suggested we get the EF to IP-Check every release if VS Code from github. That way, we would have automatic approval.
- [Thomas] 1.40.1 community release: any more issues? https://github.com/eclipse-theia/theia/issues/12856
- [Thomas] Notebook API, how to proceed: https://github.com/eclipse-theia/theia/pull/12442/<br>
  We have commitment from Mark, etc. to follow up on the comments in the PR even after merging.

# 2023-08-22
- [Jonas] Please submit to [TheiaCon](https://events.eclipse.org/2023/theiacon/) and [Community day](https://docs.google.com/forms/d/e/1FAIpQLSevu2lj_hHqM3T8DMInDVio6yT1l-zZ2xYxmQ0atYWE8ZoJYQ/viewform) Deadlines are approaching!
- [Stefan] Sneak Preview - [Backendless Theia](https://github.com/eclipse-theia/theia/issues/12852)
- [Jonas] Community release next week, any candidates to patch? (so far: https://github.com/eclipse-theia/theia/issues/12780)


# 2023-08-15
- [Jonas] Submit to [TheiaCon](https://events.eclipse.org/2023/theiacon/) and [Community day](https://docs.google.com/forms/d/e/1FAIpQLSevu2lj_hHqM3T8DMInDVio6yT1l-zZ2xYxmQ0atYWE8ZoJYQ/viewform)
- [Mark] Asking for reviews on [#12442](https://github.com/eclipse-theia/theia/pull/12442) and [#12618](https://github.com/eclipse-theia/theia/pull/12618). Getting those into the August release would be great :)
- [Mark] We're making good progress on the collaboration feature, see [sneakpeek](https://github.com/eclipse-theia/theia/assets/4377073/e1be28db-fb19-4c73-a093-f42d3e6a5608). We probably plan to make the collaboration server/protocol a TypeFox orga project. Any thoughts on that?
    - We've decided to put it into the `eclipse-theia` organization instead.


# 2023-08-08
- [Jonas] [Add npm tags to community releases?](https://github.com/eclipse-theia/theia/issues/12781)
- [Thomas] Should we do a Monaco uplift? Last one was 9 months ago (https://github.com/eclipse-theia/theia/issues/12679). 
- [Vince] Released vscode built-ins 1.79.0 yesterday

# 2023-08-01
- [Thomas] Should we do a Monaco uplift? Last one was 9 months ago (https://github.com/eclipse-theia/theia/issues/12679).
- [Mark] There has been some discussion around awaiting plugin startups. ARM might upstream something if there's interest.

# 2023-07-25
- [Jonas] Upcoming release (Thursday) is the release candidate for the community release. Can we aim for VS Code 1.79 compatiblity?
- [Thomas] With 1.79.0, we should also update the built-ins.
- [Thoma/Jonas] List of [Improvements for Dog-Fooding Theia](https://github.com/eclipse-theia/theia/issues/12693)
- [Jonas] [Issue for the @theia/git deprecation](https://github.com/eclipse-theia/theia/issues/12745)
- [Jonas] Reminder: Adopters can get [listed on the Theia homepage](https://ecdtools.eclipse.org/adopters/get-listed/)
- [Jonas] I am ooo next week

# 2023-07-18
- [Jonas] Anyone aware of [lumino](https://github.com/jupyterlab/lumino), successor of Phosphor.js at Jupyter
- [Jonas] Deprecate Git extension? Announce on mailing list, forum and release blog => Then remove?

# 2023-07-11
- [Mark] Another request to review the [Remote SSH](https://github.com/eclipse-theia/theia/pull/12618) support. A lot of parties are interested in it, but there hasn't been anyone to review it yet.
- [Matthew] I just had a meeting with KillerKoda. They are OK with putting their logo on the theia adopters list and would like to join dev meetings. They stated vscode was too innefficient compared to theia.
- [Paul] News on `next` release?
  - Stop publishing next: https://github.com/eclipse-theia/theia/pull/12699

# 2023-07-04

- [Mark] Please provide feedback on the [draft PR](https://github.com/eclipse-theia/theia/pull/12677) about the proposed live share architecture/concept
- [Jonas] Please review and adapt [roadmap for Q3](https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap)
- [Jonas] Please remember: The July release is the release candidate for the next community release
- [Jonas] I am ooo next week
- [Jonas]: Help is needed for the proposed API to enable updating the build ins (community release upcoming): https://github.com/eclipse-theia/theia/issues/12613
- [Jonas] Let's look at stale PRs!
- [Jonas] Let's look at bug votes!

# 2023-06-27

- [Mark] Thoughts on [#12354](https://github.com/eclipse-theia/theia/pull/12354)? (Discussion inside)
- [Mark] I've started evaluating solutions for [collaboration support](https://github.com/eclipse-theia/theia/issues/2842). [Click here](https://typefox.notion.site/Theia-Collaboration-Feature-d5204b5cf8694a95b55b49e0014f461c?pvs=4) for more info.
- [Vince] Reminder that the v1.39.0 release is scheduled for June 29th 2023.
- [Jonas]: Help is needed for the proposed API to enable updating the build ins (community release upcoming): https://github.com/eclipse-theia/theia/issues/12613
- [Jonas] Let's look at stale PRs!
- [Jonas] Let's look at bug votes!

# 2023-06-20

- [Mark] Small update on last weeks SSH announcement: The feature is now fully complete, including server setup on remote machines. See [#12618](https://github.com/eclipse-theia/theia/pull/12618)
- [Jonas] Let's look at stale PRs!
- [Jonas] Let's look at bug votes: [Embedding Theia] (https://github.com/eclipse-theia/theia/issues/8531)

# 2023-06-13

- [Mark] Please be aware to not tag patch releases as `latest` on npm if they happen after the latest minor release (currently, `latest` points to `1.37.2`, even though `1.38.0` has already been released).
- [Mark] The main PR for SSH remote support is now [ready for review](https://github.com/eclipse-theia/theia/pull/12618). Note that it doesn't include the "full" feature.
- [Jonas] Let's look at stale PRs!
- [Jonas] Let's look at bug votes: [Branding: Theia should has favicon icon #3600](https://github.com/eclipse-theia/theia/issues/3600)
- [Marc] Will soon merge [PR](https://github.com/eclipse-theia/theia/pull/12584) tweaking license headers: license SPDX. In-flight PRs may want to rebase once my PR is merged, specially if added new source files. 


# 2023-06-06
- [Marc] Wayne has requested that we stop using the old term "CQ" and instead use "IP Check ticket" or such. In that spirit, I have created a new label in this repo: `IP Ticket required`, and I have renamed our old label to `CQ Required (deprecated)`. I encourage you to use the new label, e.g. whenever you think an issue or PR will require assistance by the Eclipse Foundation IP Team.
- [Jonas] Change wording for Blueprint? https://github.com/eclipse-theia/theia-website/pull/427
- [Mark] We're looking into uploading compiled native dependencies to GitHub. See [this repo](https://github.com/jonah-iden/theia-native-dependencies). What is the best course of action to migrate this to the `eclipse-theia` organization?

# 2023-05-30
- [Jonas] Liveshare: We will evaluate TogetherJS, any thoughts?
    - [Mark] We've been looking at [yjs](https://yjs.dev/), and believe it might be better suited.
- [Mark] Remote Development support PR will soon be ready for a review. Who's interested in reviewing?
- [Paul] Coding guideline for injected fields: Remove `readonly` modifier?\
  https://github.com/eclipse-theia/theia/discussions/12580
- [Paul] Heads up for breaking change regarding the generated files layout:\
  https://github.com/eclipse-theia/theia/pull/12412#issuecomment-1560819479
- [Jonas] Let's look at stale PRs!
    - [Jonas] Test API
- [Jonas] Let's look at bug votes: https://github.com/eclipse-theia/theia/issues?q=is%3Aissue+is%3Aopen+sort%3Areactions-%2B1-desc
    - Support GPG-signing & verifying commits https://github.com/eclipse-theia/theia/issues/6299
      - [Marc] I investigated and found that automatic GPG-signing is possible, when using `@theia/git` or the `vscode built-in git`. See my findings [here](https://github.com/eclipse-theia/theia/issues/6299#issuecomment-1569060972)

# 2023-05-23
- [Paul] OK to merge [inversify update](https://github.com/eclipse-theia/theia/pull/12425)? It is a big breaking change.
- [Thomas] 1.37.2 Current state https://github.com/eclipse-theia/theia/issues/12518
- [Vince] `v1.38.0` release scheduled for Thursday 25th, 2023.
- [Jonas] Let's look at bug votes: https://github.com/eclipse-theia/theia/issues?q=is%3Aissue+is%3Aopen+sort%3Areactions-%2B1-desc
   - Code Snippets https://github.com/eclipse-theia/theia/issues/3686
- [Jonas] Let's look at stale PRs!
- [Matthew] Ericsson wants to share UX documentation for multi-user in Theia applications.


# 2023-05-16
- [Thomas] Some Uses of VS Code code in plugin host or back end (e.g. https://github.com/eclipse-theia/theia/blob/master/packages/plugin-ext/src/plugin/quick-open.ts#L34) have crept in recently. Is this appropriate?
- [Thomas] Community releases vs. Patch Releases? 
- [Marc] I created a new [Discussion](https://github.com/eclipse-theia/theia/discussions/12519) about ways I think we are being wasteful in our usage of 3PP project resources (e.g. from GitHub, npm). I think it would not be too difficult to do better.
- [Thomas] Next community patch release: what and when? https://github.com/eclipse-theia/theia/issues/12518
- [Thomas] Code structure for proposed API: move to VS Code system? https://github.com/eclipse-theia/theia/discussions/12450#discussioncomment-5904954

# 2023-05-09

- [Mark (on vacation)] We now have a [Eclipse Matrix Room for Theia](https://chat.eclipse.org/#/room/#ecd.theia:matrix.eclipse.org) :)
- [Jonas] Handling of proposed APIs for built-ins! https://github.com/eclipse-theia/theia/discussions/12450
- [Jonas] I am ooo for the next dev call
- [Jonas] Let's look at bug votes: https://github.com/eclipse-theia/theia/issues?q=is%3Aissue+is%3Aopen+sort%3Areactions-%2B1-desc
   - Live Share/ Collaboration Mode https://github.com/eclipse-theia/theia/issues/2842
   - Touch interfaces https://github.com/eclipse-theia/theia/issues/3557

# 2023-05-02

- [Marc] GitHub repo setting: _Require branches to be up to date before merging_ : we've been using it for one month. Now is the chance to evaluate our experience and decide whether we keep it or not, going forward. As already reported, it brings extra friction when trying to merge a contribution from a non-committers, sometimes from "difficult" timezone vs reviewer? See [doc](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging) 
   - We currently use the `Strict` status checks option. We could consider trying `Loose`, along with committers being pro-active about requesting that any PR branch, that has not updated in a while, be rebased on latest master branch by the author, before being merged. 
      - opened a [ticket](https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/3126) to remove the obligation for the PR branch to be up-to-date before merging
- [Paul] Handling of proposed APIs? https://github.com/eclipse-theia/theia/discussions/12450
- [Mark] Switch to [Matrix](https://chat.eclipse.org) for chatting?
- [Thomas] Backport to 1.37.1 issue opened: https://github.com/eclipse-theia/theia/issues/12479
- [Kevin] Hand over of test feature: See https://github.com/eclipse-theia/theia/issues/10669#issuecomment-1524049538

# 2023-04-25

- [Jonas] Urgent reviewers needed for VS Code 1.76 (maybe 1.77): https://github.com/eclipse-theia/theia/pull/12453 and https://github.com/eclipse-theia/theia/pull/12454
- [Jonas] Initial Notebook supprt: https://github.com/eclipse-theia/theia/pull/12442
- [Jonas] Community release candidate this Thursday, please try to get PRs merged
- [Mark] Interesting BR: https://github.com/eclipse-theia/theia/issues/1518#issuecomment-1521833803

# 2023-04-18

- [Jonas]: Bug voting and "community pulse" label
- [Jonas]: Re-adding the licenses to our repository? Currently, license detection is broken.
    - [Mark]: I've prepared [this PR](https://github.com/eclipse-theia/theia/pull/12424) to fix the issue. See this change in action over at [the test repo](https://github.com/msujew/license-test).
- [Mark]: We have a few issues with the newest version of Inversify. See [this PR](https://github.com/eclipse-theia/theia/pull/12425). How do we deal with that?
- [Paul]: Call for feedback on multi-ovsx registries. We need people that plan on using the feature to test and [give feedback on the implementation](https://github.com/eclipse-theia/theia/pull/12040).
- [Thomas] "Competing" PRs for context isolation: (https://github.com/eclipse-theia/theia/pull/12299 vs. https://github.com/eclipse-theia/theia/pull/12380) How to proceed?
- [Matthew] Students hand over

# 2023-04-11

- [Jonas]: Reminder: Next release is the candidate for the next community release. We should try to merge from our pile of PRs.
- [Mark]: Does someone know whether the `require.cache` [cleanup for plugins](https://github.com/eclipse-theia/theia/blob/2b81f49736019652febf2c7da464d18813fe1768/packages/plugin-ext/src/hosted/node/plugin-host-rpc.ts#L116-L149) is still needed?

# 2023-04-04

- [Mark] TypeFox will be working on a few features:
    - Remote SSH Support (i.e. working on remote systems with Electron)
    - Is backend code bundling in this context also interesting for Theia adopters?
- [Jonas] Check the proposal on [Telemetry API](https://github.com/eclipse-theia/theia/issues/12232)
- Update on Test API
- [Marc] Attempting to solidify the Playwright test suite: [#12373](https://github.com/eclipse-theia/theia/pull/12373)
- [Jonas] License of repo not identified (https://github.com/eclipse-theia/theia/issues/11300)

# 2023-03-28
- the meeting is back to the regular time for participants from North America
- __Require branches to be up to date before merging__ PR option: there are some drawbacks, as stated by Vince's email on the mailing list. Let's discuss it.
- PRs are piling up, please consider to review some
- Please update [Roadmap for Q2/23](https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap).
- [Vince] reminder that the `1.36.0` release is scheduled for Thursday, 30th

# 2023-03-21
- [Marc] For PRs, enable strict __Require branches to be up to date before merging__ setting? See [here](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/about-protected-branches#require-status-checks-before-merging) for more details about this option (first one in the table below).
   - update: opened a [ticket](https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/2846) to request the option be enabled
   - update 2: done. This is what it will look-like, when a PR is not up-to-date vs master : 
![image](https://user-images.githubusercontent.com/25749063/227231053-bdb99e56-835c-415a-956d-9fa6d897f8a3.png)
- [Jonas] Please update [Roadmap for Q2/23](https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap).
- [Paul] Ongoing review for [Electron context isolation](https://github.com/eclipse-theia/theia/pull/12299).
- [Thomas] Pending community patch release: https://github.com/eclipse-theia/theia/issues/12297

# 2023-03-14

- [Thomas] We've got requests for another community patch release: [#12297](https://github.com/eclipse-theia/theia/issues/12297)
- [Emil] Additional parameters for Theia CLI, e.g. --list-extensions and --install-extensions see [here](https://github.com/eclipse-theia/theia/issues/12298)
- [Thomas] Progress on context isolation.

# 2023-03-07

- [Thomas] We're planning to introduce context isolation to fix "Electron security considerations" [#2018](https://github.com/eclipse-theia/theia/issues/2018). This would mean no-more nodejs in the electron browser code and no more electron-remote. What's the impact on adopters?
- [Paul] Introduction of a backend-wide file locking mechanism: https://github.com/eclipse-theia/theia/pull/12236
- [Rob] Proxy issues: https://github.com/eclipse-theia/theia/issues/11911

# 2023-02-28

- [Mark] We should start upgrading Electron soon. We're starting to run into issues with its built-in Node.js version (see also [here](https://github.com/eclipse-theia/theia/pull/12192#issuecomment-1446453032))
- [Paul] Need help to review https://github.com/eclipse-theia/theia/pull/11499
- [Jonas]: Community patch update done (1.34.2)
- [Marc] The browser test suite should be back to being relatively stable. Please rebase your PRs if they still fail on that suite and pay attention to error reported. Ping me if unsure.
- [Matthew] Review multi openVSX patch

# 2023-02-21
- [Thomas] Does "ShellTerminalProfile modify method broken" [#12197](https://github.com/eclipse-theia/theia/issues/12197) warrant a bugfix release?
- [Vince] Reminder that `v1.35.0` is scheduled for this Thursday, February 23rd 2023. 
- [Jonas] VS Code Compat: All 1.74 tickets are assigned, we will create an umbrella for 1.75 already
- [Jonas] State from the testing API?
- [Jonas] Notebook API update
- [Marc] [Flaky browser test suite](https://github.com/eclipse-theia/theia/issues/12081): a [PR](https://github.com/eclipse-theia/theia/pull/12117) is under review that should make that suite useful again. 
- [Thomas] [Electron Isolated Browser Window](https://github.com/eclipse-theia/theia/issues/2018). Thoughts? Experiences?
- [Matthew] Ericsson statement about Theia
- [Marc] an old bug resurfaced in the work on the browser test suite: [[python] plugin-storage/global-state.json: Unexpected end of JSON input](https://github.com/eclipse-theia/theia/issues/8384). Root cause: potential race condition between nodejs read/write functions. Need to flush in between. See vscode [fix](https://github.com/microsoft/vscode/commit/974bce453ec0d39996bda3d4bf31707ca1825c94)

# 2023-02-14
- [Jonas] Self Hosting Theia: https://github.com/eclipse-theia/theia/issues/12163
- [Jonas] VS Code 1.74 to be picked up: https://github.com/eclipse-theia/theia/issues/12019
- [Jonas] PRs are piling up a bit
- [Jonas] Add compatible technologies to community release page: https://theia-ide.org/releases/ (Sprotty, Langium, Tracecompass?)
- [Vince] Heads-up that Node 14 will be dropped with https://github.com/eclipse-theia/theia/pull/12169

# 2023-02-07
- [Thomas] Self-hosting Theia: should we pursue it?
It's no secret the lots of developers use VS Code to develop Theia. From experience, I believe our code base would benefit greatly from being used by our contributors. The question is: why don't we? What is keeping us from self-hosting and does the community believe this would be a goal worth putting time and money into?
- [Vince] potentially drop support for Node 14. Plugins targeting the `1.68.1` API are developed for Node 16 and we should probably follow the same [runtime present in VS Code](https://github.com/microsoft/vscode/blob/30d9c6cd9483b2cc586687151bcbcd635f373630/build/npm/preinstall.js#L12-L18).
- [Matthew]: Electron Update
- [Mark] Revisit the decision to allow to move any widget anywhere (related to [tab API implementation PR](https://github.com/eclipse-theia/theia/pull/12109)). Discussion [over here](https://github.com/eclipse-theia/theia/discussions/12157)

# 2023-01-31

- [Mark]: Revisit the decision to allow to move any widget anywhere (related to [tab API implementation PR](https://github.com/eclipse-theia/theia/pull/12109))
- [Jonas] We will backport the tab API support to the community release (for 1.68 support)
- [Jonas] PRs are open to support 1.70 on main

# 2023-01-24

- Reminder: release scheduled for Thursday January 26th, 2023
- Will include stepping supported vscode extensions API to ~~v1.68.1~~ v1.67.2
  - note: vscode builtins are not yet published for that API. In the meantime v1.64.2 should work well.

# 2023-01-17
- [Thomas] Are we on track for [1.64](https://github.com/eclipse-theia/theia/issues/11520) or [1.68](https://github.com/eclipse-theia/theia/issues/12029) compat in the Jan. release? Also: https://github.com/eclipse-theia/theia/issues/10102
- [Thomas] State of UI tests: they only run on Ubuntu and are flaky and output spurious error messages. IMO, this is starting to impact our velocity. How can we improve this?
- [Jonas] Arduino asks for input on [their PR](https://github.com/eclipse-theia/theia/pull/11984)
- [Jonas] End game for community release candidate on Jan 26th
   - [Multiple openVSX instance](https://github.com/eclipse-theia/theia/pull/12040)
   - [Support for Tab API](https://github.com/eclipse-theia/theia/issues/11692) (currently stubbed)

# 2023-01-10

- [Paul] [list extensions from multiple `OpenVSX` registries PR is out](https://github.com/eclipse-theia/theia/pull/12040), please give feedback if interested in the feature.
- [Jonas] Jan release will be community release candidate
  - We aim at VS Code compat [1.64](https://github.com/eclipse-theia/theia/issues/11520) and potentially [1.68](https://github.com/eclipse-theia/theia/issues/12029)
  - Anything else to watch?
- [Jonas] [VS Code mock ticket](https://github.com/eclipse-theia/theia/issues/12010)

# 2023-01-03

No items.