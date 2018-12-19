This is an effort to have a central place to guide committers register CQs for the project, instead of having these instructions in some PR. There are many cases to cover, and the goal is not to re-write the Eclipse Foundation documentation on this subject. Consult the `.pdf` below to confirm in which scenario a specific case falls under.

[Eclipse Foundation Legal Process Poster(.pdf)](https://www.eclipse.org/legal/EclipseLegalProcessPoster.pdf)

Note in many (probably most) cases it's not necessary to register a CQ for a contribution/PR; e.g. completely original content written by a committer or someone from the same company, containing no cryptography, the whole being under the project's license.

Outside of a few simple cases like the one above, many contributions will end-up falling under the "Everything else" blue box on page 1 of the above `.pdf`.


# Case: 3rd party project code copied/forked from another project, into Eclipse Theia (maintained by us)

Assuming the upstream project is not hosted at the Eclipse Foundation, etc. (see .pdf for details about when it's not necessary to register a CQ) and that the license is an approved one:

This case corresponds to this, from the PDF:
  - Page 2 -> Everything else -> project is not Eclipse Foundation one -> license is approved (EPL1, Apache2, ...).
 
![image](https://user-images.githubusercontent.com/25749063/48223505-3aa69d80-e365-11e8-8efb-0730dd16717d.png)

1) navigate to our [project page](https://projects.eclipse.org/projects/ecd.theia) and log-in
2) On the right side of the page, under "Intellectual Property", chose "Create a Contribution Questionnaire"
3) type of contribution: "Contribution of code to be maintained by an Eclipse Foundation project"
4) Fill-in first page:
  - name: 'code copied from project \<project\> \<version/release\>'
  - descr: e.g.: "we want to copy content from project \<project\>, version: \<version\> for Theia to use. This code will be modified.
  - reason: select "New Feature but not initial contribution"
  - contribution record: URL of the upstream repo we copied from
 - Authors: original authors if known. e.g. paste one copyright notice
5) Click continue and submit CQ
6) We then need to attach the copied code (from original project) to the CQ, as a zip or tar archive. It should contain only the copied file(s) as well as file(s) containing potentially relevant license info. e.g. if we copied file `foo.ts` from directory `src/node` and there is not relevant license-related file in `src`, we could create the following archive to attach to the PR:
```
LICENSE.txt
src/node/foo.ts
```



# Case: new or updated production dependency

e.g. a PR adds a new npm dependency in one of Eclipse Theia's package.json, or updates the version of such a dependency.

TBD, clarifying this topic with the Eclipse Foundation 


# Case: new or updated test/build dependency

Once we are solidly tracking/updating our `production dependencies`, a lower-priority aspect will be to also track our non-production dependencies. These are dependencies that we do not publish but use to build and test our project. 

For these, the effort should be lower, since "These are processed as Workswith; and as a result, no IP review is involved." 

More info [here](https://wiki.eclipse.org/Development_Resources/IP/Test_and_Build_Dependencies)
