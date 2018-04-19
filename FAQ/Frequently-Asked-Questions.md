## General

### Where do I even begin if I don't know what to ask?

1. Don't have a background in software development, or aren't very comfortable with command-line interfaces?
    * Get the official GitHub GUI ([Mac](https://mac.github.com/) | [Windows](https://windows.github.com/)), watch the "Quick Look" videos on the [GitHub Guides](http://www.youtube.com/user/GitHubGuides/) YouTube channel (Mac | [Windows](http://www.youtube.com/watch?v=YBbkvCrfDSo)), and refer to the "Getting Started" section of the online help ([Mac help](https://mac.github.com/help.html) | [Windows help](https://windows.github.com/help.html))
    * **Watch Julie Horvath's [GitHub for Designers webcast](http://www.oreilly.com/pub/e/2635)** - 51 minutes
        * Julie was a designer and front-end developer at GitHub when this video was made, but this video explains Git and GitHub at a high enough level that most computer savvy folks can draw parallels to their own workflow.
    * If you have the time (the course is nearly 4 hours long), watch [GitHub for Web Designers](http://www.lynda.com/GitHub-tutorials/GitHub-Web-Designers/162276-2.html?org=uc.edu) on Lynda.com. Yes, even if you're not designer, _per se_. The material is just right for beginners of any stripe, even non-programmers.
2. **Any presentation by [Jessica Kerr](http://jessitron.github.io/git-happens/)** (check [YouTube](http://www.youtube.com/results?search_query=jessica+kerr+git), too). [This talk](http://vimeo.com/46010208) on her home page is outstanding, and **only covers concepts**, no command line stuff
3. [git - the simple guide - no deep shit!](http://rogerdudler.github.io/git-guide/)
4. [Git Immersion](http://gitimmersion.com) - just dive right in!

### What if I'm going through the motions, but I don't really _understand_ Git?

1. Any presentation by Jessica Kerr. See above.
2. [Git For Ages 4 and Up](http://www.youtube.com/watch?v=1ffBJ4sVUb4) by Michael Schwern
3. When you're ready to drink from the firehose, check out the [[References]] page in this project's wiki.

### What's all this weird GitHub lingo mean?

this   | means
-------|------
`repo` | Repository. Your project + a database and some configuration files that Git uses to keep track of changes = a repository.

* When you start a project on GitHub, what you have is a "repository" (on the Web). When you click "Clone in Desktop" on an existing project on GitHub, you get a repository (on your computer). When you use `git init && git add . && git commit -m'Initial commit'` inside an existing project folder from the command line, yup: a repository.

this     | means
---------|------
`branch` | An offshoot from the main part of a repository that lets you work on experimental changes and then `merge` them back in later. One reason why Git is as popular as it is: Git branching is very fast and has much less overhead compared to other version control systems.

* We won't be dealing much with branches in our first workshop. Think of a branch as a "Save As" for your project. The "main" branch is _master_. If you want to work on a new feature for a while, without affecting what's in "master" (which could be the production version of your code, or a public web site), you make a branch. You work in the branch, and then you `merge` the changes back into _master_.
    * [Branch • GitHub & Git Foundations](http://www.youtube.com/watch?v=H5GJfcp3p4Q) - youtube.com
    * [Checkout • GitHub & Git Foundations](http://www.youtube.com/watch?v=HwrPhOp6-aM) - youtube.com
    * [Merge • GitHub & Git Foundations](http://www.youtube.com/watch?v=yyLiplDQtf0) - youtube.com
* When using the Git version control system, it's common to create and delete branches multiple times per day. You branch to create a feature (or fix a bug), then `merge` that branch back into master and delete the branch. There is no penalty for doing this in Git, and it's extremely fast. If you want to learn more about a common Git workflow that makes heavy use of branches, check out [git-flow](http://nvie.com/posts/a-successful-git-branching-model/).

`commit`: One bundle of changes to a repo. It's used as a verb ("commit your changes") as well as a noun ("that last commit broke X feature"). A commit is how you tell Git: _Hey, see this place where I'm at right, now? Remember how all this looks so I can refer to it later._ Other software might call this a "checkpoint," a "version," or even a "backup." [Or a "save game."](http://www.youtube.com/watch?v=yCh6TSLIQBQ "Git Happens - Jessica Kerr, PyCon Canada 2013")

* A commit is how you save your work so you can move on to the next feature, switch branches, and bundle up your changes to be sent back to the `origin` repository

`origin`: Git's convention for "the repository where things are happening." Those things could be 1) collaboration with others, 2) releases of production code, or a production web site, or 3) the default "remote" where you're saving your work (as in: GitHub-as-an-online-backup-service). When you tell Git that you want to start sending changes to a remote repository

`fork`: Think _fork in the road_. This means to take a copy of someone's project and go off and work on your own version of it. Usually, in the software community, a "fork" of a major open source project is cast in a negative light. On GitHub, forks are what enable collaborators who don't have commit access to a repository to make _their own copy of the entire repository_ (including all its version history) in order to go experiment and make changes. One of GitHub's innovations was the "pull request," which allows these collaborators to submit their changes for approval by the people who manage the original repository.

* How is this different from a _clone_?

`pull` / `pull request`: 


## Windows GUI client

## Mac GUI client
