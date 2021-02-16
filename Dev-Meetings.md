# Purpose

Developers and everyone interested meet **every Tuesday at 3 PM UTC**, to discuss anything related to the development of Theia. If you want to bring up a specific topic at the next meeting, please add it to the agenda below.

# Meeting details 
https://bluejeans.com/932461021

# Agenda, 2021-02-16
- [sticky][Marc] I'm looking for volunteers among the committers willing to occasionally help with security vulnerability report handling in the project, as per the [related EF policy](https://www.eclipse.org/security/policy.php).
- add your item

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
