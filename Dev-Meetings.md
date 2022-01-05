# Purpose

Developers and everyone interested meet **every Tuesday at 3 PM UTC**, to discuss anything related to the development of Theia. If you want to bring up a specific topic at the next meeting, please add it to the agenda below.

# Meeting details 
https://bluejeans.com/932461021

# Agenda, Next
- [Jonas] This page is too long, I cannot edit it anymore :-)
- [Jonas] Milestones ar not used at all at the moment, shall we use them?


# Agenda, 2021-12-21
- [Marc] No dev-meeting for next week (December 28th). I will not be back on January 4th but a meeting can still occur. I will be back on January 11th. 
- [Marc] Thomas M. is moving-on
- [Jonas]: Please update the roadmap: https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap

# Agenda, 2021-12-14
- [Ken] Toolbar demo (at end of meeting). See [discussion topic](https://github.com/eclipse-theia/theia/discussions/10501)
- [Gabriel B.] Inclusion of [10448](https://github.com/eclipse-theia/theia/pull/10448)
- [Thomas] File system performance [9514](https://github.com/eclipse-theia/theia/issues/9514): we can fix it, but it's a big change
- Release scheduled for December 16th due to holidays

# Agenda, 2021-12-07
- [Colin] Breaking changes to `WindowService` in [10379](https://github.com/eclipse-theia/theia/pull/10379).
- [Colin] Direction of the `callhierarchy` package.
- [Ken] Posted [discussion topic](https://github.com/eclipse-theia/theia/discussions/10501) about upstreaming our toolbar. Plan to demo next week.
- [Jonas]: Where to host Page Object Model for System Test: PR open to enable PlayWright tests: https://github.com/eclipse-theia/theia/pull/10494
- [Mark] Refactoring the communication layer by using `socket.io`. See PR [#10514](https://github.com/eclipse-theia/theia/pull/10514).
- Project `theia-dev` mailing list: subscribe and find the archive [here](https://accounts.eclipse.org/mailing-list/theia-dev)

# Agenda, 2021-11-30
- Page Object Model for System Test: PR open to enable PlayWright tests: https://github.com/eclipse-theia/theia/pull/10494
- Theia 1.20.0 was released last Thursday. Blueprint is [being updated](https://github.com/eclipse-theia/theia-blueprint/pull/182) to use it.

# Agenda, 2021-11-23
- Jonas : Performance PRs: https://github.com/eclipse-theia/theia/issues/10443
- Thomas: Performance implications of json encoding RPC: https://github.com/eclipse-theia/theia/issues/9514#issuecomment-976650156

# Agenda, 2021-11-16
- Paul: Enable TypeScript strict checks? https://github.com/eclipse-theia/theia/issues/10417
- [TheiaCon](https://events.eclipse.org/2021/theiacon/) this week!
- Blueprint CI Fixed, [new packages](https://projects.eclipse.org/projects/ecd.theia/downloads) published for first time in a couple of months
- Jonas: Please register for the Theia Hackathon NOW! https://forms.gle/DKNGprHEK5B5LPR49
- Mark: Are we able to use the DeepL Web-API to translate Theia? See PR [#10187](https://github.com/eclipse-theia/theia/pull/10187).
  - Result of the discussion: Create a CQ, the legal team will decide whether it's alright.


# Agenda, 2021-11-09
- meeting back at usual local time for most of Europe and North America
- TheiaCon: time to push for registrations. Register here: https://events.eclipse.org/2021/theiacon/
- Blueprint CI: still not working but good progress made. Mac signing service now works


# Agenda, 2021-11-02
- switching meeting time starting this week, to 3 PM UTC, following time change in Europe. America will follow next week.
- [Rob] Disk usage for theia-blueprint downloads
  - [Marc] Saw that email too, and created an [issue](https://github.com/eclipse-theia/theia-blueprint/issues/172)
  - Rob will look into moving older Blueprint installers to the archive storage. Longer term a solution in CI would work best

# Agenda, 2021-10-26
- Vince has been awarded the "Top Committer" title at this year's Eclipse Foundation Community Awards. Congrats Vince! 
  - `"This award is to recognize the Eclipse committer who best exemplifies community support - through code contributions, fixing bugs, forum and mailing list posts, conference presentations, blogs and other areas."`. [source](https://www.eclipse.org/org/foundation/eclipseawards/)
- [Federico] discussion about this issue: https://github.com/eclipse-theia/theia/issues/6580
  - Thomas provides this link: https://martinfowler.com/eaaDev/PresentationModel.html

# Agenda, 2021-10-19
- [Jonas]: Please urgently update the [road map](https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap). We will likely have some new visitors next week due to EclipseCon, should be in a good state by then. Please add new items, close or move items from the last milestone

# Agenda, 2021-10-12
- [Colin] Merging - 
  1. accidents with (not) squashing (mea culpa). Should we only allow the squash button?
  1. Who merges, and when? With PR's from committers, author is usually left to merge. With PR's from non-committers, reviewing committer has to merge. With PR's from non-committers from organizations with committers, should they be responsible (in the ideal case) for merging after approval?
- [Jonas] Hackathon, who be willing to be a mentor
- [Jonas] Public test suite for adopter

# Agenda, 2021-10-05
- [Thomas] 18 (of 38) replies from committers re: secret leaks. 
- [Mark] Localization is finished and waiting for reviewers. See the Epic at [#10188](https://github.com/eclipse-theia/theia/issues/10188) for more information.
- last week to [submit presentation proposals](https://docs.google.com/forms/d/e/1FAIpQLSeGtLyd3ZYflIdo7n6sfCSpp65m6Ya9l9hhbeGqLvUakOUUBA/viewform) for TheiaCon. Please consider a flash talk: 5 minutes to share something useful is a very good payoff/effort ratio.
- CI mostly back on track - still an issue with some of the TypeDoc generation
- [Artem] npm packages naming https://www.npmjs.com/package/@theia/plugin-ext

# Agenda, 2021-09-28
- [Marc] Following the [Travis CI potential secrets leak](https://www.eclipse.org/lists/cross-project-issues-dev/msg18647.html), we have deleted all existing publish token from our npm account. A new token was generated and set on the main Theia repo (eclipse-theia/theia). Please let me know if other, among our repos, also need this token. 
- [Thomas] We've asked committers to either rotate tokens giving access to Theia that may have been leaked on Travis or to confirm they did not store such tokens on Travis. So far, we have 7 responses: what to do with other committers?
- [Marc] We are [still working](https://github.com/eclipse-theia/theia/pull/10177) on fixing npm publish of `next` versions of @theia packages in the main repo, after rotating the npm token and the improvements to the build system. 
- add your item

# Agenda, 2021-09-21
- [Marc] We are ramping-down our efforts maintaining the [theia-ide/theia-apps](https://github.com/theia-ide/theia-apps) repo, which pre-dates Theia joining the Eclipse Foundation. Instead we want to concentrate supporting the best, most polished example app based on Theia: [Theia Blueprint](https://github.com/eclipse-theia/theia-blueprint)! See this related community forum [post](https://community.theia-ide.org/t/ramp-down-of-theia-ide-theia-apps-stop-publishing-to-docker-hub/1963) for more info.

# Agenda, 2021-09-14
- [Mark] - I'd like to talk about our approach to localizing Theia. See [this issue comment](https://github.com/eclipse-theia/theia/issues/9708#issuecomment-919172671) on my currently planned approach.
- New(ish) PR CI check: "3PP License Check". Uses Eclipse Foundation `dash-licenses`. [PR](https://github.com/eclipse-theia/theia/pull/9953/commits)
- Marc and Thomas recently recorded episode 4 of `Cloud Chat` with Jesse Williams. The episode should be available soon. It was the second episode with Theia as the subject - the previous one had Rob as guest: [watch on the EF YouTube channel](https://youtu.be/b0W0eSK-cxw)
- TheiaCon: The Call For Papers is now open for this event happening in mid-November. Please submit your proposals at https://forms.gle/9jtMmv8ruHKdREYs7. Please also retweet and share this tweet to raise awareness, https://twitter.com/theia_ide/status/1437729831819616258. More information will be coming online about the event soon.
- Call Agenda and Notes: We discussed posting reminders of this Dev Call weekly at https://community.theia-ide.org/, linking to the wiki and soliciting more topics. We can also briefly summarize what happened at the last call.
- Forum Categories: Also for https://community.theia-ide.org/, we discussed creating categories to make posts more discoverable. Brian will make a proposal to discuss and decide upon later.

# Agenda, 2021-09-07
- First example of vscode built-ins provided by one extension pack. See these examples: [Blueprint repo](https://github.com/eclipse-theia/theia-blueprint/blob/master/applications/electron/package.json#L120) and [theia-website](https://github.com/eclipse-theia/theia-website/blob/master/src/docs/composing_applications.md#consuming-vs-code-extensions).

# Agenda, 2021-08-31

- [Colin] - I'd like to discuss thoughts about our current `WidgetManager` implementation and our relationship to Monaco's internals. Some details [here](https://github.com/eclipse-theia/theia/pull/9754#issuecomment-882134436).
- Paul: Patch release scheduled, any fix you want in?\
  We want the patch release to include the following patches:
  - https://github.com/eclipse-theia/theia/pull/9995
  - https://github.com/eclipse-theia/theia/pull/9979
- Our project's `progress review` has [successfully completed](https://gitlab.eclipse.org/eclipsefdn/emo-team/emo/-/issues/64#note_151407)! We are good for 1 year. 

# Agenda, 2021-08-24

- [Jonas]: Which extension mechanism do we propagate for new adopters? see https://github.com/eclipse-theia/theia-website/pull/186
- [Jonas]: CLI application / API for clangd context switching, contribute to cpp-extensions repo?
- Paul: Anything to merge before the release on Thursday? ECMAScript version update: https://github.com/eclipse-theia/theia/pull/9436
- Adding 3PP FOSS license check (dash-licenses) to our CI. [PR](https://github.com/eclipse-theia/theia/pull/9953)


# Agenda, 2021-08-17
No agenda items:

Notes:
- Jonas & Marc absent
- Paul Maréchal is going to move some code related to building theia-electron to the theia-cli package and asked whether there where any objections. None were raised.

# Agenda, 2021-08-10
- [Marc] "git commit messages" - should we aim to improve them? Is it enough to have the ability to map a commit to its PR/issue? Is the ability to access this information offline important to anyone? e.g. without having to use GitHub
- Paul: Node/Electron upgrades: how to proceed now and forward.
- Jonas: Start-up Performance: https://github.com/eclipse-theia/theia/issues/9869
- Jonas: Any more feedback about ES 6 upgrade: Transpiling to ES6 https://github.com/eclipse-theia/theia/pull/9436
- Add your item...

# Agenda, 2021-08-03
- Created a project vulnerability reporting policy, based on the Eclipse Foundation's. [PR](https://github.com/eclipse-theia/theia/pull/9804). TL;DR: we should now allow vulnerabilities to be reported publicly, e.g. through GH issues or discussions. The issue and PR templates have been updated to reflect that. 
- Should we rebuild releases on doc changes? What are the criteria?
- [Jonas] We are investigating the plugin initialization process for performance improvements
- [Jonas] We will revisit the developer documentation

# Agenda, 2021-07-27
- [Jonas]: Number of breaking changes, documentation. Seems an issue for adopters.
Suggestions:
  * Migration guide for all adopters
  * Chain of adopters / early adopters
  * Blueprint nightly against latest
  * Yeoman nightly against latest
  * Define responsible people to watch these test builds
  * More integration tests
Documentation needed flag / Migration guide necessary flag during review

- [Thomas]: Supported platforms (OS version, Processor, etc.): do we have a policy?
- Release **1.16.0** scheduled for Thursday, the 29th of July.

# Agenda, 2021-07-13
- [Jonas]: [Performance measurement](https://github.com/eclipse-theia/theia/issues/9722)
- [Jonas]: Theia blueprint Beta is released! https://twitter.com/theia_ide/status/1414926643748081667
- [Thomas]: Transpiling to ES6 https://github.com/eclipse-theia/theia/pull/9436

# Agenda, 2021-07-06
- [Jonas]: New Twitter guidelines: https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Twitter-strategy


# Agenda, 2021-06-29
- Release tomorrow, June 30th
- [Jonas]: End of Q2/2021 is in one week, please update Roadmap now: (https://github.com/eclipse-theia/theia/wiki/Eclipse-Theia-Roadmap). **I will move items by default**
- [Jonas]: New Gallery on Theia website, please add products to it! https://theia-ide.org/
[Jonas]: Online "try now" version?
- [Marc] [Progress review](https://gitlab.eclipse.org/eclipsefdn/emo-team/emo/-/issues/64) has started. I am the project's representative. We are piloting a new way of doing these reviews, driven by EMO. This is the chance to demonstrate we've been following the rules (generally) and to make small improvements to our process, wherever necessary. 
  - vulnerability management - need to add SECURITY.md in repo root and to state the project's policy (within the bounds of the EF policy). e.g. report new vulnerabilities to the EF security team rather than opening a GH issue. 
 - [Thomas] Monaco update: what about the IP side?

# Agenda, 2021-06-22
- [Marc] OOO for family emergency. Please go ahead with meeting if needed.
- [Jonas]: End of Q2/2021 is in one week, please update Roadmap now: (https://github.com/eclipse-theia/theia/wiki/Roadmap)
- [Jonas]: Online "try now" version?
- [Jonas]: who has access to the Theia Twitter handle?

# Agenda, 2021-06-15
- [Thomas Mäder] Monaco update (https://github.com/eclipse-theia/theia/pull/9154) are we ready to merge?
  - Outcome: we try to resolve conversations and retest until the end of the week.
- [Thomas Mäder] Pull request are piling up again: let's produce less and review more!
- Release: which date should we schedule the next release?
- [Jonas Helming] Where to host example applications/distributions/products (e.g. CDT like)
- [Jonas Helming] Merge community day slot with ECDT

# Agenda, 2021-06-08
- Have warnings by default when known unsecure settings are used? https://github.com/eclipse-theia/theia/pull/9563
  -  See this interesting [blog post](https://blog.mattbierner.com/vscode-webview-web-learnings/) by the author of vscode webviews. 
- i18n support: Mark Sujew (Typefox) has created a PR for that. We need reviews and feedbacks. There are still some open questions. https://github.com/eclipse-theia/theia/pull/9538
- Community day slot at ECE2021: 16:30 - 17:30 CET OK?
- Please update roadmap for Q2 and Q3 (https://github.com/eclipse-theia/theia/wiki/Roadmap)

# Agenda, 2021-06-01
- [Thomas Mäder] Monaco update (https://github.com/eclipse-theia/theia/pull/9154): how to proceed?
  - We should merge the PR without my refactoring and open a separate PR for the refactor (in order to not have to re-test everything)
- [Thomas Mäder] Logging in Theia: are we happy? What's missing?
  - Opened an epic: https://github.com/eclipse-theia/theia/issues/9545
- [Jonas Helming] Community day session
- [Jonas Helming] Start-up performance measuring
- [Jonas Helming] Blueprint Beta and planning
- [Jonas Helming] Please start to update roadmap (update Q2 and add to Q3) https://github.com/eclipse-theia/theia/wiki/Roadmap

# Agenda, 2021-05-25
- Theia May release: ETA May 27th
- Do we want to propose a session at Community day EclipseCon2021 (https://docs.google.com/spreadsheets/d/1xa59lrQ7AufpXNXpLZ4Mm5oUy_LY8tJu7igqieAZBHA/edit?usp=sharing)

# Minutes, 2021-05-18
- Are involved companies willing to discuss security considerations for online hosting? (Rob)
  - Private channel created on slack. Artem and Marc have asked to join right away. Committers that want to join can ping Rob
    - Rob will check with Wayne that's fine
  - Potential Eclipse Theia security flaws should be reported as per the [EF policy](https://www.eclipse.org/security/)
  - We ought to have a simple example of Blueprint, securely deployed in "cloud configuration", using the browser version of the app. Maybe we can start by documenting how to do this, or commonly faced challenges at least
- Paul: Refactor/simplify child process infrastructure for terminals and tasks?
  - RH ok so long as they have time to adapt
  - Arm has a use-case where they'd like the terminal to be excluded from the browser version of a Theia app. 
    - Paul will keep this in mind. He thinks his refactor will make it easier to do so, but extra work will be required

# Agenda, 2021-05-11
- Squashed commit policy during reviews - maybe allow GitHub to automatically squash? (Colin)
- Preferences UI refactor advocacy. (Colin)
- Please check and test the ES6 update https://github.com/eclipse-theia/theia/pull/9317 (Jonas)
- Please provide feedback about the suggested website improvements: https://github.com/eclipse-theia/theia-website/issues

# Minutes, 2021-05-04
- [Monaco update] Dan is making good progress in his [PR](https://github.com/eclipse-theia/theia/pull/9154), in collaboration with a few committers. RH is going to assist further (Thomas). 
  - This is a strategic contribution - this Monaco update needs to be done periodically or it will lock us to supporting an older version of LSP, among other things.
  - The IP aspect needs to be kept in mind. Wayne has given a suggested way forward. Dan is starting to look into opening the required CQ(s), with Amiram's help (need to be a committer).
  - __We are looking for reviewers, to take ownership of a subset of the tests that will need to be run, to validate the PR.__. For now you can write your name besides an item, by editing the PR's description. If you do not have write-access, please post a message on the PR and a committer will edit for you.

# Minutes, 2021-04-27
- [Igor @vinokurig] Secret API (plugins API) https://github.com/eclipse-theia/theia/issues/9348 problem in encrypting data.
- [Artem] please, add your topics to the agenda in advance. It would allow people to decide if they need to join before the call begins.

# Minutes, 2021-04-20
- [Brian] cloud dev tools call next week, seeking someone to talk about Theia, for ~5 mins (other EF projects will be covered as well). Maximilian will talk about blueprint, so that part is covered. This call is for the wide community, and open to public. This is an opportunity to raise awareness. also get people involved, give a quick project update, mention latest opportunities for collaboration/contributions. 
  - Marc volunteers, unless someone want to do it. 
- Misc blueprint updates:
  - Ericson working on a few things: 
    - browser version of blueprint, suitable for easy integration e.g. in Docker images
    - will propose new set of bundled extensions, taking advantage of vscode extension packs to make it easy to install several related extensions, at runtime. We can create such packs if they don't already exist or are not suitable for open-vsx. e.g. for Java extensions currently bundled with Blueprint. 
    - In Blueprint Theia extension, add example, how to programmatically contribute links in the `Help` menu.  e.g. link to documentation site, where to report issues. 
    - create/use a Blueprint-specific _global configuration folder_ (i.e. in user's home) instead of default `.theia`. This should prevent configuration clashes between several Theia-based apps, all using the same global folder. 
  - Brian reports there are bugs on Mac version, see #71,#62, #70 
- [Theia website] The "Try in Gitpod" or such link takes one to the Gitpod annoucement, that they're switching away from Theia. Not ideal from a marketing PoV. The web site will soon be featured in (I think) an EF article or blog, which will likely drive traffic, and users to click-around on the site. 
  - Brian to talk with Gitpod to see if possible, to remove announcement when clicked from our site. 
  - Add a link to a Red Hat service that uses Theia

# Minutes, 2021-04-13
- Blueprint blog post: [Eclipse Theia Blueprint Now Available for Download](https://blogs.eclipse.org/post/brian-king/eclipse-theia-blueprint-now-available-download)
- [Artem] [Roadmap items](https://github.com/eclipse-theia/theia/wiki/Roadmap) from Red Hat side

# Minutes, 2021-04-06
- Suggestion which came up in ECDTools working group: Extend roadmap with "Help wanted" epics
- The foundation no longer mandates sign-offs on commits. Do we want to also drop the requirement for the project? 
- Website?

# Minutes, 2021-03-30
- Meeting is back to usual local time for everyone
- discuss our [quarterly roadmap](https://github.com/eclipse-theia/theia/wiki/Roadmap) wiki page. See also [short-term roadmap proposal](https://community.theia-ide.org/t/short-term-roadmap/1570)
- [Ken] [Blog post](https://blogs.eclipse.org/post/brian-king/memory-inspector-debugger-theia) and [PR](https://github.com/eclipse-theia/theia-cpp-extensions/pull/119) for Memory Inspector are live. Take a look if you're interested!
- Upgrade to ES6, any opinions?
  - We will likely need to update `inversify` and `phosphorjs`: https://github.com/eclipse-theia/theia/issues/5902.
- add your item

# Minutes, 2021-03-30
- [Rob] We spoke about potential support for [remote containers](https://code.visualstudio.com/docs/remote/containers) which are used as the  underlying technology for the upcoming [GitHub Codespaces](https://github.com/features/codespaces)

# Minutes, 2021-03-23
- This week the meeting will be 1h later in North America, since we switched to daylight saving time earlier than Europe. Back to normal local meeting time (2 PM UTC) for everyone next week.
- Jonas created the first draft of our [quarterly roadmap](https://github.com/eclipse-theia/theia/wiki/Roadmap) wiki page. See also [short-term roadmap proposal](https://community.theia-ide.org/t/short-term-roadmap/1570)
  - will discuss in next week's dev-meeting
- Release this week: planned for Thursday March 25th
- Paul: Merging https://github.com/eclipse-theia/theia/pull/9124 ?

# minutes, 2021-03-16
- This week and next the meeting will be 1h later in North America, since we switched to daylight saving time last weekend. Europe to follow in a couple of weeks, and then we all go back to normal local meeting time.
- [Jonas Helming]: Convert answered questions from bugs to discussions?
- [Jonas Helming]: Online Hackathon for contributors? => see issue https://github.com/eclipse-theia/theia/issues/9219
- [Valerii Svydenko] We're considering including this C# extension: https://open-vsx.org/extension/muhammad-sammy/csharp. Does anyone have experience with the extension? 
# Minutes, 2021-03-09
- [Jonas Helming] Proposal for a pragmatic roadmap process:
* Part 1 - Issues: We create a milestone in GitHub for every release. Developers should assign tickets to the current milestone if they intend to work on it during this period. It is OK to move things or not to complete, but developers should reflect the latest state in the tickets. Additionally, we could create a milestone "next" for the important stuff. This way we communicate with the community what the committers plan to work on and also what we find important to do.
* Part 2 - Wiki Page: A wiki page to which all parties can contribute their high-level goals, e.g. per quarter. Does not have to be detailed, but just bullets. Topics can be one-time things such as "Improve embedded support via memory view", but also recurring such as "Improve stability" or "Improve VS Code API coverage". The goals should be discussed in the dev meeting once per quarter. The discussion should also collect suggestions on how to drive the project forward. Goals could be potentially mapped to issue labels, so we could add links to filtered searches.


- [Thomas Mäder] We still have tags like "Java" in github issues. But we don't ship those extensions anymore. Should we remove them? I guess any old issues related to the old "languages" packages should be closed, as well, right? => yes
  - Consensus on language extension-related bugs was that we should just close those. I assume that would include removing the related issue labels
  - Also discussed closing old feature requests. If we believe that they'll never get implemented, just close them as "won't fix". Issue creators will get a notification from GitHub and can reopen if appropriate.

- [Akos Kitta]: Remark on :point_up_2: _just close them as "won't fix". Issue creators will get a notification from GitHub and can reopen if appropriate._
  - OPs cannot reopen the issues if it was closed by owners/contributors. This is a very common mistake and worsens the contributor experience.


# Minutes, 2021-03-02
- [sticky][Marc] I'm looking for volunteers among the committers willing to occasionally help with security vulnerability report handling in the project, as per the [related EF policy](https://www.eclipse.org/security/policy.php).
  - Volunteers: 
    - Colin Grant (Ericsson)
    - ???
- Looking for a committer to help perform the project's [release review](https://wiki.eclipse.org/Development_Resources/HOWTO/Release_Reviews). See:  [issue #9120](https://github.com/eclipse-theia/theia/issues/9120). Technically the Foundation could ask us to stop performing releases until this is done.
- Paul: core change to re-export some packages instead of relying on implicit dependencies.
  - https://github.com/eclipse-theia/theia/pull/9124
- [EF] theia-website [CQ](http://dev.eclipse.org/ipzilla/show_bug.cgi?id=22942) resolved
- [CQ](http://dev.eclipse.org/ipzilla/show_bug.cgi?id=22482) opened for dry-run of using [dash-licenses](https://github.com/eclipse/dash-licenses) to validate dependencies licenses has been resolved. So as of a few months ago, our `npm` runtime dependencies look good. Next step: integrate the tool our CI and let it guide us to register CQs for dependencies it finds suspicious.
- Project Roadmap: none official ATM, though some ongoing activities are implicitly known to us. Desirable to have one though. Jonas suggests a pragmatic approach, where we create the roadmap as part of our daily process. 
  - labels for each release
  - committers mark items they intend to work-on on every release
  - ... (please complete)
- Others small things all committers can start to do more-of is to help with triage of incoming issues and PRs. It helps and is a good way to gain knowledge in the project. Grooming the issues backlog is also a good way to help, e.g. re-testing older issues and closing if no longer applicable or valid.
- random thought: would it be possible to add an aspect of [gamification](https://en.wikipedia.org/wiki/Gamification) to the project's contributions? e.g. have "achievements" that are aligned with the project's needs? "most active committer in area <x>", "most active committer on the forums", "committer with most Pull Request review comments", ... 
- Brian wants to learn more about the project and will do some 1 on 1 interviews with committers. Those who want can reach-out: brian.king@eclipse-foundation.org

# Minutes, 2021-02-23
- [sticky][Marc] I'm looking for volunteers among the committers willing to occasionally help with security vulnerability report handling in the project, as per the [related EF policy](https://www.eclipse.org/security/policy.php).
  - Brian K. reiterated the importance of promptly registering CVEs for security flaws and that these should be a high priority for the project(s)
  - Volunteers: 
    - Colin Grant (Ericsson)
    - ???
- [Jonas] Is there a blocker, for Theia to adopt ES6? Jonas wants to investigate more closely if we could switch and is curious whether we know of any issues. Related [issue](https://github.com/eclipse-theia/theia/issues/5902)
- Last week's corrupted wiki was apparently a GH bug - making the wiki shorter by moving older entries did not help. It seems back to normal now.
- Release `1.11.0` Thursday 25th
  - Paul looking into automating for the official releases. We do the `next` releases automatically but have no corresponding release commit (which we want for official releases).
- Theia Blueprint:  Looks ready for beta release. 
  - blocker: `theia-website` has updated documentation that is not deployed yet - Netlify account used is a personal one (owner: Jan K.) and the people currently involved do not have access. Jonas to reach-out to Jan to try to get access for the short term. For the longer term, Brian mentioned that the EF uses Netlify, so maybe the Foundation has a Team account that could also be used by projects? Else maybe other infrastructure that could be used instead of it? 
- Monaco update: Dan and Artem and a few others are working on this (PR submitter and reviewers). Right now publishing the result to npm is blocking the process. 
  - [Marc] to send an email to Sharon to see if moving this repo in our EF project makes sense. If so we can do it maybe for next time
  - [Marc] For now I'll add an npm publish token so it can be used in GH Action to publish. from the current `theia-ide` GH org. _[Done]: name `NPM_TOKEN`_

# Minutes, 2021-02-16
- [sticky][Marc] I'm looking for volunteers among the committers willing to occasionally help with security vulnerability report handling in the project, as per the [related EF policy](https://www.eclipse.org/security/policy.php).
- Issue with this wiki: most of the time the rendering is broken, containing HTML. This seems intermittent, sometimes fixing itself with a reload. I have created an archive page, for the entries 2018-2020, but the reduced page size did not seem to help, so for now I keep the older entries here too. 
- [Jonas] The project has a big backlog of reported issues, many of the older ones are no longer relevant, in whole or in parts. What to do with these? Some ideas:
  - add a dev-meeting sticky to remind us, use a bot to auto-close the issues after a certain time (differing opinions about how much this helps) 
  - something that could be tackled gradually if many committers are willing to help a bit
    - Eric and Jonas are willing to commit time for this. Others? 
      - Issue: https://github.com/eclipse-theia/theia/issues/9076 
- [Jonas] Feature suggestion, like activities in Eclipse: [Provide API to filter unwanted contributions from frontend extensions](https://github.com/eclipse-theia/theia/issues/9069)
  - reminds of an old issue about being able to compose Theia applications in a more granular way,e.g. excluding some extensions that are required by default, for vscode extensions support.
- Q: how to publish theia-generator-extension? We've been using [np](https://www.npmjs.com/package/np) which does almost everything for you. All that's required extra is a publish token. 

# Minutes, 2021-02-09 
- [Colin|Ken] Demo: cpp-debug memory view improvements
- [Rob] Is there an example for writing a `frontend` `theiaPlugin` that works in the browser? My tests have shown this doesn't seem supported.
- Move of 3 theia-ide repos, to the Eclipse Theia project (theia-website, generator-theia-extension and vscode-builtin-extensions)
  - The 3 repos have been moved under the `eclipse-theia` GH org. A couple are pending deeper IP analysis and may require more action on our part.

# Minutes, 2021-02-02
- [Marc] is bluejeans not working for others too? "Sorry no meetings out here" - [Colin: me too]
  - [issue](https://github.com/eclipse-theia/theia/issues/9019)
  - most likely, the meeting owner has deleted the meeting from their Blue Jeans account
  - AI for Artem - look at it and update the link
    - thanks Artem!
- [sticky][Marc] I'm looking for volunteers among the committers willing to occasionally help with security vulnerability report handling in the project, as per the [related EF policy](https://www.eclipse.org/security/policy.php).
- [Colin+Ken] We've done some internal work on upgrading the theia-cpp-extensions memory view UI and would like to gauge interest in upstreaming our changes.
  - demo next week, after other dev-meeting items are done.
- [ci] Recent issue with vscode-builtins addressed by going with a slightly more recent version. Will try to re-publish v1.44.2 under the identity of `open-vsx`.
- [Reviews] Paul is wondering what the others think about asking for more doc during reviews, to help understand the content
  - good idea when a reasonable person would not easily understand something
  - even more important for implicit dependencies, where one just "needs to know"

# Minutes, 2021-01-26
- [sticky][Marc] I'm looking for volunteers among the committers willing to occasionally help with security vulnerability report handling in the project, as per the [related EF policy](https://www.eclipse.org/security/policy.php).
  - so far no volunteer
- Move of 3 repos to the EF project: one last re-licensing hurdle with relatively minor Red Hat contributions from 2 of the repos. Trying to push through - considering removing the contributions - they could in theory be re-submitted under the new license.
  - Florent to try to unblock
- [Maximilian] Status of Theia Installer
  - see documentation PR: https://github.com/theia-ide/theia-website/pull/133
  - see example/blueprint PR: https://github.com/eclipse-theia/theia-example/pull/24
- [Maximilian] Proposed rename of theia-example repo to theia-blueprint
  - see issue: https://github.com/eclipse-theia/theia-example/issues/25
- **v1.10.0** release Thursday
- [Rob] Announced they will be contributing a new extension, that will permit to run a debug adapter in the browser context. The plan is to provide a mock debug adapter that can be used to test the new feature. 
  - We can discuss the details in an upcoming PR

# Minutes, 2021-01-19
- [Marc] There was a mistake in the agenda date's: Jan 20th instead of 19th. We've never done this meeting on any other day, so I think most probably ignored the date and joined anyway. But some may have missed the meeting, thinking it was happening the next day. Sorry about that. Maximilian did not join because of this and I hope can join next week instead.
- [Thomas Mäder] File watcher bug: https://github.com/Axosoft/nsfw/issues/60 let's fix it if we can.
  - interesting problem. Paul M has worked on `nsfw` some and may contribute the discussion and help test an eventual PR
- PR Ready to review: [Support CustomEditor API](https://github.com/eclipse-theia/theia/pull/8910) (see [issue](https://github.com/eclipse-theia/theia/issues/6636))
  - quite a big PR, but will help with vscode extensions compatibility, to everyone's benefit.
- [PR] [Always set exact version when publishing](https://github.com/eclipse-theia/theia/pull/8880)
  - changes a bit the way `latest` version are published. If you have a product based on latest, you may want to have a look and test.
  - Please post on the PR if you'd like more time to test - else we'll aim to merge it tomorrow
- Move of 3 theia-ide repos, to the Eclipse Theia project 
  - `generator-theia-extension` has moved, while the IP assessment continues in parallel. see: https://github.com/eclipse-theia/generator-theia-extension
- [Marc] I'm looking for volunteers among the committers willing to occasionally help with security vulnerability report handling in the project, as per the [related EF policy](https://www.eclipse.org/security/policy.php).
- Monaco update: a contributor from SAP wants to try to contribute this. There is no easy step-by-step tutorial one can follow, but looking at how this was previously done can be a good guide. 
  - Last year Roman Nikitenko [took care of it](https://github.com/eclipse-theia/theia/pull/7149), and can share knowledge and I hope review in-depth
    - Doing timely Monaco update is vital so that Eclipse Theia can keep-up with vscode. An older Monaco prevents us from supporting newer LSP versions and newer vscode extension's API. 
    - It seems knowing how to do/test this ought to be something spread over several committers, to avoid depending too much on a single person and the bottleneck-effect this can have. 
  - we can discuss on [issue #8969](https://github.com/eclipse-theia/theia/issues/8969)

# Minutes, 2021-01-12
- Move of 3 theia-ide repos, to the Eclipse Theia project (theia-website, generator-theia-extension and vscode-builtin-extensions)
  - Re-licensing almost finished. I think we can go ahead and submit the repos for IP checks
- [Marc] still lagging behind handling open-source "pings" - sorry about that (lots of internal things to do). If urgent, please ping again or email

# Minutes, 2020-12-15
- Should we release 1.9.0 on 2020-12-15? This will leave more time in the week for post-release support.
  - Most Ericsson employees will be on vacation at the end of the week.

# Minutes, 2020-12-08
- Should the plugin host process be extensible via DI? See https://github.com/eclipse-theia/theia/issues/5761
- Will do a patch release around 2pm EST with a fix for https://bugs.eclipse.org/bugs/show_bug.cgi?id=568018.

# Minutes, 2020-12-01
- Brian K: performance issues have been talked about. Not much details are remembered offhand.
   - Brian to open issues. tag issues w "performance" 

# Minutes, 2020-11-23
- CI: replace **travis** with **github actions**: https://github.com/eclipse-theia/theia/issues/8772
  - for the moment the goal would be to bring back at least the build & test (publishing step can be added later).
  - we likely will need to bring back CI before merging any new changes, especially since we are close to the release (potentially have a release sooner).

# Minutes, 2020-11-17
- Florent: NodeJS 12 LTS, NodeJS 14 LTS https://nodejs.org/en/about/releases/
   - NodeJS 14 LTS starting 2020-10-27, NodeJS 12 LTS maintenance starting 2020-11-30
   - But Theia is forbidding nodejs 14 https://github.com/eclipse-theia/theia/blob/master/package.json#L7
      - because of Electron? what is vscode using ATM? 
      - important keep compatible with node 14. Careful to keep compatibility w 12 as long as vscode uses it.

# Minutes, 2020-11-10
- [Maximilian Koegel](https://github.com/koegel) is proposing, on behalf of ST Microelectronics, to continue the work on our Theia example application installers for various platforms. See [issue](https://github.com/eclipse-theia/theia/issues/8707). He agreed to come talk about this initiative with us
  - [marc] thanks Maximilian for coming to our dev-meeting and talking with us about our example packaged application. Here are some notes I have taken. I think we have more questions than answers, but I may just have missed some of the later category. Anyone feel free to add or correct:
  - work planned to happen over the next 3 months. However ST is also putting efforts on their own product, so limited time to spend. 
  - a few key aspects: testing, marketing efforts (with help from Brian King of the EF), update feature (for end-user to be able to update their Theia app)
  - Marketing: Good enough to self-host? What do we say this is for? Desktop IDE good enough to locally work on Eclipse Theia? (self dog-fooding as step zero - partially achieved through use of Gitpod by many committers for Theia-related work)
  - How to position vs Eclipse classic, Che?
  - Position: ATM this is a bare-bone example Theia application for the Desktop, available in the form of various OS-specific packages.
  - Agree on which group of people; looking at Theia as platform, want to explore it ASAP, get an installer
  - Position it from Theia perspective. what did not have before? what now?
  - danger: to over-promise. Need to be careful about claiming to be vscode competitor
  - purpose: run it as replacement of vscode or to see what Theia is capable to do as platform?
  - misc:
    - For it to be useful OOTB we will need to add a set of so-called [vscode built-in extensions](https://github.com/eclipse-theia/theia/blob/master/package.json#L85-L154), that provide the grammars used to color-highlight the source code in various languages and much more. For some languages like `JS/TS`, LSP support is provided by a build-in ext.
    - The main challenge was in figuring-out the various packagings and in some cases their signing, and now that it's nicely done, we can enhance the example application easily. 
    - considerations: 
      - make available a browser version of the example app too, e.g. for easy inclusion in `docker` images.
      - name this example application. Something that flows better than "packaged and signed example Theia application" :) 
- Re-licensing of 3 `theia-ide` repos, for move to the Eclipse Theia project, is progressing well (`theia-website`, `generator-theia-extension` and `vscode-builtin-extensions`)
  - Re-licensing for [generator-theia-extension](https://github.com/theia-ide/generator-theia-extension) is [complete](https://github.com/theia-ide/generator-theia-extension/wiki/Re-licensing-theia-ide-generator-theia-extension)!
  - Re-licensing for [vscode-builtin-extensions](https://github.com/theia-ide/vscode-builtin-extensions) is [complete](https://github.com/theia-ide/vscode-builtin-extensions/wiki/Re-licensing-theia-ide-vscode-builtin-extensions)!

# Minutes, 2020-11-03
- Florent: adding again my topic as it was overriden: https://blog.travis-ci.com/2020-11-02-travis-ci-new-billing (macos builds )
  - [Marc] If I read this correctly, as an open-source project/org, we'll get 1000 ~monthly~ free minutes
of Travis CI. We can beg for more, and maybe have it granted on a case-by-case basis. 
    - Florent seems to also interpret that this new way for Travis to monetize its service may apply to more than Mac, and affect us generally. No one else expressed an opinion.
    - Potential ways forward: 
       - Check with Travis if they may be willing to keep us-on for free - may need 2 requests, one for `theia-ide` and one for `eclipse-theia` GH orgs. 
       - Use GitHub actions instead
       - use some other CI service
       - no one volunteered to investigate this further. By default Marc can keep an eye out, but limited BW ATM.
- Paul: Proposal to deprecate mini-browser, reason: https://bugs.eclipse.org/bugs/show_bug.cgi?id=568018
  - Cannot simply remove it, need to re-implement it securely. See https://github.com/eclipse-theia/theia/issues/6562
- [CI] main repo flaky lately - keep an eye out. Looks like a race condition


# Minutes, 2020-10-27
- Will switch meeting time starting next week, to `3 PM UTC`, following time change in Europe, then in America soon after. Forgot this week, so the meeting will appear 1h later than usual in America.

# Minutes, 2020-10-20
 - This week's meeting might conflict with interesting EclipseCon 2020 presentation or even presentations from project committers. I propose that we hold a meeting if there are further items on the agenda, and skip if not.
 - [Rob] Completed desktop installers: https://download.eclipse.org/theia/
   - From here Arm will take a backseat and I believe Brian King is keen to take this to the next level (branding, plugins, etc.)
   - Do we want to link to the downloads or repo from the main GitHub repo or the Theia website?
     - sure, sounds like a good idea

# Minutes, 2020-10-13
 - Congrats and welcome to the newly elected project committers: Anas, Colin and Ken!
 - Re-licensing of 3 `theia-ide` repos progressing well (`theia-website`, `generator-theia-extension` and `vscode-builtin-extensions`). Thanks Jonas Helming for helping with this. All involved companies have been very responsive and individual contributors have all given permission.

# Minutes, 2020-10-06
 - [Marc] started the work on the move of 3 `theia-ide` repos to the foundation: theia-website, vscode-builtin-extensions and generator-theia-extension. Created a wiki entry for each to track progress. Next step: gather permission to re-license.
 - It's the last day to vote for the newest 3 candidates for project committership.
   - Sorry - I was mistaken - the election has already successfully concluded at midnight last night. Welcome to our 3 new committers: Anas, Colin and Ken! 

# Minutes, 2020-09-29
- [Marc] I will soon be nominating three candidates for project committership. Among them are Colin Grant and Kenneth Marut. They are to thank, along with colleague Nicholas Stenbeck, for our new, much improved Preferences widget: [PR](https://github.com/eclipse-theia/theia/pull/7105). They will join us and introduce themselves
  - The third candidate, Muhammad Anas Shahid was also able to join the meeting and introduce himself
- Paul: Feedback about breaking API for the NSFW watcher server: https://github.com/eclipse-theia/theia/pull/8546
  - Optimization of watchers will be interesting for Cloud use-cases, where many Theia workspaces run on a given server, and must share a max of ~500k inotify
- Artem: GitHub milestones for Theia issues
  - proposition: committers can manually select a milestone for the issues they work-on, signalling the plan to have that item in, for that release.
  - [AI] Artem to create a list of the milestones for several upcoming releases
    - done - https://github.com/eclipse-theia/theia/milestones?state=open
- Igor: Comments plugin API PR: https://github.com/eclipse-theia/theia/pull/8539

# Minutes, 2020-09-22
- Theia release this week- 1.6.0, scheduled on Thursday afternoon, Montreal time
- Question about project dependency `phosphorjs` and way forward, since it's [no longer an active project](https://github.com/phosphorjs/phosphor). 
  - No one yet working on this AFAIK. See this issue: https://github.com/eclipse-theia/theia/issues/6501
- [SAP] Amiram announced that they are adding resources, to contribute to the project
  - looking forward to increased contributions/participation!

# Minutes, 2020-09-15
- Anton: I'm offline this week. Please review each other PRs and merge them.
- [Marc] I am at an appointment that should have given me time to be back for the dev-meeting, but it's dragging-on. If I'm not back in time, can a committer lead the meeting and update the minutes? Thanks!
- add your item

# Minutes, 2020-09-08
- I've proposed that support multiple plugin hosts better: https://community.theia-ide.org/t/handling-multiple-remote-plugin-hosts/1023
  I would like to hear opinions from the community on this topic.
  - concern: how to test at Theia level to make sure mechanism used only in Che ATM remains working. e.g. not broken by PR?
- Intention to move a few of our `theia-ide` repos to the Eclipse Foundation: `theia-website`, `generator-theia-extension` and `vscode-builtin-extensions`. There might be some IP complications. ETA: end of year. First step: touch base with Foundation.
  - AFAIK there is no expectation to move the [website's](https://theia-ide.org/) content to the Eclipse web site as part of this, though that could be potentially done later if desired.
  - no objection about going forward with this

# Minutes, 2020-09-01
- [Artem] github milestones ? https://github.com/eclipse-theia/theia/milestones
    - would help to know what is going into a release from github directly (not looking at changelog.md)
    - could automate set of milestone when a PR is merged in master branch as well
      - Artem will open an issue where this can be discussed. He is eventually interested to work on this.
      - issue https://github.com/eclipse-theia/theia/issues/8453
- [CI] some GH token, used in project CI jobs, had to be revoked. There might be temporary CI failures until replaced.

# Minutes, 2020-08-25
- [Vince] CQ for **jschardet** was approved by the Eclipse Foundation, release will be as scheduled.
  - https://github.com/eclipse-theia/theia/issues/8389

# Minutes, 2020-08-18
- [Rob - may not be at meeting] Signed Theia installers [available for testing](https://download.eclipse.org/theia/1.2.0/)
- [Vince] potentially delay the release due to updated LGPL **jschardet** dependency (https://github.com/eclipse-theia/theia/issues/8389)
  - Alternatively, we can try to pin the dependency to an earlier version, and [resolve typings](https://github.com/eclipse-theia/theia/pull/8353#issuecomment-672180395). 

# Minutes, 2020-08-11
- Theia 1.5.0 release scheduled for August 27th
- [Marc] We have an [issue](https://github.com/eclipse-theia/theia/issues/8389) that could potentially delay the next release. The only way forward that's totally under our control is to use an earlier version of the library, that has been approved already. Vince will track the CQ's status and if required will attempt to rollback the dependency to an approved version. I hope other committers can assist if needed.
- [Marc] We are a bit late to submit our yearly `IP log` for review. No one has complained yet so I'll do it when back from vacation.
- [Marc] Opened a [CQ](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=22482) for [all dependencies](https://travis-ci.org/github/marcdumais-work/theia/jobs/716983690#L1419-L1450) not automatically green-lighted by [dash-licenses](https://github.com/eclipse/dash-licenses). Once approved, these will all pass, leaving only I hope a few new dependencies to check, here and there. We'll be in a good position to run the tool as part of our CI. [Quick prototype](https://github.com/marcdumais-work/theia/pull/6)

# Minutes, 2020-08-11
- Marc on vacation next 2 weeks. Sven will lead the dev-meeting during that time

# Minutes, 2020-08-04
- Heads-up: it might be a bit slow getting responses to CQs, bugzillas and other Eclipse Foundation services, for the week of August 3rd:  _"Next week, starting Monday Aug 3 and through Friday Aug 7, the Eclipse Foundation offices will be closed to all staff. One webmaster will be monitoring the infra, release engineer availability will be sporadic, and with vacation season in full swing, it is wise to expect delays in obtaining responses to bugs and general queries."_
- Anton: switch to use nightly VS Code built-in extensions in examples
  Marc to take care of it
- Anton: auto building Monaco https://github.com/eclipse-theia/theia/issues/8288
  - https://github.com/eclipse-theia/theia/issues/8288


# Minutes, 2020-07-28
- Theia 1.4 release this Thursday. 
- [Marc] I tried the Eclipse Foundation's [dash-licenses](https://github.com/eclipse/dash-licenses) tool, that's the plan forward to help automate our production dependencies license checks. As it is now, ~35 of our dependencies are detected as "suspicious". This seems due to the tool being more strict than our manual process (in ways that would have been burdensome to apply manually). I've reported my findings [here](https://github.com/eclipse/dash-licenses/issues/19)
  - Prototype CI integration: https://github.com/marcdumais-work/theia/pull/6, gives these dependencies to act upon (open CQ): https://travis-ci.org/github/marcdumais-work/theia/jobs/712284904#L1424-L1456
- Complete support vscode.workspace.fs API [PR](https://github.com/eclipse-theia/theia/pull/7908)
  - Plan to merge after release (huge PR, more prudent to merge early in the cycle)
- [Rob] Installer for a vanilla Theia app: good progress being made. The installers for our 3 platforms now build. Next step: have them signed and deployed (not necessarily in this order). Repo:  
https://github.com/eclipse-theia/theia-example
# Minutes, 2020-07-21
- Anton: I'm off this week.
- Release next week on July 30th
- complete support vscode.workspace.fs API CQ
  - no news from IP Team - Pinged again in CQ.
- Electron: work will continue next month for enhancing how customizable the Electron main process is

# Minutes, 2020-07-14
- [tests] [issue #8151](https://github.com/eclipse-theia/theia/pull/8151)
  - Anton added feature to use tmp folder instead of "official" user-storage (`.theia` in user's home). This should help isolate the test suite, so it's picks-up less unwanted state from dev's local environments.
- [CQ #22318] complete support vscode.workspace.fs API
  - taking a long time to be approved. [Do we need to wait for approval before merging](https://github.com/eclipse-theia/theia/pull/7908#issuecomment-658130297)? 
    - [Marc] I [responded on the PR](https://github.com/eclipse-theia/theia/pull/7908#issuecomment-658269364) and pinged the PMC on the CQ about granting us "parallel IP" so we can merge while they finish the deeper investigation
- installers / packaging of a demo Theia app: obtained access to Eclipse Foundation `agents`, used to sign packages for our 3 main platforms. 

# Minutes, 2020-07-07
- update to Node 12: we'll keep support for node 10 for 1 release

# Minutes, 2020-06-30
- (kittaakos) When do we archive Spectrum? Also, I would like to transfer a discussion to an issue. I could not do it on the GH Web-UI. Can we get permissions?
- (Anton) reviewing https://github.com/eclipse-theia/theia/pull/7908
  - Big PR, lots of code ported from VS Code. Will significantly improve the VS Code extensions compatibility. Will also make it easier to implement checks in the future, like VS Code does - e.g. prevent opening binary files.
  - Needs testing and code review. Anton not too worried about deep testing of functionality (he already did a good pass)
  - The PR removes some optimizations we had before, like sending only a diff to the backend to be saved instead of the whole file. So editing big files with auto-save on could potentially bring new performance issues that were not present before. It could be possible to optimize in another pass, but for now we can try to measure the impact. 
    - Many projects potentially have big files. I remembered that `gdb` does. Here's one that I remembered being ~1 MB - ATM it's closer to half that: https://github.com/bminor/binutils-gdb/blob/master/gdb/breakpoint.c
- (Rob) provided the status for building, signing the Windows/Mac packages: now trying the strategy to do the build on Eclipse Foundation Jenkins. 

# Minutes, 2020-06-23
- (Rob) Fail start if plugins fail? (https://github.com/eclipse-theia/theia/issues/8018)
- (Anton) too many PRs: https://community.theia-ide.org/t/too-many-open-prs-exception/810
  - Call to committers to include reviews as part of their (sprint) planning and slowly ramp-up doing more. Reviews are essential.

# Minutes, 2020-06-16
- (Rob) Update on building installers
- migration to Node.js 12 (https://github.com/eclipse-theia/theia/pull/7962) and Electron 9 (https://github.com/eclipse-theia/theia/pull/7968) : CQs registered, waiting for approval by IP team

# Minutes, 2020-06-09
- (Jan) All Spectrum threads were successfully migrated to https://community.theia-ide.org/ (so if Spectrum shuts down, we won't lose all conversations)
  - Action item: Post a heads-up to the community, and next week update Spectrum links to community.t.o
- (Jan) Can Theia accept automated contributions from bots? (E.g. Renovate, Autofix...)
  - Proof-of-concept: https://github.com/eclipse-theia/theia/pull/7924
  - Bots cannot sign the ECA (requires using a real name, no pseudonym or anonymous contribution)
  - (Florent): we asked Eclipse IP team for quite similar question for Eclipse Che and dependabot for a pom.xml. Response was: Based on this particular scenario, it appears the contribution is a change to a pom file only.  As a result, the project (committer) can use its judgement to determine if it should accept the pull request or not. 
From an intellectual property perspective, the only change is the version of the third party being used.  As a result, the project will need to ensure that lib/version has been vetted/cleared for use.  Otherwise, you may accept the pull request. We will update the Handbook to take this scenario into consideration in an effort to provide guidance to projects for moving forward.
- (Sven) Tauri is a slim alternative to Electron written in Rust. The team did a PoC for Theia [1] and would like to discuss whether we are interested in supporting this effort more. [1] https://github.com/tauri-apps/tauri-theia
- (Anton) migration to Node.js 12 (https://github.com/eclipse-theia/theia/pull/7962) and Electron 9 (https://github.com/eclipse-theia/theia/pull/7968)
- (Anton) bundling the server code with nbin (https://github.com/eclipse-theia/theia/issues/4541#issuecomment-638650847)
- (Rob) Installer signing keys - cost and entity
- vscode builtins: now solid revisions automatically published on open-vsx!
- add your item

# Minutes, 2020-06-02
- no meeting held: items moved to next meeting.

# Minutes, 2020-05-26
- (Anton) let's migrate to https://community.theia-ide.org/
- (Rob) CI builds and desktop installer
- Release this week on Thursday
- Builtin extensions: now `preview/next` version published automatically nightly: https://github.com/theia-ide/vscode-builtin-extensions/runs/709417835?check_suite_focus=true
  - next step: publish solid revisions, following VS Code's.
- add your item

# Minutes, 2020-05-19
- There are holidays this week in Europe: expect it will be quiet on Thursday/Friday
- Open VSX `preview` (next) version handling: Miro reports that it's now a possible to the latest "preview" version of an extension, through the open vsx API. So we should be able to update application's `package.json` to fetch preview versions of extensions. There is not yet a way to generally do that from the `vsx-registry` extension / Extensions view, so that user-installed extensions also come from the `preview` channel. 

# Minutes, 2020-05-12
- Meeting time: we forgot to update the meeting time above, after both Europe and America change to normal time this spring. Most continued to show-up at the usual time. Meeting time updated from 3PM UTC to 2PM UTC to reflect reality
  - sorry to anyone who showed-up at the announced time and found an empty room :(
- (Paul) Rework the Electron main process architecture to allow clients to properly customize the behavior of their desktop application. I want to discuss if anyone has any concerns about such a rework, but I would work on this right away
  - to make it easier for extenders to customize the Electron process. e.g. to permit nicely handle CLI arguments
  - concern: what kind of life-cycle hooks should we have?
  - Way forward: Paul to work on a prototype that can be used to drive discussions
- TheiaDevCon update - skipping 2020
- (Anton) VS Code extensions allow to use Node 12 APIs: https://github.com/eclipse-theia/theia/issues/7712#issuecomment-627309184
  - ATM we do not support Node 12 / Electron 6. The Electron part might be more complicated. 
- VS Code builtins v1.44.2 published, example app updated to use this new version [for the most part](https://github.com/eclipse-theia/theia/blob/master/package.json#L83-L147)
  - New generated READMEs should make it clear that Microsoft is not involved. Displayed on open-vsx.org as [Overview](https://open-vsx.org/extension/vscode/cpp)
  - Next step: automated build/publish of solid/latest version of builtins after VS Code monthly release
- Eclipse Foundation move to Europe [announcement](https://newsroom.eclipse.org/news/announcements/open-source-software-leader-eclipse-foundation-announces-transition-europe-part): interesting that a Gitlab forge will be made available as 3rd option to projects
- (Jan) I've created an experimental Discourse instance for Theia: https://community.theia-ide.org/
  - You can simply login via GitHub (GitLab is also easy to setup)
  - I'll work on migrating all threads from https://spectrum.chat/theia/, to at least have a one-time backup, but if we like it maybe the instance can live on

# Minutes, 2020-05-05
- [builtin extensions] the current set is getting quite old (1.39.1)
  - Marc to build new set based on latest vscode release (1.44.2) and publish them to open-vsx. Will at the same time update the generated READMEs to better explain what these extensions are, where they come from, who's (not) involved in any way, just so it's clear
  - Marc to publish these new builtins to open-vsx.org
  - Then someone will update the main repo's example apps to use the latest builtins
  - when a problem is found, and issue should be raised. In some cases someone in the project may be able to fix the issue, or if nothing else it's possible to roll-back to use an older published version of that extension

# Agenda, 2020-04-28
- Some built-in extensions are claimed by MS and cannot be publish by us anymore: https://github.com/open-vsx/publish-extensions/issues/28 (Anton)
- Help with testing new SCM (https://github.com/eclipse-theia/theia/pull/7505) and Preference UIs (https://github.com/eclipse-theia/theia/pull/7105) to merge them after next release (Anton)
- add your item

# Agenda, 2020-04-21
- Anton: add `keytar` as a dependency to `@theia/plugin-ext-vscode` optional or mandatory?
  - a native node module which requires additional system libraries to be installed: https://github.com/eclipse-theia/theia/pull/7572/files#diff-0d7421b92d33be6626e36fa9c2e9dbd1R15
  - used by some VS Code extensions to persist secrets: https://code.visualstudio.com/api/advanced-topics/remote-extensions#persisting-secrets
  - examples:
    - codetogether: https://github.com/Genuitec/CodeTogether/issues/11#issuecomment-613480524
    - docker: https://github.com/eclipse-theia/theia/issues/4935
    - mysql: https://github.com/eclipse-theia/theia/issues/6407
- Sven: Spectrum / GitHub Discussions / Discourse
- add your item

# Minutes, 2020-04-14
- Anton: upgrading to Node.js 10.16.0 to support latest nsfw? https://github.com/eclipse-theia/theia/issues/7510#issuecomment-611030093
  - suggestion by `nsfw` author/maintainer
  - we are currently "stuck" with the `node` version (10.11) that goes along with our current Electron version (4.x). 
  - instead look to upgrade to Electron 5.x+, updating `node` at the same time? 

# Minutes, 2020-04-07
- git: start using 'git' and 'git-ui' builtins in the examples: https://github.com/eclipse-theia/theia/issues/7482
  - Depends on https://github.com/eclipse-theia/theia/issues/7482#issuecomment-609743037
  - gitlens not working yet in Theia
- Anton: vanilla desktop installers is a most popular request by now: https://github.com/eclipse-theia/theia/issues/5481#issue-456325266
- Node 10.x in maintenance soon (May)
  - shall we move to latest Electron (5) soon?

# Minutes, 2020-03-31
 - Official Theia 1.0 release today! Thanks to all contributors and committers that have made this possible! Press release: http://www.globenewswire.com/news-release/2020/03/31/2009010/0/en/The-Eclipse-Foundation-Releases-Eclipse-Theia-1-0-a-True-Open-Source-Alternative-to-Visual-Studio-Code.html
 - User-level preferences and tasks: how to handle the case and finding interested parties (Thomas Mäder)

# Minutes, 2020-03-24
 - starting `next week` the dev meeting is back to the regular local time for North America (2PM UTC)
 - last stretch for Theia 1.0.0. The plan is to build/publish this Thursday but not publicize it until the Foundation does, next Tuesday. Some tasks remain to be completed: https://github.com/eclipse-theia/theia/milestone/11
 - add your item here

# Minutes, 2020-03-17
- [Theia 1.0] Moving (press) release date to March 31st. (Sven)
  - Plan: release as planned on March 26th but do not publicise it until 31st
  - Theia app developers that have a `yarn.lock` will continue to use whatever Theia version they're already using and should not be negatively impacted (i.e. by API breakage)
- Any interest in Theia extension that allows you to test language plugin results directly (Josh)
  - Sounds interesting. Josh to look into the Theia test API and determine if his extension has extra features that he could add to it

# Minutes, 2020-03-10
- [Theia 1.0] [update individual ext readmes](https://github.com/eclipse-theia/theia/pull/7254) PR is under review. Since deeper knowledge about the various extensions is spread among committers, it would be good if many had a look and commented about extensions they know. 
- [Theia 1.0] Only a couple of weeks left to complete [Milestone items](https://github.com/eclipse-theia/theia/milestone/11) before v1.0 release on March 26th!
- We have a new committer: welcome to Victor Rubezhny!
- [Theia dev conf 2020] Initial planning meeting held. Given current uncertainty about international travel and events, it's been decided to aim for mid-September. Next planning meeting scheduled for mid-April
- [security] A while ago a potential security vulnerability, affecting Theia, was reported to the Eclipse Foundation. Following their [process](https://www.eclipse.org/projects/handbook/#vulnerability-cve), a [bugzilla](https://bugs.eclipse.org/bugs/show_bug.cgi?id=551747) was created and made readable only by project committers. A fix was recently merged to address the issue (see details in the bugzilla). We are now at the point where the vulnerability needs to be made public. 
  - last chance for committers to have a look and validate the fix, before the Foundation proceeds with making the flaw public.
- Florent: new vsix releases ? https://github.com/theia-ide/vscode-builtin-extensions/releases
  - Good idea to release a more recent version but everyone is pretty busy this month with release 1.0. Maybe next month.

# Minutes, 2020-03-03
- Anton: remove resolution of VS Code extension URIs (`vscode:extension/canonicalPublisher.canonicalName`) against VS Code Marketplace by default - https://github.com/eclipse-theia/theia/pull/6655#issuecomment-593582431
  - The resolution mechanism is used, e.g., when loading a VS Code extension pack, to fetch the depended-upon extensions. As well it's used to fetch an extension from the `deploy plugin by id` command. ATM the MS marketplace is used as registry, but should probably not be (terms of service). 
  - Proposal: remove the resolution mechanism from plugins system and let each product configure their own if wanted/needed. 
  - The `vsx-registry` Theia extension (see PR above) will include a resolution mechanism that will use a public openVSX registry by default. Using this extension in a Theia product will be an easy way to provide VS Code extension resolution, but a product can instead implement their own mechanism if preferred or use no resolution at all.
    - e.g. For Che, "deploying" a plugin means something different vs plain Theia, so they require the flexibility to override whatever mechanism is present (if any).
    - The Che Theia committers present seemed to be ok with the proposed way forward

-TheiaDevcon Conference 2020: Looks like it can happen again in Kista @Ericsson headquarters. However some concerns about this new virus going around the globe: if things deteriorate in the coming months, it could be difficult to go ahead with the physical event, e.g. with companies restricting travel for their employees. Should we consider doing this as an online event instead? Or as a fall-back?
  - consideration of an online conference: Red Hat has experience doing this for Che and might be able to help. Thomas mentioned that as a presenter in such conferences, it's not technically a problem to setup but the quality of the interactions is less vs in-person.
  - Options:
    - Option 1: go ahead and plan physical conference without fall-back. Pro: no time wasted on making the conference online. Con: if travel is severely restricted and/or the virus strikes hard in Sweden, we may have to cancel the event
    - Option 2: Plan a physical conference but with online conference as fallback. Pro: we are covered no matter what happens. Con: more planning, some of which will not be useful.
    - Option 3: Plan only for an online conference. 
  - Organizing committee: Sven from TypeFox, Marc and Andreas from Ericsson, Rob from Arm. Thomas will look-into providing a name from Red Hat. 
    - First meeting proposed to be held this week, Thursday March 5th at 3 PM UTC. If not possible, then next week. Will use email to sync.

# Minutes, 2020-02-25
- [kittaakos] We want to change the location of the user-defined settings and align the logic with VS Code. See [here](https://github.com/eclipse-theia/theia/pull/6650#issuecomment-590311916).
- Remove deprecated extensions for Thursday's release? [#6933](https://github.com/eclipse-theia/theia/pull/6933)
  - the main repo's examples (browser and electron) have already been updated to include the builtins
  - the main images of **theia-apps** have been updated and merged, remaining images are low-priority with a pull-request ready [theia-apps#312](https://github.com/theia-ide/theia-apps/pull/312)
  - might be blocked by documentation efforts [#6946](https://github.com/eclipse-theia/theia/issues/6946) and [#6947](https://github.com/eclipse-theia/theia/issues/6947)
- add your items here

# Agenda, 2020-02-18
- We have two new committers: welcome to Mykola Morhun and Alexander Andrienko
- [tsmaeder] Licensing and location of C++ VS Code extension and similar.

# Minutes, 2020-02-11
- Anton: get rid of monaco-languageclient: https://github.com/eclipse-theia/theia/issues/7100
  - timeline: after 1.0. Need to port remaining existing extension(s) first. e.g. @theia/cpp
  - In the meantime, potentially the last Monaco update is ongoing: https://github.com/eclipse-theia/theia/pull/7149
- We have a new committer: welcome to Vladyslav Zhukovskyi!
- [Theia 1.0] A [milestone](https://github.com/eclipse-theia/theia/milestone/11) was created to track the items for the `1.0` release.
- [Theia 1.0] Improve extensions readme. See PR and comment if you'd like anything changed - next step is to update other extensions' READMEs following same template: [\[getting-started\] update extension readme following updated template](https://github.com/eclipse-theia/theia/pull/7077)
- [Electron][builtins][packaging] Ongoing discussion about how to package Electron Theia apps that include VS Code extensions. Should extensions be unzipped or kept as `.vsix`? See [here](https://github.com/eclipse-theia/theia/pull/7093#issuecomment-583820160). 

# Minutes, 2020-02-04
- Theia 1.0 items - anything else? 
  - Milestone: https://github.com/eclipse-theia/theia/milestone/11
  - Date: March 26th 2020
  - Documentation
    - Minimal: Adopter’s documentation, getting started, tutorial, write tests (Sven) [#7069](https://github.com/eclipse-theia/theia/issues/7069)
    - Update Readme / Roadmap (Sven) [#7070](https://github.com/eclipse-theia/theia/issues/7070)
    - Improve extensions readme (Marc) [#6518](https://github.com/eclipse-theia/theia/issues/6518)
      - See [here](https://github.com/eclipse-theia/theia/pull/7077) for a proposed template for individual Theia extensions README. The README is also used as documentation on npm, for each given extension.
    - Go though code and mark stable api as `@API` (widget, application-shell, frontend contribution, etc.) (Anton) [#7071](https://github.com/eclipse-theia/theia/issues/7071)
  - VS Code Compatibility
    - Update theia-apps using VS Code extensions (Marc) [#6183](https://github.com/eclipse-theia/theia/issues/6183)
    - Deprecate and remove the theia-extensions superseded by vscode extensions (Marc) [#6933](https://github.com/eclipse-theia/theia/pull/6933)
  - Marketplace
    - register open-vsx.org and host a marketplace (Miro) [#7072](https://github.com/eclipse-theia/theia/issues/7072)
      - (Jan) Update: TypeFox just registered open-vsx.org, and Miro may start working on a test deployment this week
    - Reach out to extension developers, create PRs to include publishing to open-vsx
Prepare one or two example PRs and then share (Sven)
    - CI job or script for pushing built-ins to registry (Marc) [#7073](https://github.com/eclipse-theia/theia/issues/7073)
    - Merge extension widget (Anton) [#6655](https://github.com/eclipse-theia/theia/pull/6655)
- Theia Developer Conference 2020
  - Figure out location (Europe preferred)
  - Date: Early June
  - Format like last year (one track, two days).
- GitHub `eclipse-theia/theia` project membership / write access for committers: There might still be committers that do not have write access to the main repo.  __For this to work, it's necessary to configure your GH username on your Eclipse profile__: log-on on eclipse.org, then "edit my account". It's under the "Social Media Links" section. Once this is done you should receive an invite by email to join the GH organization, which you need to accept.

# Minutes, 2020-01-28
- We have a new committer: welcome to Jan Keromnes. 
- Florent: VS Code filesystem vs Theia core filesystem: Stat object and FileType:
   https://github.com/eclipse-theia/theia/blob/39d6cc67d8a8a97036886ab15d0852cf0094c61d/packages/filesystem/src/common/filesystem.ts#L244-LL270 vs https://github.com/microsoft/vscode/blob/27713adad54d7c090346e3478a76c90abb74d139/src/vs/platform/files/common/files.ts#L206-L227
  - ok to update Theia's filesystem API so this works in VS Code extensions that use these APIs we do not yet have
- `0.15.0` release on Jan 30th. 
- VS Code built-ins: the ones we have published are not latest vs upstream. The published version (1.39.1) is almost the latest in which the `markdown` extension can work, since soon after a provisional API was added that Theia does not have. We can try to "mix-and-match", keeping an older version of extensions when the newer version breaks in Theia, along with newer version for those that do work. 

# Minutes, 2020-01-21
- Verification of licenses for builtin extensions ([Pull Request: #6883](https://github.com/eclipse-theia/theia/pull/6883), [Follow-up issue: #6926](https://github.com/eclipse-theia/theia/issues/6926))
  - vs code extensions are self-contained and their dependencies are not reflected in our repos `yarn.lock` file, that's used as the source of information for our dependencies license verification. As well they are `webpacked` and so do not have a `node_modules` folder of their own. So we need another way of making sure the licenses are ok for the Foundation. 
    - We have extracted the dependencies from the various `package.json` of the built-ins, put them together into a bogus `package.json` and run `npm install` on it, then use the resulting `package-lock.json` as input to the license check process (as documented on the wiki). 
    - [Follow-up issue](https://github.com/eclipse-theia/theia/issues/6926) to smooth-out this process and document it
  - [Process] When to update the built-ins? e.g. update them to latest every month?
    - option: try to follow vs code including support for provisional extensions APIs. This way hopefully all built-ins should work
    - option: each month produce fresh set of builtins based on latest vs code, test them and use those that work. Keep using older version of those that don't work. 
    - License check will need to be done whenever we update the built-ins being used in the repo
- Anton: How to migrate to VS Code extension for Git support?
  - https://spectrum.chat/theia/dev/what-happens-to-amend-last-commit-button-after-move-to-git-vscode-extensions~061c5e70-c2f0-49cc-93cd-a1bbf4e14f6a
  - https://github.com/eclipse-theia/theia/pull/6381#discussion_r368348625
  - Many seem to like the "amend" button
  - There may be a way to add the button to the vscode builtin version of git without changing its code (without forking/maintaining the extension). If that works, let's keep the button.
- We have a "new old" committer: Vitaliy Guliy - welcome back!
- [vscode builtins] Vince has merged his [PR](https://github.com/eclipse-theia/theia/pull/6883). It adds most builtins to the main Theia repo's example applications. There's a new download script that's part of `@theia/cli` and can be used to fetch vscode extensions from GH releases. The Theia-specific language and debug extensions are removed from the examples apps (but not from the repo yet): Typescript, node-debug, Java, Python, as well as merge-conflicts, textmate-grammars and tslint.
  - next step: update the apps under `theia-ide/theia-apps`, then remove the Theia-specific extensions above from the main repo. 

# Minutes, 2020-01-14
- Anton: Any plans for TheiaCon this year?
  - need to check with Andreas From if Ericsson premises in Kista is an option again this year.
  - Could it be in North America? (e.g. Ericsson premises in Montreal). Would it be more difficult to get good attendance?
- Marc: Theia-based products: strategies to handle dependencies incl Theia extensions while permitting local customizations? e.g. use git submodules to have theia platform + some external extensions source code together and built IDE from that vs having sources in their respective repos, modify/built and publish to internal registry, then build IDE from package.json, pulling from internal registry. Best practices? 
  - When possible using DI is the best option
  - Potential real-life examples, to take inspiration from: 
    - [Arduino Pro IDE](https://github.com/arduino/arduino-pro-ide) (source code not yet public but will be), 
    - [Eclipse Che](https://github.com/eclipse/che-theia) uses a source code patching strategy for "hot fixes" / temporary patches
- Artem: monaco upgrade https://github.com/eclipse-theia/theia/issues/5412#issuecomment-574102250
- Paul is working on a [PR](https://github.com/eclipse-theia/theia/pull/6897) to use Typescript "build mode", which promises shorter build time
- Vince is working on a [PR](https://github.com/eclipse-theia/theia/pull/6883) to add VS Code built-in extensions and remove most native language Theia extensions in the main repo's example applications. Next step: update the example applications under `theia-ide/theia-apps`

# Minutes, 2020-01-07
- Florent: https://github.com/eclipse-theia/theia/network/alerts
  - looks that the dependency with security flaw, `handlebars`, is used as a dev-dependency in Theia, which makes it less of a worry since it will not typically be present in production Theia applications.
  - advice from the link: "Upgrade handlebars to version 4.3.0 or later": it looks like the version that I see installed, `4.5.1`, is already ok then. False positive? 
- Florent: Update on Red Hat internal teams working on Theia/VS Code:
    - editor team (lead: Artem): Theia (and related work to make it work into Eclipse Che)
      * (+) Roman & Vlad
    - plugins team (lead: Eric): VS Code extensions support
      * (+) VitaliyG & Ihor
    - languages team (lead: Thomas): work related to support of languages
      * (+) Josh, Viktor, Valerii, Sun
- [C/C++] arm are investigating ways to optimize clangd usage for the "web" version of their IDE. Of potential interest is to find a way to share compilation database and clangd instances between users, instead of each one having a dedicated one. 
  - The Ericsson team has a clangd committer, that may be able to give feedback about these ideas
