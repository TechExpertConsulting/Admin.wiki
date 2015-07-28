The following describes the recommended process and steps for maintaining, managing and reviewing source code. Additional references: 
* [Understanding the GitHub Flow](https://guides.github.com/introduction/flow/)
* [How GitHub Uses GitHub to Build GitHub](http://zachholman.com/talk/how-github-uses-github-to-build-github/) 

These steps can be performed using the Git command line and/or the Eclipse eGit plugin within a developer's local environment. 

The following are pre-conditions: 

1. A product repository--referred to here as "RemoteProduct"--has been created and contains a branch called "Master" which is always considered a stable deployable code base.
2. At the beginning of each sprint, a new release branch will be created--called "RemoteRelease"--by pulling from the Master branch. _Depending upon the adopted practices for a give product team, this branch can be used to deploy to a staging environment or directly to production (if using Continuous Deployment practices)._
3. Each developer has installed Git locally and created a local Git repository--referred to here as "LocalRelease"--by initially cloning the RemoteProduct repository and RemoteRelease branch.

Triggering Event: A developer is assigned to work on an issue (in GitHub an issue corresponds to a bug, enhancement request, or feature/user story).

1. In GitHub (remote environment), the developer navigates to the RemoteProduct repository and creates a new branch--referred to here as "RemoteIssue" from the "RemoteRelease" branch.
2. In Git (local), the developer navigates to the LocalRelease repository and creates a new branch--referred to here as "LocalIssue".
3. In the developer's local development environment, the developer writes code and performs testing locally until the developer is ready to have their code reviewed.
4. In the developer's local development environment (using either the Git command line interface or an IDE/Eclipse plugin), the developer commits the new/changed code to their local repository (Repository: LocalRelease).
5. In the developer's local development environment (using either the Git command line interface or an IDE/Eclipse plugin), the developer pushes the new/changed code to the remote repository (Repository: RemoteProduct, Base Branch: RemoteIssue).
6. In GitHub (remote environment), the developer navigates to the issue branch for the release repository (Repository: RemoteProduct, Branch: RemoteIssue) and creates a Pull Request with an explanation of the changes being submitted for review.
7. In GitHub (remote environment), the team reviews the Pull Request until it is determined the code is ready to be incorporated into the code base for the release.
8. In GitHub (remote environment), the release manager (or a designate) merges the Pull Request into the Master branch (Repository: RemoteProduct, Base Branch: RemoteRelease, Merge Branch: RemoteIssue).
9. In GitHub (remote environment), the release manager (or a designate) deletes the issue branch (Repository: RemoteProduct, Branch: RemoteIssue).
10. In Git (local environment), the developer deletes the local branch (Repository: LocalRelease, Branch: LocalIssue).

When the Release Backlog has been completely addressed and all code has been reviewed and merged into the code base (Repository: RemoteProduct, Branch: RemoteRelease) then the Release Manager (or a designate) will change permissions on the release branch (Repository: RemoteProduct, Branch: RemoteRelease) to be "read only" to prevent further modifications to the code base for the release. A new remote branch will be created for the next release.