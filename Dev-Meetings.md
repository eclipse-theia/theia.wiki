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

# Minutes, 2019-12-17
- Next dev-meeting? Jan 7th? Jan 14th? 
  - Added an entry above for Jan 7th - if someone adds items, a meeting will be held. Else we continue on Jan 14
- Reminder: release 0.14.0 this week
- [Jacques] Should we put the Dev meetings summary in a yearly sub-folder?
  - would perhaps be more tidy, but lose ability to easily search across all minutes of meetings
  - no strong opinions one way or the other, current way seems to work fine
- [Marc] vscode-builtin-extensions: publishing "next" on GH more difficult than anticipated. For now will commit the vsix packaging part so one can easily get the built-ins locally or from Gitpod
  - Marc then to make a manual GH (pre-)release, using vscode 1.39.1 baseline (as requested by Red Hat)
  - Interested people can help test the pre-release, and when we're satisfied, we can make it a solid release
  - This release can then be used to update example applications and others, to use vs code extensions instead of some of the Theia-specific extensions. 
- Anton mentioned the `theming` feature he's working on. It will break Theia extensions that make use of current Theia theme colors, being replaced with vscode's. 
  - Better to wait for next month, when it can be merged earlier in the release cycle, giving some time to extenders to adapt
  - The upcoming PR will be the place to discuss this. 
- NSFW file watcher: some concerns about this dependency - does not seem to be very actively maintained. 
  - [ARM] have some unspecified issue(s) with it (feel free to update here!)
  - In the beginning we used Chokidar, but it would perform a workspace scan at startup which would affect performance with some workspaces
  - There are potential theia-level optimizations to be done with file watchers. e.g. each client using a common workspace will have their own set of duplicated watchers

# Minutes, 2019-12-10
 - Theia release 0.14.0: On December 19th, instead of Dec 26th? No objections! 

# Minutes, 2019-12-03
 - Built-in VS Code extensions: Committers from several companies have been looking at how to package these in a nice way. WIP PR attempting to package them all as an extension pack (1 file): https://github.com/theia-ide/vscode-builtin-extensions/pull/13 . Need to do a fix in Theia as well to correctly support extension packs: https://github.com/eclipse-theia/theia/issues/6611 . Another issue was also mentioned about plugins not working after a reload, may also need to be addressed before this works well. 

# Minutes, 2019-11-26
 - Theia v0.13.0 release tentatively planned this Thursday November 28th
 - Florent: Eclipse Che/Theia PR check
   - Is it ok to report Che failures in Theia PRs? No objection to give this a try. Report failures by posting a message to the PR that breaks Che. The idea is to be aware earlier that this happens, not to block merging of PRs that affect external applications. 
   - the same idea could be useful in other cases, like some of our applications under `theia-ide`, like those in `theia-ide/theia-apps` and example apps like the one in `eclipse-theia/theia-cpp-extensions`
 - Rob: Package dependency strategies
   - This is about Theia extensions depending on each other. There are things not working well ATM. e.g. some extensions depend on other ones only to get some needed API definitions, but then the implementation is also added to the Theia application, when sometimes not wanted. As well, even though Theia extensions are thought to be modular (only include those you need for a given app) the inter-dependencies that exist make it so that in practice it's hard/impossible to have applications that build/work without including most of the platform extensions.
   - suggestion: split Theia extensions so that they are granular enough to be able to only use what's wanted, in a given application
     - downside: will be a lot of work, will potentially explode the number of extensions in the repo
   - suggestion: improve things "from the ground up" - fix specific issues instead of having a generic solution
   - Rob opened the following related issue: [#6645](https://github.com/eclipse-theia/theia/issues/6645)

# Minutes, 2019-11-19   
 - [CQ](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=20994) for FFmpeg bundled with [Electron 4.2.11](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=20993) is `license_certified`, completing the checks for that version of Electron
 - `@theia/cpp` extension has been moved to [eclipse-theia/theia-cpp-extensions repo](https://github.com/eclipse-theia/theia-cpp-extensions/tree/master/packages/cpp). The intention is to simultaneously release extensions from that repo, at the end of each month. We can monitor the C/C++ apps in `theia-apps` repo to detect if breakage occurs on `next` versions between monthly releases.
 - [Zulip](https://theia.zulipchat.com/) trial for "dev" matters, as potential replacement for Spectrum: it does not seem that anyone is using it ATM. Is it a "critical mass" issue? i.e. no one uses it so not one uses it? Other reasons? 
   - seems that spectrum is not "bugging" people as much as it did a while ago. Notifications are still not working well, but that's arguably a feature, once one knows to refresh the page, instead of being interrupted at random times
   - Zulip is still there is we eventually need it
 - Newly announced Eclipse 3rd party dependencies process
   - looks similar to the experimental process we have been under for a while - we were probably the dry-run, and it looks the results were satisfactory
   - intention to automate the license checks. First will offer a CLI tool, eventually could be wrapped into a GH CI integration like the CLA check.
   - Sharon presented about this at last EclipseCon. [Abstract](https://www.eclipsecon.org/europe2019/sessions/intellectual-property-management-and-open-source), [slides](https://www.eclipsecon.org/sites/default/files/slides/IP%20Management%20Modernization.pdf) and [video of presentation](https://youtu.be/YeSHgnR71gQ)

# Minutes, 2019-11-12   
 - [CQ](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=20994) for Electron v4.2.11 bundled FFmpeg library: progress made 
   - found a way to extract only the sources that contribute to the final library - hopefully this will alleviate the Foundation's concerns about potantial GPL code being included. Will update CQ with latest info today.
 - [Sven] Electron 7: could we consider going with that version directly? 
   - VS Code uses Electron 6 ATM
   - we should involve Rob - can happen offline

# Minutes, 2019-11-05
 - Meeting time: until the spring, the meeting time is 3PM UTC (i.e. back to the usual local time: 10:00 Americas, 16:00 Europe)
 - SCM support via Theia vs VS Code extensions: https://github.com/eclipse-theia/theia/pull/6381#issuecomment-545389965
   - long term we want to remove @theia/git and use vs code extension instead
   - the current git history view can be preserved as its own (renamed) extension if it's useful still, e.g. to show Mercurial commit history. 
 - VS Code extensions vs Theia extensions: which to use in main repo?
   - we want to concentrate our efforts towards what brings highest value. So in cases where we have duplication, we probably want to use the VS Code extensions. 
   - pre-requisite: having the VS Code built-in extensions included is important because other VS Code extensions will assume they are present and may depend on them
 - VS Code built-in extensions: when to use them in main repo?
   - pre-requisite: VS Code webviews that TypeFox is working-on
   - some members of the community may want a bit of time to assess the IP impacts of using these. 
     - The foundation had a look a while ago and approved them, with a Board-approved exception for LGPL-licensed `jschardet`. CQ: https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19512 . Now that we have these in the form of NPM packages, I think we can [self-scan them](https://github.com/eclipse-theia/theia/wiki/Registering-CQs#case-new-or-updated-npm-production-dependency) whenever they are updated, as we do for other dependencies
    - We have this existing issue by Florent, to track this: https://github.com/eclipse-theia/theia/issues/6260
    - See as well this spectrum discussion: https://spectrum.chat/theia/dev/consuming-vs-code-built-ins~48a3feb9-fddb-42c3-9e0f-a317d81488c0, 
 - Main repo language extensions / example applications: as previously discussed, we want to only keep `TypeScript`, moving or discarding other language extensions. The example apps can still be used for "self-hosting" -> developing Theia in Theia.
   - Ericsson plans to soon move `@theia/cpp` to `eclipse-theia/theia-cpp-extensions` repo and remove cpp support from examples apps
   - The Java extensions can be discarded from the repo and example apps; those who need Java can use the VS Code extensions instead. `theia-ide/theia-apps` examples applications can eventually be updated to use Java VS Code extensions
   - `@theia/python` can probably be discarded, removed from example apps, as well
   - Mitigation: we can consider keeping the _to-be-discarded extensions_ and example applications for a while, maybe on a branch where they could be maintained for a while, if anyone cares to do that, or at least "looked-at"
 - Theia 1.0: Agreed upon __2020-03-26__ as target date. Content:
   - APIs: go thorough our APIs, have a way to tag those we consider to be most important ones, that will be considered the public APIs, that will be tracked, subject to breakage. 
     - API tooling would be a nice-to-have but can wait after 1.0
   - VS Code extensions support: already in pretty good shape. The extension registry TypeFox is working-on will be a nice addition as well.
   - Electron build(s): could start with example Electron application, need to figure-out "signing"
   - Documentation: improve extender and end-user doc: make it good looking enough so that people will want to write more, maintain what's there

# Minutes, 2019-10-29
 - [CI] Force green builds for all platforms. Currently, only the `Linux` build is mandatory. Should we enable it for all platforms? See [here](https://github.com/eclipse-theia/theia/issues/6399#issuecomment-545467201) for more details.
   - Windows and Mac CI is more stable than it once was. When unstable it's sometimes because we do not notice that it's broken
   - Windows and Mac may not have as many Travis executors, so possible slight delays expected before CI gives a verdict
   - No objection to give this a try- we can revert if it causes headaches. Vince to submit PR
 - SCM support via Theia vs VS Code extensions: https://github.com/eclipse-theia/theia/pull/6381#issuecomment-545389965
   - There was a limited audience present at meeting today - @westbury agreed to postpone item until next dev-meeting
 - Created `0.12.0` release on [project page](https://projects.eclipse.org/projects/ecd.theia/releases/0.12.0)
   - Release tentatively scheduled for October 31st. 
 - NPM dependencies security report: @vince-fugnitto created [a repo](https://github.com/vince-fugnitto/security-audit) in which a `yarn audit` is run nightly against a Theia application that contains all of our main repo's extensions. The results are then published [as a report](https://vince-fugnitto.github.io/security-audit/) on GH pages. We plan to move this repo under the `theia-ide` org and use the reports as a way to find-out about the known security issues with our dependencies.
   - Note: by design we do not use the main repo's `yarn.lock` file since it has no effect on Theia applications other than the `example apps` from the main repo, and it may give a worse-than-reality picture of Theia's security
   - Florent would like a version of the audit to be run using theia's main repo `yarn.lock`. 
     - with the intention to update main repo's dependencies following each release, using `yarn.lock` or not when doing audit may yield similar results in the future. Florent mentioned [dependabot](https://dependabot.com/) could be helpful to do this dependency upgrade in an automated way as a first pass. 
   - created new repo for this: https://github.com/theia-ide/security-audit
 - [electron] Enabling `asar packaging`: would be interesting but require many Theia changes. ARM to start looking into it, Ericsson potentially interested
 - [electron] Permit Electron main to have its own inversify container, so it's easier to customize. Paul will look into this, ARM potentially interested

# Agenda, 2019-10-22
 - No meeting today since most committers are at EclipseCon

# Minutes, 2019-10-15
 - (Anton) improve dev compression to have better experience during Theia Workshop at EclpiseCon next week: https://github.com/eclipse-theia/theia/pull/6266
   - Anton posted [this entry](https://github.com/eclipse-theia/theia/pull/6266#issuecomment-542246082) to reflect today's discussion on this topic
 - It was proposed to skip next week's dev-meeting since many will be at Eclipsecon. If someone want to hold the meeting, add an agenda entry and content for it.
 - The subject of the recently announced [Visual Studio online](https://devblogs.microsoft.com/visualstudio/intelligent-productivity-and-collaboration-from-anywhere/) . It's likely that there will be questions about that how it stacks-up vs Theia. 
   - update: this seems to be part of the same announcement as the VS Code Remote extension, from May 2019. Ref discussion on Spectrum from that time for arguments why Theia is better

# Minutes, 2019-10-08
 - <meeting was skipped, no topics>

# Minutes, 2019-10-01
 - Sven: Added https://github.com/eclipse-theia/theia/wiki/Coding-Guidelines#imports
 - Florent: tslint rule to enforce ordered imports ? tslint-fix script ?
   - ok, but make sure everything still works afterwards
 - We're trying Zulip as a potential Spectrum replacement. For now we'll use it for "dev" things, but can switch completely if we like it. Theia org: https://theia.zulipchat.com/. To join as an org member, use this [invite link](https://theia.zulipchat.com/join/9v7m30c2ofk9896436naghjm/) . 
   - We start with the free version, but should be converted to the "standard" version (free for open-source projects) by their support soon. __update: got email from support that this has been done__
 - Florent: refresh Theia with use of new VS Code icons ? (https://code.visualstudio.com/updates/v1_37#_new-product-icons)
   - Concern: one needs to be logged-in to read Zulip, so how will search engines be able to read/index? There might be a way to "export" topics? 
   - Would slack be a good alternative? From memory some limitations may be limit # of users, no login with GH credentials, perhaps other issues as well
 - Florent: Electron 6 / https://github.com/microsoft/vscode/issues/76069
   - VS Code are still struggling with this, we should probably should let them figure it out
   - concerns: security, packaging (apparently Electron-builder works with Electron 6.x as of July)
 - Florent: nodejs 12
   - will be the next LTS. Update tied to Electron update
 - [Paul] wants to discuss his PR: [yarn upgrade #6255](https://github.com/eclipse-theia/theia/pull/6255#event-2659976747)
   - currently: consumers of Theia NPM packages are not affected by our `yarn.lock`. e.g. if we tweak to avoid a certain problematic version of a dependency, this will only work locally for the example apps
   - Proposal: `yarn upgrade` main repo dependencies every month, early in release cycle, (e.g. soon after a release)
     - can reveal subtly coding bugs in Theia
     - Paul to try after October release
 - Rob: Electron security: https://github.com/eclipse-theia/theia/issues/2018
   - ARM has report that demonstrates that this is a legit issue
   - Maybe Electron 5 fixes this? If so could be a motivation to move to this version
   - What about Electron 4? 
 - VS Code icons: should we update ours to follow?
   - Alex mentions that he already has an approved CQ, so we should be able to use that version of the icons if someone wants to make a PR
   - Icons available as NPM package, so maybe we do not even need to "fork" them?
   - Monaco already uses the new icons, so we might have a mix of new and old, which will look odd
   - Vince has an issue about updating icons. Will make proposal


# Minutes, 2019-09-24
 - ~~Anton: help required to finish committer paperwork: https://github.com/eclipse-theia/theia/pull/6090#issuecomment-533951653~~ - resolved
 - Release entry for [0.11.0](https://projects.eclipse.org/projects/ecd.theia/releases/0.11.0) created on Eclipse project page. ETA: Thursday September 26th.
 - Florent: I don't see anymore plug-in-ext code automatic reviewers for code owners ?
   - Need to add reviewers manually since repo move. Foundation does not have resources to manage GH Teams manually. They have plans to do such things automatically, but no ETA. Possible to help; see [this bugzilla comment](https://bugs.eclipse.org/bugs/show_bug.cgi?id=550708#c6)
 - Florent: Add VS Code like examples (examples/browser have some theia extensions that are colliding with usage of VS Code extensions so would be nice to have a reduced Theia example close to VS Code. BTW a lot of PR are saying as well: first, drop these extensions from the examples so would be nice to have a closer example)
   - this means basically to have our example applications use the built-in VS Code extensions as much as possible, instead of the equivalent Theia extensions. e.g. for textmate support, node-debug. We probably can't switch to the VS Code version of git short term, but longer term there would be benefits.

# Minutes, 2019-09-17
 - Eclipse Foundation repo move
   - Repo move has happened. A few CI-related hiccups at first, but things have stabilised within a couple of days.
   - No immediate need to update remotes in local git repo: GitHub will transparently redirect to the new repo. Same for links/URLs to the repo, issues, PRs. 
   - AppVeyor has been replaced by Travis, that now supports Windows. https://github.com/eclipse-theia/theia/pull/6179
   - Did a pass to change links to old org in the repo. 
   - Teams: partially re-created in new `eclipse-theia` GH org. Many committers are not members yet - first one must accept invitation to join the org. The following committers seem to be in that situation; please look-for and accept invitation email: 
      - akurinnoy 
      - caseyflynn-google
      - JanKoehnlein
      - jbicker
      - RomanNikitenko
      - thegecko
      - westbury 
 - Anton: https://github.com/eclipse-theia/theia/issues/6187 - a proposal that an opening a view from the main menu bar (for example View -> Explorer) should always reveal and focus, instead of toggling as for now 
   - -> sounds like a good proposal. Not clear from issue if there are aspect that need to be discussed? If so maybe bring back subject next week.


# Minutes, 2019-09-10
 - when to merge Monaco PR: https://github.com/theia-ide/theia/pull/5901#issuecomment-529310593
   - no objection to merging this PR
 - move away from Spectrum: https://spectrum.chat/theia/general/move-from-spectrum-to-another-community-platform~0ea70ca2-7672-4d1d-a2dd-7df2a9c984f2
   - one concern is that the new choice be indexed by google so that answers to past issues would be "discoverable"
   - chosen solution should be free (as in beer) yet full-featured or at least not too limited
   - let's continue this discussion on the Spectrum room above
 - dropping native debug extensions: https://spectrum.chat/theia/dev/dropping-native-debug-extensions~7e70a46d-08fe-4bea-a88b-bee235c124f7
   - Theia is not v1.0 yet, so we have some "leeway" to do such things with minimal/no warning
   - In this case, let's do two things first / along with removal:
     - open a GH issue where we document the removal of the extensions, including way forward and how to mitigate problems that our users will face if they include one or both in their Theia apps. e.g. to continue using the already published version of the removed extensions, on can use a `resolutions` block in the app's `package.json` to pin the versions of every Theia extension to avoid having 2 versions pulled. 
     - In the PR where the extensions are removed, add the corresponding vscode extensions to the example applications, so that functionality is maintained; this can be pointed-to as an example to our users how to proceed if they want to migrate to the node-debug / java debug extensions
     - Question: in the case of Java, is there a need to keep any Java support in the form of Theia extensions? Could we use the Red Hat vscode extension instead and get rid of `@theia/java` and `@theia/java-debug`?
       - in that case, the [theia-java-docker](https://github.com/theia-ide/theia-apps/tree/master/theia-java-docker) app could be updated to use the vscode extension(s) and be the example we point-to. We could then remove java completely from the main repo example applications.
 - Do not change existing keybindings in Theia. It breaks downstream projects. For instance, this [commit](https://github.com/fangnx/theia/commit/651abd2423551f95250d449c7e2d9dfcd8b9b8f9) breaks the behavior of a downstream, Theia-based application.
   - Meant as a general "warning" to the dev community. Ideally we would have a better mechanism to allow extenders to remap default keybindings. But until we do, we should be careful then
 - Eclipse Foundation repo move
   - [Ongoing] [Bug 549757 - Configure GitHub applications for new eclipse-theia organization and repo theia-cpp-extensions](https://bugs.eclipse.org/bugs/show_bug.cgi?id=549757)
     - Appveyor listed in PR but does not seem to actually kick-in (status: "queued"). Webmaster reports it's not listed as a GH app after being installed. The issue could be with the the `theia-cpp-extensions` repo we use to test.
     - Gitpod not listed in CI section of PR, despite webmaster reporting it's installed. e.g. see [here](https://github.com/eclipse-theia/theia-cpp-extensions/pull/43)
     - Travis publishing of next still untested - the `theia-cpp-extensions` repo not yet in a state where publishing works, so hard to test. 
   - Next step: [Bug 540398 - Main Theia repo move to eclipse-theia org](https://bugs.eclipse.org/bugs/show_bug.cgi?id=540398)
     - What needs to work before the move and what can be fixed after? Appveyor, Gitpod? Any way to mitigate so we can go ahead with the move if a wanted integration is not known to work yet?
     - tentatively this week (we were asked to do so by September 15th, which is Sunday).
     - minimal disturbance expected: GH will redirect to the new repo URL automatically. 
     - Minor updates, e.g. to point to new repo URL in documentation (e.g. README?) can be done after?
     - Any other concerns? Things to be done before?  
       - __conclusion: dev community ok with the "just do it" approach. Let's proceed wit the repo move and fix remaining issues after. [Marc] to try to schedule move with webmaster on this Thursday September 12th. No downtime is expected so no great need to notify users.__
   - [update] After the remo move, can we preserve the [GitHub teams](https://help.github.com/en/articles/managing-team-access-to-an-organization-repository) that we recently created? 
     - Discussion in this [bugzilla](https://bugs.eclipse.org/bugs/show_bug.cgi?id=550708)
       - TL;DR our options are limited. Through Anton's tests committers seem to be able to create public teams and assign committers to them, but we can't add contributors or give them `triage` permission, nor is the Foundation willing to do this for us at this point.
       - Dev community momentarily ok with these limitations, after repo move. Will continue to "push" for this with the Foundation. 


# Minutes, 2019-09-03
 - Anton: how to reason about and test APIs without internal clients: https://github.com/theia-ide/theia/pull/6070#issuecomment-526909734
   - suggestion to have an example application in which plugins-related features could be tested
   - Plugins resources provider contribution point
     - a way to abstract where plugins resources are located, e.g. allowing them to be found remotely or generated on-the-fly
     - Not Che-specific: can in theory be useful in Theia too.
     - conclusion: for the proposed resources abstraction contribution point: generally we prefer to avoid adding abstractions for which there are not at least two solid Theia-specific use-cases. In this case it's suggested to start by adding an API but not a contribution point. This can be revisited later when the need for a contribution point is more concrete.
 - Eclipse Foundation repo move
   - __[done]__ [Bug 549756 - Rename and move repo eclipse/theia-cpp-extension to new eclipse-theia organization ](https://bugs.eclipse.org/bugs/show_bug.cgi?id=549756)
   - Next steps: 
     - [Bug 549757 - Configure GitHub applications for new eclipse-theia organization and repo theia-cpp-extensions](https://bugs.eclipse.org/bugs/show_bug.cgi?id=549757)
     - [Bug 540398 - Main Theia repo move to eclipse-theia org](https://bugs.eclipse.org/bugs/show_bug.cgi?id=540398)
   - After the remo move, can we preserve the [GitHub teams](https://help.github.com/en/articles/managing-team-access-to-an-organization-repository) that we recently created? 
     - One needs admin access to manage GitHub teams, so will need to be managed by Eclipse Webmaster through creating bugzillas.
     - Two cases: 
       - component-specific teams, comprised of Eclipse Theia commiters, like "plugin-system", "core", "task-extension" and so on. Members of these teams are granted `maintain` access, which includes `write access`. Potential problem: if one is no longer committer but part of such a team, they would retain write access to repo. The Foundation manages repo membership (write access) in an automated way on GH, and would presumably have to enhance their tool, to also remove teams members that are no longer committers.
         - potential way forward: have these component-specific teams have only `triage` access? The committers will individually have write access already?
       - "contributors" team, comprised of non-committers, with `triage` access, giving them permission to manage issues and PRs. 
         - conclusion: Marc to open bugzilla to discuss this with webmaster
           - bugzilla opened: [Bug 550708 - Possible to keep Teams GH feature after theia repo move?](https://bugs.eclipse.org/bugs/show_bug.cgi?id=550708)

# Minutes, 2019-08-27
 - When is 0.10.0?
   - The release is scheduled for this Thursday, August 29th. However there is a regression that we may want to fix before, related to plugin activation. Anton will start a Spectrum discussion about it, and if someone picks it up, we may delay the release a bit to wait for a fix, if necessary. Else we will do a `0.10.1` bugfix release when fixed.
 - Eclipse Foundation repo move
   - __[done]__ [Create new GitHub organization for Eclipse Theia: eclipse-theia](https://bugs.eclipse.org/bugs/show_bug.cgi?id=549635)
   - Next step: [Rename and move repo eclipse/theia-cpp-extension to new eclipse-theia organization](https://bugs.eclipse.org/bugs/show_bug.cgi?id=549756) and [Configure GitHub applications for new eclipse-theia organization and repo theia-cpp-extensions](https://bugs.eclipse.org/bugs/show_bug.cgi?id=549757)
     - Question: [Appveyor] AFAIK we are using an account created by @kittaakos. Should we re-use that same account or create a new one? If re-use I would need the credentials so I can help webmaster re-configure this integration in the new org/repos.
       - Akos confirmed we should create a new account for Appveyor. 


# Minutes, 2019-08-20
 - The monaco update will not go into the next release. [PR](https://github.com/theia-ide/theia/pull/5901) is ready to be tested.

# Minutes, 2019-08-13
 - Anton: reconsider circular dependency check - https://github.com/theia-ide/theia/pull/5886#issuecomment-519882167
 - Eclipse Foundation IP process: 
   - [Marc] had a meeting with Sharon and Shawn to discuss the proposal to have one CQ, for copied code, to analyse the whole code base of a version of `vscode`, instead of the piecemeal CQs we have so far. The concern is that the amount of CQs we generate is high, and the foundation has been prioritizing our CQs so far, but maybe can't keep-up indefinitely, resulting in eventually slower response time on their part. 
    - One aspect is that if we were using that code but not modifying it, the analysis would be easier (could be type A instead of B). I mentioned that for icons and interfaces, it could be argued that we do not significantly modify the copied code, other than e.g. adding a Microsoft header to icons and copying the interfaces somewhere where it makes sense for Theia and making small adaptations to make fit in the Theia context. 
    - Sharon, when back from vacation, will bring this info to her management IP meeting, where it will be discussed. She can update us after, ETA first/second week of September.
    - In the meantime, we should continue to register "piecemeal" CQs, like we have been doing so far. 
    - wiki [updated](https://github.com/theia-ide/theia/wiki/Registering-CQs#codecontent-is-copied-from-the-main-vs-code-repo) to reflect that the "special process" is on hold for now.

# Minutes, 2019-08-06
 - Anton: pending CQs for code copied from vscode repo, see https://dev.eclipse.org/ipzilla/show_bug.cgi?id=20459#c4 and https://dev.eclipse.org/ipzilla/show_bug.cgi?id=20504#c3, some PRs cannot be merged
   - conclusion: [Marc] to go ahead and register a CQ for the whole of the latest vscode release, specifying that we want the pending CQs to still proceed. Also will update our wiki page about CQs to document the vscode version (eventually versions) that are already wholly covered, from which committers can copy code without registering an additional CQ (since already covered)
   - __update: CQ created: https://dev.eclipse.org/ipzilla/show_bug.cgi?id=20620__
   - __Registering_CQs wiki page [updated](https://github.com/theia-ide/theia/wiki/Registering-CQs#codecontent-is-copied-from-the-vs-code-repo)__
 - Eclipse Foundation repo move. Based on strategy proposed in last dev-meeting, opened/updated bugzilla's: Each item depends on the previous one, with the final one being the move of our main repo:
   - [Create new GitHub organization for Eclipse Theia: eclipse-theia](https://bugs.eclipse.org/bugs/show_bug.cgi?id=549635)
   - [Rename and move repo eclipse/theia-cpp-extension to new eclipse-theia organization](https://bugs.eclipse.org/bugs/show_bug.cgi?id=549756)
   - [Configure GitHub applications for new eclipse-theia organization and repo theia-cpp-extensions](https://bugs.eclipse.org/bugs/show_bug.cgi?id=549757)
   - [Need help from Webmaster to move Eclipse Theia repo to Eclipse-owned organization](https://bugs.eclipse.org/bugs/show_bug.cgi?id=540398)
 - Marc D. on vacation for next 2 weeks. Volunteer(s) to lead dev-meetings for those weeks?
   - Sven volunteered.
 - Adding [danger](https://github.com/danger/danger) to enforce compliance to the pull request template.
   - [Anton] to try this or other similar pertinent GH app on the `theia-ide/theia-apps` repo first. If successful we can consider doing similar on main repo.
 - Using GitHub Teams instead of individuals in [mentions](https://github.blog/2012-05-09-introducing-team-mentions/): there are cases where it could be beneficial to abstract the individuals in GH mentions and instead use a team. We can try with one or two to begin-with and see how it goes
   - [Marc] to create a GH team for Eclipse Foundation IP stuff, to be used instead of mentioning my GH user when it's about CQ/IP related questions.
     - __update: `@theia-ide/ip-help` team created. It can be used for tagging/mentions just like GH user names. Seems it's [not yet possible](https://github.com/dear-github/dear-github/issues/170) to assign a team to a PR or issue__
 - Theia Dev Conf 2019: Andreas From suggests that we should hold a retrospective meeting about the event (what was good, what could be improved, ...), in a few weeks once the summer vacations are generally over. As well begin discussions about next year's event. [Andreas F] to open an issue on the main repo to collect feedback about the event, for those who have something to say but will not join the meeting.
 - PR Reviews "load sharing": Discussion about how some other projects have a structured way to on-board contributors, making them feel welcome, and so increasing the odds that they'll contribute more in the future. Helping with PR reviews is one potential thing some could do, if we successfully . 
   - make contributors that we think have good potential members of the org, so they have the associated "badge" in their GH profile. __Can we do that, through a bugzilla, once the repo is moved under Eclipse Foundation control? It might look like a Foundation endorsement? It might be ok to just make them part of the `theia-ide` org even after the main repo's move.__
   - [Anton] to update project's CONTRIBUTING.md file to generally encourage participation in PR reviews, validation of PRs. 

# Minutes, 2019-07-30
 - Anton: conventional commits: https://github.com/theia-ide/theia/pull/5616#discussion_r308229747
   - Maybe we could try this first on one of our smaller repos, like `theia-ide/theia-apps`. The CI in that repo is quite intense, with many Docker images to build/publish. With contentional commits, there may be an opportunity to be smart about which image(s) to run CI on, depending on which part(s) a PR touches. e.g. if a commit only touches one specific image and it's tagged in a standard way, we could be smart in the Travis config and perhaps only build/test/publish that image.
 - Anton: confusion about code-ownership: https://github.com/theia-ide/theia/pull/5791#issuecomment-514990903
 - PR Reviews: There was a discussion about having a fairer distribution of effort wr to doing PR reviews. ATM and for a while, TypeFox has arguably contributed to reviews more than their fair share, and there is a concern that Anton is becoming the default reviewer for the project. There is a tendency for committers to mostly review PRs from their own organizations and giving less attention to other PRs. For the good of the project, we should work to improve this. 
   - suggestion: create a GH [team](https://help.github.com/en/articles/organizing-members-into-teams) for reviews, where volunteers among the committers, willing to invest e.g. at least 2h a week, could be added. Then we could assign incoming PRs to the team. 
   - (another idea post-meeting) could we take advantage of non-committers as well? The review of a non-committer is not enough to approve a PR, but the feedback could still be valuable, and could be a good way for someone to build-up "cred" in the project, and eventually become a committer? 
 - Eclipse Foundation repo move: 
   - we [requested](https://bugs.eclipse.org/bugs/show_bug.cgi?id=549635) webmaster create new `eclipse-theia` GitHub organization, to hosts Theia-related repos. Some services, like Travis CI, share resources at the org level, so not having to share with the ~600 projects under the `eclipse` org will help.
   - next step: move some of our existing repos, from the `eclipse` org to our new one. e.g. `eclipse/theia-cpp-extension`
   - with help from webmaster, install/configure needed GH apps in new org: __Travis CI, Appveyor, GitPod__. 
     - then on the day we move the main repo, almost everything will already be ready
  - Theia `0.10.0` on track for release as part of the Foundation, end of August. 
    - re-submitted IP Log [approved](https://bugs.eclipse.org/bugs/show_bug.cgi?id=546663#c4)
    - Foundation branding [PR](https://github.com/theia-ide/theia/pull/5779) merged
    - Release review scheduled to conclude on August 7th. Then we are good for 1 year.
    - tracking bugzilla: https://bugs.eclipse.org/bugs/show_bug.cgi?id=546663

# Minutes, 2019-07-23
 - Che 7: https://github.com/theia-ide/theia/pull/5772#issuecomment-514117967
   - _Conclusion: ok for this time but in the future an alternative should be used instead of creating a product-specific branch in the main Theia repo (e.g. do it in a fork)_
 - [stale bot] we are trying it on the [theia-apps](https://github.com/theia-ide/theia-apps) repo. See current config [here](https://github.com/theia-ide/theia-apps/blob/master/.github/stale.yml)
   - each repo may need a different config. In this one both issues and PRs are covered ATM
   - created a [no-stale](https://github.com/theia-ide/theia-apps/blob/master/.github/stale.yml#L30) label and added it to the stale bot config. It can be used on issues/PRs, so that the bot will ignore them
   - To avoid a lot of issues being marked as stale very quickly, it's possible to start with one label, like `question`, and slowly add labels that the bot will handle. 
   - It's important to do a follow-through by committers to make sure that issues marked as stale really are no longer needed.
 - Theia July release, `0.9.0`: The Eclipse Foundation review will not be completed in time for Thursday July 25th. We can proceed with the release outside the Foundation or wait for the review, scheduled for August 7th. Is anyone eagerly waiting for `0.9.0`? 
   - _Conclusion: we'll release `0.9.0` as scheduled this Thursday and do `0.10.0` next month as per the Foundation process, after the release review is passed._
   - Note regarding the release review: This is a punctual problem; release reviews now only need to be done once a year, so once we pass this one, as long as we maintain good compliance with IP processes, we will not need to worry about this for a while. 
 - We were asked to do a few things before we are allowed to release as part of the Foundation: 
     - [Done] "Grant the Eclipse Webmaster (@eclipsewebmaster) administrator privileges on the Git repository;"
     - [WDYT?] "Commit to moving the repository before September 15;"
       - _No objections. Will be made easier by the offer to postpone squashing the repo's history, while the Foundation decides if this step is still required for new projects moving to the Foundation, going forward_
     - [ONGOING] "Ensure that the Git Repository conforms to all Eclipse Foundation branding guidelines; and"
       - See [PR](https://github.com/theia-ide/theia/pull/5779)
     - [DONE] Resubmit the IP Log.
   - See more details in [this](https://www.eclipse.org/lists/ecd-pmc/msg01561.html) mailing list post by Wayne


# Minutes, 2019-07-16
 - [stale bot]: ready to try it on the `theia-apps` repo: committed the [config file](https://github.com/theia-ide/theia-apps/pull/201) for [probot stale](https://probot.github.io/apps/stale/), just need to install the integration on the org and enable on this specific repo. Objections? If it works well, we can consider if we want to enable the integration on our main repo.
 - The videos for TheiaDevCon 2019 talks are now available on the `Eclipse Theia` [youtube channel](https://www.youtube.com/channel/UCXu7pV552EkR99mCzjwGvTQ/videos)
 - Theia July release, `0.9.0`: will attempt to do it under the Eclipse Foundation. Additions to the release documentation are welcome. Took inspiration from what's in CHANGELOG.md for the content of the release, but there was not much in there. 
   - [0.9.0 Release](https://projects.eclipse.org/projects/ecd.theia/releases/0.9.0)
   - [Release Review](https://projects.eclipse.org/projects/ecd.theia/reviews/0.9.0-release-review)
   - [bugzilla to track this release](https://bugs.eclipse.org/bugs/show_bug.cgi?id=546663)
 - AOB

# Minutes, 2019-07-09
 - [proposal]: It would be nice to have a [stale bot](https://github.com/apps/stale) for the GH issues with the [`question`](https://github.com/theia-ide/theia/issues?q=is%3Aopen+is%3Aissue+label%3Aquestion) label; I always feel uncomfortable when to close them. There is already a [task](https://github.com/theia-ide/theia/issues/3563) for it. (@kittaakos)
   - There were some concerns about using such a bot. e.g. we have some old issues that are still valid, and we do not want to have to comment on them frequently to keep them "alive". Also if such a bot was misbehaved or misconfigured, it could potentially close hundreds of issues that should not be closed. Only enabling the bot to close "question"-type issues, as suggested by @kittaakos above, would mitigate these potential problems. Another mitigation, suggested by Anton, would be to have a relative long delay before closing an issue, like 6 months or 1 year.
   - Vince will try the bot above on his Theia repo fork and report-back his observations
 - A committer election for Yukun Wang is ongoing. Current committers can check their email for the Eclipse Foundation notification for this election.
 - Radim Hopp (Red Hat QE lead for Eclipse Che) will present the efforts going on at Red Hat towards a UI/e2e test suite for Che, which includes Theia. What they are doing, lessons learned, etc.
   - slides [here](https://redhat.slides.com/rhopp/testing-of-eclipse-che-5?token=0ynYGk2Z#/)
   - [takeaway] it seems Cypress would not help us much vs current wdio test suite.
   - [takeaway] integration tests should cover basic scenarios, leaving exhaustive tests at the unit level
 - Paul's suggestion to do integration tests at the Theia API level: Anton has a WIP/PoC PR: [frontend api tests](https://github.com/theia-ide/theia/pull/5654) to play with the idea. Paul had a quick look and will go deeper once back from vacation in ~1 week.


# Minutes, 2019-07-02
 - Anton: ideas to improve PR review? https://github.com/theia-ide/theia/pull/5616
 - Eclipse IP / Move:
   - VS Code built-in extensions [CQ](http://dev.eclipse.org/ipzilla/show_bug.cgi?id=19512)  ( #19512) is officially approved (license_certified). 
   - __next step: do the July release as per the Eclipse Foundation process__
 - Current UI / Integration test suite, based on WDIO: what's the status of the potential replacement, based on [Cypress](https://www.cypress.io/), that is/was being looked-into by Red Hat? 

# Minutes, 2019-06-25
 - Eclipse IP / Move:
   - VS Code built-in extensions CQ: git extension's usage of LGPL-licensed `jschardet`: Gorkem presented the case to the last Eclipse Board Meeting, and it was approved (`license_certified`). So it should now be possible to have [CQ#19512](http://dev.eclipse.org/ipzilla/show_bug.cgi?id=19512) approved as well, covering usage of VS Code build-in extensions by our project as well as Che's and other Eclipse Foundation projects. For more details, here's the `jschardet` [CQ#20251](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=20251)
   - Theia main CQ [#16798](http://dev.eclipse.org/ipzilla/show_bug.cgi?id=16798): the few remaining requests from Sharon have been done. Status: `approved`.\
 - Theia `0.8.0` release tentatively on June 27th. Anything that should be included? 
   - "fix the workspace pref not being applied on change", see [#5498](https://github.com/theia-ide/theia/pull/5498) : can someone review?
 - `yarn.lock`:
   - Somewhat of an opinionated matter, but should we either remove the lock file, and/or add tests not using it?
   - Motives:
     - Lock files are only effective inside our main repo, it has _no authority_ over dependents.
     - When doing a CQ for a dependency pinned in our lock file, dependents may pull something else.
     - Lock files ensure that our CI is not failing, but why do we have a CI in the first place?
     Answer: To catch issues. What good is it if our repository is fine but dependents not?
     - Lock files are good when making an application/product, but when working on libraries (software meant for reuse) some communities recommend not using it (e.g. Python).
   - _should be discussed more widely before taking a decision to change the current setup_

# Minutes, 2019-06-18
 - Anton: get rid of Sinon see https://github.com/theia-ide/theia/issues/5429
   - There have been issues with Sinon tests because they mock internal APIs and end-up failing if the corresponding implementation changes. 
   - Avoid using Simon for new tests, limit use to public APIs. 
 - Rob: v1.0 [roadmap](https://github.com/theia-ide/theia/wiki/Roadmap)
   - Features / owners
   - Tracking using projects / issues
     - should break-down big topics to increase chances that someone will commit to them
   Documentation
     - need a mix of documenting APIs in the code with JSDoc and higher-level documents like guides
     - a blog is in the works for the Theia web site, as part of the update, ETA end of August
     - Rob had a very good list of "often asked questions" related to missing documentation
 - Eclipse IP / Move: no progress this week, Marc busy with internal tasks
 - Next week's meeting
   - There is a Che face-to-face, so attendance from Red Hat could be low
   - Anton on Vacation next week
   - Montreal contributors are off on June 24th and July 1st

# Minutes, 2019-06-11
 - QA for PRs: 
   - more focus on "testing before merging". Automated tests do not help that much for new features. 
   - for submission of "core" contributions, e.g. that affect architecture, please make sure to involve the right people and only merge after they give the "OK". 
   - in the future, if a PR causes serious issues after merge, we have the option of reverting the commit(s) and ask the submitter to work on it some more, fix issues. It's suggested that a if it takes more than 2 days of work to fix, or if submitter can't work on it right away, reverting would be a good option. 
   - Maybe the Red Hat QA team could help as well with PR testing? 
 - We have 3 new commiters: Igor Vinokur, Oleksii Kurinnyi and Roman Nikitenko.
 - [git] Anton is working on a PR, aiming to fix ~10 git issues: [rework scm, recover git extension](https://github.com/theia-ide/theia/pull/5416). Will need community help to review/test. 
 - Eclipse IP / Move:
   - libffmpeg proprietary codecs: need to wrap-up a few things at Board request [CQ #19939](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19939)
   - Git VS Code built-in extension LGPL dependency: Sharon [suggests](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19512#c15) we can go ahead and ask the Eclipse Board for an exception. Will need to open a CQ for the dependency (jschardet) and provide justifications. 
      - "Regarding jschardet, we have confirmed VS Code has a strong and unavoidable requirement for the jschardet dependency." - I think someone was looking-into replacing `jschardet`: should we instead do as Sharon suggests and and ask for an exception? Too late for June, so we can aim for July.
 - TheiaDevCon: quick impressions? 
   - overall positive comments from committers that attended. Surprising good turnout, with diversity of companies, specially when taking into account that we were late in organizing the event and that there was almost no marketing or publicity done.
 - Theia 1.0 
   - Rob will create a wiki where we can document what we would each want done before "1.0". 
   - We will be looking for ideas but as well for people/companies to commit to doing some part of that work.
   - The move to the Eclipse Foundation is one such prerequisite, mentioned at TheiaDevCon. Looks good to complete it this summer.
 - The [call for papers](https://www.eclipsecon.org/europe2019/cfp) for [eclipsecon Europe 2019](https://www.eclipsecon.org/europe2019) is open until July 15th. Early bird starts on July 1st.


# Minutes, 2019-06-04
 - no meeting today, as a large portion of contributors are at TheiaDevCon.

# Minutes, 2019-05-28
 - Eclipse IP / Move: 
   - Electron proprietary codec in `libffmpeg` issue: The measures we have taken to make sure we do not distribute the version of `libffmpeg` that has proprietary codecs have been presented to the Eclipse Board. I understand that they accepted our library replacement strategy. I was asked by Sharon to open a new CQ for this and describe what we have done. Here it is: [CQ #19939](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19939)
   - Akos and Alex are helping close the couple of remaining small IP issues, from our main/initial [Theia CQ](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=16798#c19). 
   - along with resolving the `libffmpeg` problem, it's looking good to finalize the move to the Eclipse Foundation in time for next month's release, baring new surprises. 
 - Electron long startup time: we (Ericsson) have noticed that Theia Electron applications take longer to start vs browser applications. We would like to improve on that. See the following issue where we can discuss this: [#5284](https://github.com/theia-ide/theia/issues/5284)


# Minutes, 2019-05-21
 - Welcome to newly elected committer Thomas Mäder!
 - Eclipse IP / Move: 
    - [Electron] proprietary codecs in `libffmpeg`: we have provided the details to the Eclipse Foundation Board, of our proposed solution to avoid distributing the version of `libffmpeg` that has proprietary codecs. IIUC this will be presented at the May Board meeting (this week?). 
 - Release of Theia `0.7.0` tentatively scheduled for Thursday next week (May 30th).


# Minutes, 2019-05-14
 - New committer nominations coming soon from Red Hat (Thomas, ...)
 - (Ericsson) a new coop student joined our Theia team for the summer (at least): Naxin. He has started to ramp-up and work on a few PRs
 - Bugfix release `0.6.1` published last week, containing this [fix](https://github.com/theia-ide/theia/commit/15eb077b1e6bbb0a4060b8ac402a2a447d7825ae), on top of `0.6.0`. The fix is also in master, and will be automatically included in `0.7.0`.
 - Eclipse IP / Move: 
   - Electron proprietary codec in `libffmpeg` issue: With Gorkem's help, we will present to the Eclipse Board our solution to exclude the version of `libffmpeg` that contains proprietary codecs, in development and in eventual application packagings. 
   - Next IP issue to tackle: LGPL-licensed library pulled as dependency by built-in VS Code git extension: [CQ 19512](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19512). Shall we ask the Eclipse Board for an exception? Can we live without this extension and keep using Theia's version? 

# Minutes, 2019-05-07
 - no meeting this week. see: https://spectrum.chat/theia/dev/may-7th-dev-meeting~71d2172c-a10f-407a-958f-429e8b695605

# Minutes, 2019-04-30
 - Code Freeze (topic suggested by Anton)
   - we do not have a pre-release code-freeze ATM, though individual committers can use their judgement as to whether it's risky to merge a given patch shortly before a release, and if so decide to postpone until the release is done.
 - `0.6.0` release: later today, afternoon Montreal time.
   - We wanted to release using the Eclipse process, but will not be able-to this month - see below.
 - Eclipse IP / Move: 
   - Electron IP clearing: our recent switch to Electron 3.x has triggered an investigation by the Eclipse board. They asked for some re-assurances that the Electron-bundled `libffmpeg` shared/dynamic library does not contain proprietary codecs, subject to patents. We were asked to help making that determination as well as to help find a way to test for this in the future. 
   - We have been able to confirm that `libffmpeg` does indeed contain such proprietary codecs, such as `H.264`. This is also true for Electron 2.x, so going back would not help.
   - The Electron project has been asked about this in the past. They do provide a download for a standalone `libffmpeg` in which the proprietary codecs are not present. But so far no obvious way to replace the default version of the library with the wanted one. 
   - Until this is addressed, Theia can't be "IP certified" and so we can't technically release, under the Foundation. 
   - After discussion with Sharon and Wayne, we can for this month, release like we had been doing so far, outside the Foundation. In the meantime the investigation continues. 
   - This needs to be fixed somehow, before we move the repo, or we risk not being able to release.

# Minutes, 2019-04-23
 - `0.6.0` release: I (Marc) started with the [paperwork](https://projects.eclipse.org/projects/ecd.theia/releases/0.6.0) too late for our usual "last Thursday of the month" release. Aiming for Tuesday April 30th instead, though I had to set May 1st as the official date for the tool to accept (1 week hardcoded period for release reviews).
   - Bugzilla to track the release: [here](https://bugs.eclipse.org/bugs/show_bug.cgi?id=546663)
 - Eclipse IP / Move: 
   - [CQ #19512](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19512), about confirming license compatibility for our [built-in VS Code extensions](https://github.com/theia-ide/vscode-builtin-extensions): I received no feedback from Red Hat about the preferred way forward. Technically this CQ does not need to be resolved immediately or before the monthly release since this content is not yet used. We can put it on ice until it's needed by someone. 
   - Reminder:  `New or updated 3rd party production dependencies`: we no longer need CQs for most cases, but there is still an analysis to be done. Please ping me (`@marcdumais-work`) in the PR and wait for feedback before merging (should not delay for long vs a CQ).

# Minutes, 2019-04-16
 - Eclipse IP / Move:
   - New development about [CQ #19512](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19512), about confirming license compatibility for our [built-in VS Code extensions](https://github.com/theia-ide/vscode-builtin-extensions): we noticed an LGPL-licensed library is used as a dev-dependency by the [built-in git VS Code](https://www.npmjs.com/package/@theia/vscode-builtin-git) extension. So this CQ back to being under analysis. More related info [here](https://github.com/theia-ide/theia/issues/3956#issuecomment-481786164) and below.
     - We do not, at this time, reference these built-in extensions from the Theia repo, so this does not yet affect our project. However it will affects Che and potentially other projects under the Foundation, that will need the built-in extensions to be `license_certified` before they are allowed to use them. So it would be good to have someone from Red Hat be involved as well.
   - new Foundation-proposed process for `License Certification` of `production dependencies`: I (Marc) had a hands-on session with Sharon about using the [ClearlyDefined web tool](https://clearlydefined.io/workspace) to do our own License Certification. It's relatively quick and painless, and in case of doubt we can ask for help. 
      - The idea is that we would use this tool, whenever we have a new or updated production dependency, to try and catch suspicious licenses being pulled-in. One week before a release, we would fill-in the Foundation's "paperwork" and they would also check for anything we missed.
      - Hopefully they have time to finish their checks before the release date, but if not we can still proceed, but with the (small, managed) risk of needing to take action if we missed something.
      - `I think it would be good to have a volunteer or two, from the group of committers, that can ramp-up about this tool/process, with my help, so that I do not become the bottleneck. Maybe Florent would be a good candidate?` 
        - `Florent and Sven volunteered!`
   - The move of our main repo to an Eclipse-Foundation controlled GH Org: was briefly discussed with Sharon and Wayne. We can go ahead when we want, but we should give a bit of a heads-up to the repo's users, that will need to take action after the move (new repo with all new SHAs). We should also confirm before that we are satisfied that the new License Certification process is good/light enough not to be an huge impediment. Shall we go ahead? Maybe "soak" the new process for this month first?
     - no objection to the plan to try the new "self-license-certification" process for a month or so and schedule the move soon after the May release.
     - Q: why do we need to collapse the repo's history when moving to the Foundation? A: (Marc's interpretation) The Foundation analysed our repo at a specific point (tag: eclipse_initial). There might be some unwanted content/licenses before that point and so it would be a risk to keep that history. The "collapse" will affect the commits from the initial one in the repo up-until the commit with `eclipse_initial` tag: all of these will be squashed into a single commit. Every commit after that point will be kept but will change SHA.
     - more details [here](https://wiki.eclipse.org/Social_Coding/Hosting_a_Project_at_GitHub#Collapsing_History) and [here](https://wiki.eclipse.org/GitHub)


# Minutes, 2019-04-09
note: the meeting is now at 2PM UTC

- Uni Sayo has been elected as committer!
- Eclipse IP / Move:
  - [CQ #19512](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19512), about confirming license compatibility for our [built-in VS Code extensions](https://github.com/theia-ide/vscode-builtin-extensions), is `license_certified`.
  - Here is the new high-level approach, proposed by the Foundation, on how to deal with IP clearance for our project. The interesting change is for the non-modified Third-Party dependencies: [ECD Theia Intellectual Property Clearance Approach (Experimental)](https://github.com/theia-ide/theia/wiki/Registering-CQs#ecd-theia-intellectual-property-clearance-approach-experimental). 



# Minutes, 2019-04-02
 - Meeting time: [We propose to switch to 2PM UTC starting next week](https://github.com/theia-ide/theia/issues/4786), until October/November when we switch back to "normal time".
 - Announced the [Call for content](https://spectrum.chat/theia/theiadevcon/call-for-content~833e2d9c-5a92-42b2-ab46-63b33dfc443d) for the upcoming Theia Developer Conference
 - Eclipse Foundation move / IP: We received the Eclipse Foundation proposal to lower our project's time spent on registering CQs for production NPM dependencies: "ECD Theia Intellectual Property Clearance Approach (Experimental)". 
   - In short is seems to suggest that we would analyse new/updated 3rd party dependencies ourselves, using suggested tools and the Foundation's acceptable licenses white-list. 
   - CQs for things other than 3rd party dependencies are un-affected. i.e. Still need CQs for e.g. external contribution >= 1000 LoC, for copied code from another project, ...
   - I am giving the suggested tools a try; will report back and update our related [wiki](https://github.com/theia-ide/theia/wiki/Registering-CQs) page. 
 - CQs for built-in VS Code extensions? (Anton, Florent, Thomas). [Issue](https://github.com/theia-ide/theia/issues/3956)
   - Thomas confirms this is time-critical for Red Hat; CQs can take a while to sort-out, so it would be better not to wait too much
 - ...

# Minutes, 2019-03-26
note: Until the end of the month, the meetings will be 1h later than usual in North America (we went to daylight saving before Europe). 

 - Anton: simplify API docs generation
 - Anton: not clear how to CQ prod dependencies, see https://github.com/theia-ide/theia/pull/4680#issuecomment-476174121
 - Eclipse Foundation move / IP: 
   - Electron [CQ #19253](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19253): license_certified! As we had noticed, Electron was already granted an exception by the Eclipse Foundation board a while ago, which is now extended to Theia as well.
   - NPM production dependencies [CQ #18717](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=18717): Progressing. A few more false-positives were found; responded this morning. Hopefully on the verge of being license_certified.
 - Next release on Thursday, March 28th.  


# Minutes, 2019-03-19
note: Until the end of the month, the meetings will be 1h later than usual in North America (we went to daylight saving before Europe). 

 - Eclipse Foundation move / IP: 
   - Electron LGPL content: We were asked to create a separate CQ for Electron and provide some basic information about its usefulness in Theia. We will go forward to ask the Eclipse Foundation board to approve our continuying usage of Electron. See: [spectrum discussion](https://spectrum.chat/theia/dev/cq-issue-lgpl-content-distributed-with-electron~65c94009-dd54-44f2-9811-2dd04d5ffd83) and new [CQ](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=19253)
   - CQs recently approved: [18523](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=18523), [18336](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=18336)


# Minutes, 2019-03-12
note: from this week until the end of the month, the meetings will be 1h later than usual in North America (we went to daylight saving time last weekend). 

 - Eclipse Foundation move / IP: 
   - new issue with NPM production dependencies CQ: some LGPL content is downloaded by the `electron` package during post-install. We will ask the board for an exception, if necessary, so we can continue to use Electron. More details on [spectrum](https://spectrum.chat/theia/dev/cq-issue-lgpl-content-distributed-with-electron~65c94009-dd54-44f2-9811-2dd04d5ffd83)
   - a few of our pending CQs were recently approved: [18334](http://dev.eclipse.org/ipzilla/show_bug.cgi?id=18334), [](), [18337](http://dev.eclipse.org/ipzilla/show_bug.cgi?id=18337), [18454](http://dev.eclipse.org/ipzilla/show_bug.cgi?id=18454), [18832](http://dev.eclipse.org/ipzilla/show_bug.cgi?id=18832)


# Minutes, 2019-03-05
 - Eclipse Foundation move / IP: 
   - Latest news from Sharon about "NPM Technology and IP Clearance": `How can we handle IP Requests in the ever changing NPM world in order to ensure license compliance while Eclipse projects can continue to develop?  @Gorkem Ercan we do have something in mind which is very similar to what you have suggested!  More to come on this soon.`
     - for reference, here is Gorkem's suggestion: `would it be possible for us to submit a single update for the dependency version updates periodically for instance quarterly? And submit CQ for new dependencies only. `
   - "pilot" about using `package-lock.json` when opening `npm production dependencies` CQs: we are trying tool [synp](https://www.npmjs.com/package/synp) to translate `yarn.lock` to `package-lock.json`. Submitted a couple of such translated files for 2 of our repos. Waiting for Foundation analysis. If deemed successful, we would no longer need to attach the zip containing our `node_modules` folder and could instead attach `package-lock.json`.
 - ...

# Minutes, 2019-02-26
 - 0.4.0 release this Thursday, with some breaking changes. See CHANGELOG.md for more details.
 - Eclipse Foundation move: NPM [CQ](http://dev.eclipse.org/ipzilla/show_bug.cgi?id=18717) is unblocked, now that the GPL-licensed dependency was removed (thanks Akos). CQ still being analysed. 
 - What's going-on with the Theia Developers Conference? No recent updates on [spectrum](https://spectrum.chat/theia/theiadevcon/theia-developer-conference-april-9-11-2019-ericsson-stockholm~cff4efd8-80d2-4a93-94b3-063914b4446b.)

# Minutes, 2019-02-19
 - Eclipse Foundation move: no progress, we are still blocked updating PR to remove dependency to GPL content, to be able to progress with [CQ 18717](http://dev.eclipse.org/ipzilla/show_bug.cgi?id=18717) .
 - Florent: Travis CI is red (see https://github.com/theia-ide/theia/issues/4371)
 - ...

# Minutes, 2019-02-12
 - Migration to VS Code built-in extension: Che would like to have separately downloadable components for extensions with installable prerequisites.
 - Rob: Move to Electron 3.0
 - Rob: dugite embedded git licence concerns
 - Eclipse Foundation move / IP process: Not much news. Latest: "we want to be able to provide a solution for Node/Electron/NPM and agile development and we are currently investigating a variety of solutions". 

# Agenda, 2019-02-05
 - Reminder for all committers and contributors: if not already done, sign the updated ECA. Go to your Eclipse profile, then to the "Eclipse Contributor Agreement" tab. Heads-up: we will need to watch-out, during code reviews, for expired ECA from committers and frequent contributors. (From memory, I think the deadline to re-sign the ECA is March 1st 2019 - since I have re-signed, the date is no longer displayed)
 - Eclipse Foundation move / CQ handling: 
   - Eclipse Foundation has nothing to share yet, about their reflection on streamlining the IP process, for projects such as Theia. 
   - Our latest ["npm production dependencies CQ"](http://dev.eclipse.org/ipzilla/show_bug.cgi?id=18717) is currently blocked in analysis because some GPL-license files were detected by the Foundation's scanning tool, in a dependency of one of Theia's production dependency. It turns-out that the GPL-licensed files are part of a git bundle, downloaded in post-install step for the `dugite` npm module. In this case we do not think that this bundling constitutes "linking" in the GPL sense, so there is no apparent risk of "GPL contagion" to the Theia code. However we do distribute this git bundle, since it's a automatic/mandatory download for users of our git extension. According to the info we have, any distribution of GPL-licensed content requires board approval, which could take a while. Alternatively we can make it so we do not distribute this GPL content. 
 - Nominated Vincent Fugnitto as a committer

# Minutes, 2019-01-29
- Florent: code formatting rules (enforcer ?)
Many PR have slight changes around code format, like spaces around brackets, on imports, etc and many users are changing it so it is creating unwanted code changes on PR (option to be hidden but changes are still there). Could we use some code formatter at build time to make code consistent across all people / editors ?
   - https://github.com/google/ts-style
   - https://github.com/vvakame/typescript-formatter
   - other idea ?
  - Update: typescript-formatter looks promising. It seems to be able to use our existing tslint config. And could be called from a pre-commit hook so that we get the project's formatting applied no matter what editor/IDE is used.

- Eclipse Foundation move / CQ handling: 
  - No news yet from the Foundation about a way forward. 
  - CQ [#18717](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=18717): Opened 2 weeks ago. Had to be updated a couple of times following more NPM dependency changes. Multiple PRs now waiting for this CQ's approval before they can be "legally" merged. Gorkem and Marc have followed-up with Foundation.
- Florent: @vince-fugnitto committer election ?

# Minutes, 2019-01-22
- Anton: automated end-to-end testing, how? when?
- Anton: documenting URI usage, in coding guidelines? docs?
- 0.3.19 release today? Everything good for ARM? 
- Eclipse Foundation move / CQ handling
  - I had the meeting last week with Sharon and Wayne of the Eclipse Foundation to discuss the way forward. They clarified one important aspect: contrary to our latest theory, publishing "latest" to NPM, as we currently do monthly, does count as an Eclipse release, with everything this entails, IP-wise. Our "next" builds can fall under the ["nightly and integration builds"](https://www.eclipse.org/projects/dev_process/#6_4_Releases) exception, and so would not require IP certification. However no Eclipse project is allowed to consume such non-official builds. So IIUC, once we move the repo, we will need to be IP certified before we can do the monthly releases. 
  - About the way forward, on how to handle our new/updated production NPM dependencies: Sharon and Wayne asked some questions related to our project, to try to understand the challenges we face in this area. They will take this information to drive internal discussions, and to come-back with a proposed way forward, ETA beginning of ~next~ this week (has not happened yet).
  - In the meantime: I suggest that we follow the current suggested process as best we can. This will help show its limitations. The bottleneck is our production NPM dependencies, that we were told requires an "overall" CQ for any change (add new dep, new version of existing dep), in which we attach the whole set of such dependencies and their own recursive dependencies, so they can be analysed as a whole. We should wait for the CQ to be approved or to be given "check-in" permission at least, before merging. 
- Longstanding [nsfw memory leak](https://github.com/Axosoft/nsfw/issues/48) has been fixed upstream. When there's a new release, we should pick it up ASAP.
- ...

# Agenda, 2019-01-15
- Eclipse Foundation Move / IP issues: 
  - Discussion started with Gunnar, to confirm our npm prerequisite dependencies are correctly identified. Update: We confirmed that our production npm dependencies are "prereq", according to the Eclipse Foundation definition. With that confirmed, the Foundation has discussed about adapting their process to make it easier for project like ours to respect the IP process. A meeting is scheduled later today so we can learn about the proposed changes.
  - I will register a new CQ to cover all our npm production dependencies, as they are today (the previous one was from ~6 months ago and many things have changed). Assuming we can find an efficient way to keep these dependencies up-to-date as they evolve, CQ-wise, we should be good-to-go. 
  - See this [PR comment](https://github.com/theia-ide/theia/pull/4065#issuecomment-454372231) for more details
- Anton: usage `Logger` over `console` in Theia repo - motivated by https://github.com/theia-ide/theia/pull/4049#discussion_r247438908
  - Add a logging namespace to be imported, basically doing the same thing as the `console` namespace. This avoids the DI overhead, we just need to import it. Add a tslint rule printing warnings when `console` is used (to allow people building with debug traces that should be removed?)
- Anton: Should we update major version for breaking changes? - https://github.com/theia-ide/theia/issues/4034#issuecomment-454099723
  - will discuss this in the linked issue 
- Anton: When prefixing properties with `_` is allowed?
- Rob: Theia release next week pending debug fixes?
  - We plan do the monthly release a bit early this month, tentatively on Jan 22nd. Will sync-up on spectrum to coordinate.


# Agenda, 2019-01-08
- no meeting held

# Minutes, 2018-12-18
- Anyone needs a release this week/month? Please ask for it on [Spectrum](https://spectrum.chat/?t=e3a13c49-dc03-4e13-9e60-83a20a493fc1) ASAP.
- Simon Marchi has been voted committer on the project!
- Next dev meeting on January 8th? 
- Eclipse Foundation Move / IP issues
  - [Marc D] had a talk with Sharon from the Foundation. TL;DR: as suspected we in principle need approval through CQ for any new or updated version, of any our ["prereq"](https://www.eclipse.org/projects/handbook/#ip-third-party-prereq) dependencies. It's suggested that we have one CQ (per repo?) for all our npm "prereq" dependencies, in which we attach the whole recursive dependency tree (i.e. node_module folder(s) containing production dependencies, rather than opening a new CQ per individual dependency. (non-npm dependencies should have one CQ each).
    - Sharon suggested we ask our project mentor (Gunnar Wagenknecht) to validate our theory of what our "prereq" dependencies are, and work from there. I have reached-out to Gunnar by email, explaining the situation and asking for his help. 
    - If/when we confirm with Gunnar that we have more-or-less correctly identified our "prereq" dependencies, Sharon will have an internal discussion about how to make it viable for us to report/maintain our list up-to-date, without impacting our work too much (or the Foundation's limited resources). If/how we can continue to use version ranges, for npm dependencies, will be one aspect considered.
      - -> IMHO some form of automated npm dependencies license compatibility check, done as part of CI for PRs, would be the way to go. If it finds a new or updated dependency, that's suspicious from a license PoV, maybe then the check would fail, merging would be denied and a CQ would be required. Else you'd get immediate merge permission without further action. 

# Minutes, 2018-12-11
 - Florent: CQs on new dependencies introduced in codebase (I saw like for example new Xterm, new electron but no CQs https://dev.eclipse.org/ipzilla/query.cgi)
 - Florent: E2E tests 
 - Committer election ongoing for 3 contributors: Anatolii Bazko, Vitaliy Guliy and Simon Marchi. 
 - Eclipse Foundation move: the following new items could push-back our repo's move after the holidays, unless resolved in the next few days: 
    - Following expressed concern over one of our npm dependency having potentially GPL code, we opened a [CQ](http://dev.eclipse.org/ipzilla/show_bug.cgi?id=18491) to confirm if it's ok to use `node-origuma`. Analysis by the Foundation is ongoing.
    - It was brought-up, on a PR, that we have no process to deal with new or updated production npm dependencies. It may be necessary to register CQs for these also, not just when we copy code. I have asked clarifications from the Foundation about this. If it's required, we may need to register CQs for all new/modified such dependencies, since the initial contribution scan from the summer.


# Minutes, 2018-12-04
### Communication and decision making.

We agreed on taking the following actions before starting to work on something:
 - searching / creating an issue and assign it
 - reach out to potentially interested people though gitter or otherwise

### Using Electron 3 - is it possible to keep Node.js 8 as the baseline? 

We agreed on the following [here](https://github.com/theia-ide/theia/issues/3693#issuecomment-444151656).

### API deprecation
  - What should be considered stable API?
  - When to remove deprecated API? right before 1.0.0?

We agreed not breaking API but use a deprecation strategy where deprecated API is availbale at least for one release-cycle.

### Move some packages from main repository (not `core packages`) to external repositories. cpp, java*, json, debug-nodejs, python, typescript ?

We agreed on keeping everything that is used to develop Theia itself (typescript, json, nodejs debug).
Other language features should move to separate repositories. We will eventually be able to reuse the VS Code extensions. Florent and Thomas said it is a couple of weeks away.

### The plug-in extension doesn't work on Electron
[`named: Symbol(extPluginApi)`](https://github.com/theia-ide/theia/issues/3651) and [`Cannot find a service for the path: /services/plugin-ext`](https://github.com/theia-ide/theia/issues/2210) issues in the electron example. 

Decision: we [disable the plug-in extension in the electron example](https://github.com/theia-ide/theia/issues/3723), and we re-enable it once we have verified it works.

### Eclipse move / IP scan update: CQs status: we have permission to "check-in" for all pending CQs! Theia repo move can proceed!
   - [vs code](https://github.com/theia-ide/theia/issues/3182#issuecomment-439467567): awaiting_analysis, permission to checkin under parallel IP process
   - [wjordan/browser-path](https://github.com/theia-ide/theia/issues/3182#issuecomment-441299303): awaiting_analysis, permission to checkin under parallel IP process
   - [Microsoft/vscode-debugadapter-node](https://github.com/theia-ide/theia/issues/3182#issuecomment-441299602): awaiting_analysis, permission to checkin under parallel IP process
    - [TypeFox/monaco-languageclient](https://github.com/theia-ide/theia/issues/3182#issuecomment-441299816): License_certified
   - [desktop/dugite](https://github.com/theia-ide/theia/issues/3182#issuecomment-441300047): awaiting_analysis, permission to checkin under parallel IP process
   - [textmate/tcl.tmbundle](https://github.com/theia-ide/theia/issues/3182#issuecomment-441300272): awaiting_analysis, permission to checkin under parallel IP process

# Minutes, 2018-11-27
 - Welcome to our new [Eclipse Theia committer](https://projects.eclipse.org/projects/ecd.theia/elections/election-casey-flynn-committer-eclipse-theia): Casey Flynn !!!
 - Eclipse move / IP scan update: CQs registered for all 3rd party content found. See details of content covered in links below:
   - [vs code](https://github.com/theia-ide/theia/issues/3182#issuecomment-439467567)
   - [wjordan/browser-path](https://github.com/theia-ide/theia/issues/3182#issuecomment-441299303)
   - [Microsoft/vscode-debugadapter-node](https://github.com/theia-ide/theia/issues/3182#issuecomment-441299602) 
   - [TypeFox/monaco-languageclient](https://github.com/theia-ide/theia/issues/3182#issuecomment-441299816)
   - [desktop/dugite](https://github.com/theia-ide/theia/issues/3182#issuecomment-441300047)
   - [textmate/tcl.tmbundle](https://github.com/theia-ide/theia/issues/3182#issuecomment-441300272)
 - Theia 0.3.17 release, tentatively this Thursday Nov 29th
   - Sven proposed that a pre-release testing activity occur before our releases. He will share generic portions of a test document, originally made for Gitpod.
   - (for later) we can consider e.g. if we want pre-release code-freeze, branching-off, etc... 


# Minutes, 2018-11-20
 - Eclipse move / IP scan update: 
   - A [CQ](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=18227) for 3rd party copied code for vscode upstream project registered. See this [post](https://github.com/theia-ide/theia/issues/3182#issuecomment-439467567) to see the list of covered files. 
   - A few more CQs are to be opened, for files copied from other upstream projects. In progress...

# Minutes, 2018-11-13
 - Eclipse move / IP scan update
 - Multi-root workspaces: keep preference, with feature disabled by default (Liang) ? 

# Minutes, 2018-11-06
 - publishing Theia Plug-in API typedoc (Florent)
 - Eclipse move / IP scan update

# Minutes, 2018-10-30
 - Eclipse Foundation Legal IP Process - compliance refresher: among other things, we need to register CQs for any inclusion of 3rd party code, in Theia. This should be checked-for during reviews, and merging such contributions should be delayed until the corresponding CQ(s) is/are approved. [Here's](https://www.eclipse.org/legal/EclipseLegalProcessPoster.pdf) a poster that guides a committer through the "Legal IP Process"
   - I did an md5 checksum comparison between Theia and VS Code repos, and found more of our files were copied verbatim from vscode. The bulk are icons (.svg) and textmate grammars. Looking into using an internal scanning tool that should be better at finding files or snippets that were copied from elsewhere. 
   - All such "violations" of the Eclipse IP process will need to be resolved (CQs approved) before we can check-in that code in our new repo. So this delays the repo move. So far we have ~60 new files that will require to be covered by one or more CQs.

# Minutes, 2018-10-23
 - no meeting held. Some updates anyway:
 - Eclipse Foundation move: see update at top [here](https://github.com/theia-ide/theia/issues/3182)
 - Tentative Theia 0.3.16 release on Thursday, afternoon Montreal time. 

# Minutes, 2018-10-16
 - Eclipse Foundation move: Details documented in GH issue: https://github.com/theia-ide/theia/issues/3182
   - `Please have a look at the issue above and raise any objection or concerns ASAP.`
   - When? Last week of October? somewhere in Oct [29, 30, 31st]? Objections?
   - [Post-move] Will ask for a IP scan by the Eclipse Foundation, to catch 3rd party code introduced after the initial contribution, without registering proper CQs. Going forward these should be catched during code reviews, and the CQ should be obtained before merging the PR.
   - [Post-move] There is probably a need for the Eclipse Foundation to periodically scan, for potential node-dependencies (non-dev) license incompatibility. When to do this exactly is TBD. Maybe before each release? (note: done once ~2 months ago, using node dependencies from master at that time).
   - [Post-move] What do users need to do after the move?
     - for a normal user, cloning a fresh copy of the repo after the move, would be simplest.
     - for contributors that have PRs and side branches they want to keep, I think it's possible to fetch all new repo's commits in the current local repo and use cherry-pick between old and new branches (making sure the base is the same, so it applies correctly). For PRs created before the move, that are made from a branch in local repo, it might be necessary to re-create the branch locally on the new repo, and push that branch to the new main GH repo. 

# Minutes, 2018-10-09
 - no meeting held

# Minutes, 2018-10-02
 - State of debugging support. How to move forward? Hold meeting on Friday Oct 5th.
 - Eclipse Foundation move update: need to check with Eclipse Foundation if they have the resources to help the move just before / during EclipseCon. Else we can postpone after. Will open Theia issue to track.

# Minutes, 2018-09-25
 - Need for non-UI end-to-end testing (simark), https://github.com/theia-ide/theia/issues/2919
Simon is going to try something out. Sven to lookup a framework.
 - Theia 1.0 Plans
Rob asked for Theia 1.0 plans. Expected something fro end of October (EclipseCon).
Probably too soon, but we want to start the process of discussing what a 1.0 release means and how we can get there.
Rob to create an epic ticket.
 - Build per commit, rather than per PR (simark)
Simon wants to use `git bisect` and is afraid that he will run into false-positives if we don't enforce testing against each commit. 
Sven's concern is longer build times. Rob said most CI tools would cancel running builds on new commits.

 - Heads-up: Theia 0.3.15 release scheduled for this Thursday, September 27th, afternoon Canada time.
 - Eclipse Foundation update: (Marc) busy on other things, no significant progress in last week. Next push after this week's release. 

# Minutes, 2018-09-18
 - Eclipse Foundation update: CQ #17349 is "License_certified". That was the last registered CQ we have ATM. 
 - Running Electron version of Theia, connecting to a remote backend [PR](https://github.com/theia-ide/theia/pull/2340): TypeFox tentatively interested in this feature, but may not immediately have the bandwidth to continue the review. 

# Minutes, 2018-09-11
 - no meeting held.
 - Eclipse Foundation update: no news - Eclipse Foundation IP Team resource was OOO last week.

# Minutes, 2018-09-04
 - Eclipse Foundation update: npm dependencies [CQ](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=17349) still being analysed by the Foundation. We provided a new dependencies zip attachment that excludes ```dev-dependencies```, that we do not distribute. 
 - Note: we need to be careful about introducing 3rd party code in Theia. We have opened CQs for such things, up-to the "initial contribution" commit on June 22nd. If/when we add additional 3rd party content, new CQs will be required. 

# Minutes, 2018-08-28
 - 0.3.14 release this Thursday (30.08.2018)
 - Eclipse Foundation update:
   - 3rd party dependency CQs
     - vscode: [resolved - license_certified](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=17011)
     - webdriverio: [resolved - license_certified](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=17012)
     - monaco-typescript: [resolved - license_certified](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=17013)
     - (new CQ) npm dependencies: [ongoing](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=17349)

# Minutes, 2018-08-21
 - Get rid of `ts-node`: https://github.com/theia-ide/theia/pull/2563
 Nobody objected generally, Akos said he would like to be able to easily launch a single test from within VS Code (commented on the PR).

# Minutes, 2018-08-14
 - Postponed to next week.

# Minutes, 2018-08-07
 - Nothing to discuss. Meeting was skipped.

# Minutes, 2018-07-31
 - Eclipse Foundation update: Registered CQs ([1](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=17011), [2](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=17012) and [3](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=17013)) for the Theia files that contain 3rd party content (1 CQ per upstream project). A first analysis pass has been done with automated tools, which seems to give strange results. We were advised to wait for assistance from the IP team. See this branch for the commits that map to the CQs: https://github.com/theia-ide/theia/commits/eclipse_foundation_submission 
 - How to (automatically) validate the ECA for the PRs? Once we move under the Eclipse GH org, Eclipse will setup webhooks ip-validation checks like https://dev.eclipse.org/eclipse-webhook/services/status_details.php?id=5b602ddee1aef
 - Multi-root workspaces PR: it would be valuable to have vscode compatibility for the workspace description. i.e. be able to load and save in the vscode workspace file format.

# Minutes, 2018-07-24
 - Eclipse Foundation update: modified (with 3rd party code removed) initial submission was accepted. All removed files with 3rd party content are from 3 upstream projects: vscode, monaco-typescript and webdriverio. Registered a CQ for each. See this branch: https://github.com/theia-ide/theia/commits/eclipse_foundation_submission
 - tslint proposed new rule: Enable trailing-comma  (https://github.com/theia-ide/theia/pull/2407) : no one present seems to have a strong opinion, for or against, this new rule. There are mild advantages and also mild inconvenient to it. 

# Minutes, 2018-07-10
 - Eclipse Foundation update: Marc will take-over providing a submission where 3rd party dependencies are removed. Next step then is requesting permission for each dependency with CQs. Will do what's possible this week, continue after 1w vacation. 
 - vacations: Sven and Marc will both be on vacation next week. If there is something needed that requires a project lead approval, please do it this week. e.g. new git repo created under the Eclipse GH org.


# Minutes, 2018-07-03
 - Eclipse Foundation update: we were asked to remove external content from the initial submission. It's not clear if, for a [Type A](https://waynebeaton.wordpress.com/2017/01/16/eclipse-infrastructure-support-for-ip-due-due-diligence-type/) project such as Theia, we will need to submit CQs for these. TypeFox will take care of this.
 - quick demo of (multi-root workspaces PR)[https://github.com/theia-ide/theia/pull/2117]. The UI for this feature are hidden by default, and has to be enabled through a preference: ```workspace.supportMultiRootWorkspace = true```
 - Today: Virtual Eclipse Community Meetup: Eclipse Theia (https://www.youtube.com/watch?v=h1cLiPE-Yno)
 - TextMate coloring: Sven has been adding support for the main languages we support in Theia (Java, C++, Pythin, ...). Covered as well are some small "languages" such as json, yaml and html. Paul mentioned that a bundle exists that permit installing in one step a great number of TextMate grammars, name something like "monaco-textmate-grammars". Maybe this one? : https://www.npmjs.com/package/monaco-textmate-languages


# Minutes, 2018-06-26 
 - Eclipse Foundation update: Ericsson gave permission to re-license its contributions. Anton has made the "initial contribution", where the licenses are changed (see tag "eclipse_initial"). This has been submitted to the Eclipse Foundation as a CQ, as per the process. When approved, we can squash the repo into a single commit and move it under the "Eclipse" GitHub organization. Until then we can only merge contributions from TypeFox, Red Hat and Ericsson.
 - documentation: what we have in the "readme.md' file, for each extension, is not easy for an end-user to "discover". It was suggested to find a way to (ideally automatically) those readme files or link to them from the theia-ide.org web site. An alternative suggestion is to add this doc to the repo's wiki. "Jekyll"" and "gitbook" were mentioned as potential solutions.
- Florent created a new Theia "generator-theia-extension but for plugin" repository. He was wondering if he should add this under the ```theia-ide``` or ```eclipse``` GitHub organization. Either would probably work, but since he's already an Eclipse contributor and the sole author, he can probably save some time by putting it under ```Eclipse``` right away. e.g. ```https://github.com/eclipse/<theia-generator-plugin>```. The documentation could be added here: 'https://github.com/theia-ide/theia-website/blob/master/doc/Authoring_Plugins.md', so it's published on ```theia-ide.org```.


# Minutes, 2018-06-19 
 - Eclipse Foundation update: Ericsson re-licensing permission still pending. Investigating what's the status
 - more transparent Theia planning: As a first step, we agreed to create and use GitHub milestones, on a monthly basis. Then each team would assign issues they think they can deliver, to the appropriate milestone. If an item slips, it can be pushed back to a later milestone. When we release, the list of issues associated to the milestone would be the content of the release.
 - Regular Theia release on the last Thursday of each month. This month it will be on June 28th.
 - Discussion about the "best" way developing against Theia. An issue will be open to discuss this further.
   - Issue now open at https://github.com/theia-ide/theia/issues/2192

# Minutes, 2018-06-12 
note: EclipseCon France is ongoing, so many contributors might be busy. Unless someone adds an item to the agenda, we can skip?
 - no meeting?

# Minutes, 2018-06-05
 - Eclipse Foundation update: Red Hat now comfortable to give blanket permission to re-license their contributions. Process ongoing at Ericsson. A single individual contributor has yet to respond to re-licensing request.
 - Theia release targeted for tomorrow, to give time to create/review release notes. Going forward, contributors would be encourage to add to that file as part of contributing features, so that it's almost ready, by the time we do a release. 
 - React vs. Phosphor
   - Q: Once we have switched to React, can we completely get rid of Phosphor?
   - A: No. We will still use Phosphor for layouting the widgets and React for rendering a concrete widget.
   

   - Q: As an extension developer, should I use React or Phosphor. I do not want to implement the same thing twice.
   - A: Use Phosphor for layouting but React for the components.


   - Q: Can I use React for my widgets right now?
   - A: Once the [[Statusbar] React migration](https://github.com/theia-ide/theia/pull/1914) PR is merged, you can use React for your components.

# Minutes, 2018-05-29
 - Eclipse Foundation update
    - Red Hat contributors to go through same process as individual contributors, for re-licensing purposes
    - no need to take side-branches into account, for the re-licensing. When they are ready to be merged, post-move to Eclipse Foundation, they can use the normal Eclipse process (CQ, ...)
 - the want/need for a common way of planning/scheduling what we each work-on, was mentioned again. e.g. GitHub Projects
 

# Minutes, 2018-05-22
 - Eclipse Foundation update: Gathering of consent for re-licensing contributions, from individual Theia contributors, is progressing well: only two out of eleven have not responded yet. In one case, for a minor documentation update, the contribution is owned by a previous employer. All others that have responded have given consent. In parallel, we are looking into getting permission for TypeFox, Ericsson and Red Hat contributions. 

# Minutes, 2018-05-15
 - Eclipse Foundation update
   - [Licence change to EPL v2 + GPL v2](https://github.com/theia-ide/theia/wiki/Theia-re-licensing) is required by the Eclipse Foundation
   - Work for the change is being tracked in the [wiki](https://github.com/theia-ide/theia/wiki/Theia-re-licensing)
 - Security advisory for deep npm dependency
   - `npm` can now report security issues related to installed / locked dependencies.
   - Theia indirectly includes "compromised" packages as dependencies of its own dependencies.
   - Solution?: Find new versions for our direct dependencies that will also use more up-to-date dependencies that would fix the various security issues.
 - Theia release planning, community roadmap
   - How does the Theia community decide what will happen for the next release, where do we document what happened in the last release, when do releases happen?
   - Sven confirmed that creating release notes and publishing a release schedule makes sense
   - The team doesn't do regular sprints, the goal is an always-releasable trunk. Typefox uses nightlies.
   - Does the team have long-running feature branches for more disruptive changes? Yes - goal is to make changes smaller and merge more regularly, unstable/experimental features can be disabled by default
   - Marc and his team do tag releases every month in github, and rely on stable releases internally, but they do not do any special stabilisation work
   - Goal setting: Marc said that there is a known set of high level goals (~1 year) but how we re-prioritise work to get towards the goal is done much more often. Sven said that he has a roughly 1 month long view of what the team will be work on, revised often.
   - One idea: We could use github projects to schedule and plan releases. Tagging releases once a month sounds like a reasonable goal. We could also use milestones to track what went into a release, and what is planned for the next release.

# Minutes, 2018-05-08
 - Eclipse Foundation update: The project provisioning process is complete. See [here](https://bugs.eclipse.org/bugs/show_bug.cgi?id=533589#c4) for details
 - next step: squash and move our theia-ide/theia repo to the Eclipse foundation organization. Will need to plan this to minimize impacts. 

# minutes 2018-05-02
*(Attention: due to holidays in Europe, this meeting is pushed back to Wednesday, same time)*
 - How should we update the year attribute in the copyright headers? Recently a few PRs flipped the year from `2017` to `2018`. Answer: Our linter rules already support the following way: Add the new year to have a range; `2017` will become `2017-2018`. Later, `2017-2019`.
 - Syntax highlighting: try to make vscode-textmate work in F-E, using OnigurumaASM. 
 - Discuss Electron's connection to remote B-E: Ideally we should try to use the F-E application that is served from the remote server (the same one that would be served when connecting to that B-E using a browser), instead of the local one. That avoids issues of version mismatch between the two. If we can't get that to work, then versioning the protocol might be a fallback option.
 - Timeout issues when publishing `@theia/java`: to avoid timeout, we should try to do download jdt in npm module post-installation, instead of bundling it.

# Minutes 2018-04-24
 - Next Theia release tentatively on April 30th. Will announce ~1 business day before on gitter 
 - CSS coding guidelines discussion. see https://github.com/theia-ide/theia/issues/1462#issuecomment-383949703
 - Eclipse Foundation move timeline: we hope this can be completed in May, or at least before EclipseCon France (June)


# Minutes 2018-04-17
 - Eclipse Foundation update: The new "Eclipse Theia" [project proposal](https://projects.eclipse.org/proposals/eclipse-theia) is now public and open for comments. It has to stay up for a minimum of two weeks. In the meantime, other activities will start, like IP and trademark checks. See [here](https://www.eclipse.org/projects/handbook/#starting) for more details about the process.

# Minutes 2018-04-10
 - tslint: Agreed to go with 2 files as before in the case if new rules introduce more warnings. Simon will take care about it.
 - logging: TypeFox concerned that logging is not the end user responsibility. Gorkem proposed to use env variables to configure logging levels. Sven suggested to use a configuration file for it. Ericsson mentioned changing log levels at runtime can be useful to help find issues in the production. Mark mentioned that it can be achieved with watching a configuration file. 
 - multi-root workspaces: Ericsson will work on the initial prototype. The complete LSP support requires updating `vscode-base-languageclient` and `monaco-languageclient`. Gorkem mentioned that for the initial prototype one language server per each project in the workspace can be started similar as it was done for Eclipse Che and VS Code at the beginning. Ericsson asked to share the knowledge how to update LSP related projects.
 - Jest: Nobody knows why it should be done. Jacques mentioned that we had issues running test in the same thread. Anton mentioned that the PR introduces more changes than before. Agreed that someone should take time to try it out and learn if there are real improvements for Theia.


# Minutes 2018-04-03
 - Eclipse foundation application: Sven heard from Ericsson contact that a decision / way forward is imminent. Ericsson Theia dev team has had no news about this yet.
 - Quick discussion about a Theia application problem, when trying to specify older versions (before "latest") of extensions, as reported in a recent [issue](https://github.com/theia-ide/theia/issues/1615). The Theia extensions dependencies specify "greater or equal to current" (e.g.```"@theia/core": "^0.3.7"```), which can ends-up pulling multiple versions of some dependencies. This results in some classes being duplicated, which usually breaks the application at runtime. Sven clarified that in the end it's a problem with the behavior of yarn, that should ideally find a single version of each dependency that satisfies overall. An issue about this was opened a while ago on yarn, by Anton. In the meantime a w-a is to use a ```"resolutions"``` block in ```package.json``` to specify the wanted version for all Theia extensions, directly or indirectly used in an application.
 - About Using React: Ericsson previously had reservations because of the license. Internal inquiries have been done to confirm if it's now ok, following the license change - waiting for a response.

# Minutes 2018-03-27
 - Meeting time: Will change to 2pm UTC to keep it at same time as before we switched to daylight saving time.
 - Theia release tomorrow, March 28th. Will give a "heads-up" on gitter before.
 - Consider using React instead of Phosphor virtual DOM ([which looks like it's being deprecated](https://github.com/phosphorjs/phosphor/issues/313)). There are multiple technical advantaged to React and a much bigger group of developers are familiar with it. Ericsson previously had objections to using it because (at least in big part) of its license, that included a controversial patent grant. Since it's [no longer the case](https://code.facebook.com/posts/300798627056246), we will reconsider. 
 - a meeting to discuss the new extension system will be held later this week.

# Minutes 2018-03-20
 - We will do a Theia release next week, On Wednesday March 28th. Ericsson will publish Theia and TypeFox will update for API changes and release extensions they have authored, that reside outside ```theia-ide/theia```
 - Red Hat are internally discussing the design for the proposed new "sandboxed" extension system [#1482](https://github.com/theia-ide/theia/issues/1482). It seems everyone would like the new extensions to have some sort of VS Code compatibility, but there is disagreement whether it should be directly compatible to through some kind of adapter. This is an important component and so should be discussed openly, before too much effort has been invested.

# Minutes 2018-03-13
 - next scheduled release? It's been a while and some nice features have been added since. Can discuss this next week.

# Minutes 2018-03-06
 - (your topic)
 - [textmate Theia demo](https://www.youtube.com/watch?v=_pLDXlndgXA)

# Minutes 2018-02-27
 - Avoiding conflicting work. We had an issue where two devs started working on the same issue. It was caused by a duplicate ticket, so our approach using the assignment flag didn't work. We decide to not change anything regarding the process, for now. Gorkem suggested to add a label 'in-progress' if we want to signal that someone is actually working on something already.

 - Gorkem asked about the process of moving Theia to Eclipse. Ericsson needs some more time (approx. two weeks) before we can make the proposal public.

# Minutes 2018-02-20
 - Florent about installing/uninstalling extensions without requiring rebuilding the frontend in webpack. Will open a ticket to further discuss.
 - [Metrics] Metrics as a cross-cutting feature should not add a dependency to Prometheus. Patrik to open a ticket to further discuss the architecture of metric contributions. Anton will comment on the concrete case of adding information about extensions.

# Minutes 2018-02-13
 - Antoine Tremblay is leaving Ericsson. His new work is unrelated to Theia

# Minutes 2018-02-06
 - Move to Eclipse Foundation
   - update about preserving GitHub project history:
     - It seems mandatory that we squash the history when we move to the Eclipse Foundation. However the history will be put in a hidden branch, where it can be discovered. [more details here](https://wiki.eclipse.org/Social_Coding/Hosting_a_Project_at_GitHub#Collapsing_History)

   - update about Type A project consequences
     - The following were provided: [blog post](https://waynebeaton.wordpress.com/2017/01/12/license-certification-due-diligence/), and see section IV.B in [this pdf](https://www.eclipse.org/org/documents/Eclipse_IP_Policy.pdf)
     - Marc D's layman's interpretation: the fundamental licensing rules are the same whether a project is Type A or Type B. However with a Type A project, the project itself is left to enforce those rules, and might decide to do so in a more lenient way than the EF would. 
 - misc
   - Theia logo: would need to have author submit a vector graphic version, with proper licence(s). Tried to reach-out on the GH issue last week, but so far no response (see https://github.com/theia-ide/theia/issues/454)
   - Action: Try contacting logo author by email


# Minutes 2018-01-30
 - Move to Eclipse Foundation
   - Current Status: Proposal not public yet
   - We want to use EPL2
   - We want to use Github infrastructure. 
   - Actions: 
     - Clarify with EF how much of our Github project history can be kept
     - Type A Project consequences?

 - Offline Indication (https://github.com/theia-ide/theia/issues/1155)
   - We will go with a simple solution, that lays over a modal layer, telling the user she is offline.
   - Based on a simple GET method

 - Keybindings
   - Sequences longer than 2 are not shown in the Command palette
   - Sequences longer than 1 will not be shown in Electron
