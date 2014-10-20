What you actually need from this list:

| Need a quick fix? | Total beginner? | Designer? | Programmer? | Used another VCS? | Intermediate Git user? |
|-------------------|-----------------|-----------|-------------|-------------------|------------------------|
|                   |                 |           |             |                   |                        |

## Background
1. [A Visual Guide to Version Control](http://betterexplained.com/articles/a-visual-guide-to-version-control/) - betterexplained.com
    * Introduces some terminology that's generally used in the context of Git and other "version control" systems that are similar in purpose.
2. [Intro to Distributed Version Control (Illustrated)](http://betterexplained.com/articles/intro-to-distributed-version-control-illustrated/) - betterexplained.com
    * Git is a _distributed_ version control system, which means that you're not _required_ to communicate with a central server for checkins and checkouts. This guide explains some of the differences between Git and traditional VCSes that require a central server.

## Quick reference / quick epiphanies
1. [GitHub's (command-line) Git cheatsheet](http://training.github.com/kit/downloads/github-git-cheat-sheet.pdf) - training.github.com
2. [The "git - the simple guide" cheatsheet](http://rogerdudler.github.io/git-guide/files/git_cheat_sheet.pdf) - rogerdudler.github.io
3. [git - the simple guide](http://rogerdudler.github.io/git-guide/) - rogerdudler.github.io
    * The description on the site is "just a simple guide for getting started with git. no deep shit ;)" so you know it's good.
4. [git ready](http://gitready.com/)
    * An outstanding cookbook-style reference that lets you learn Git one task at a time. Best when you know "I need to do this" and you know enough about Git and version control systems in general to know roughly what to look for.
5. [Aha! Moments When Learning Git](http://betterexplained.com/articles/aha-moments-when-learning-git/) - betterexplained.com

## For people without a primary background in programming
1. [GitHub for Designers](http://www.oreilly.com/pub/e/2635) - oreilly.com
    * A 51-minute webcast by a Julie Horvath, a former designer and front-end developer at GitHub.
2. [GitHub for Web Designers](http://www.lynda.com/GitHub-tutorials/GitHub-Web-Designers/162276-2.html?org=uc.edu) video course on Lynda.com. Roughly 3 hours long.
3. [Working with non-code files](https://help.github.com/categories/89/articles) category on the GitHub Help web site.
    * This category demonstrates how to use GitHub to track and compare differences between non-code files such as bitmap and vector graphics formats (including PSD and SVG) as well as miscellany like geolocation data and 3D model files.
4. [The Ultimate Guide to Version Control for Designers](http://sixrevisions.com/project-management/the-ultimate-guide-to-version-control-for-designers/) - sixrevisions.com
    * This article explains the use case for version control in design and explores a few different options for designers to incorporate a version control system into their workflow. Git isn't one of the systems mentioned (the article is from 2009 is why), but the context is what's important.
    * It should be noted that Adobe's Version Cue software (part of Adobe Bridge) is "[not a platform that Adobe will support going forward](https://blogs.adobe.com/jlockman/2011/02/14/version-cue-and-adobe-creative-suite-5/)." I don't know if the replacement is Adobe Drive or Creative Cloud or what.

## For people familiar with another version control system
1. PJ Hyett's [Git Isn't Hard](http://web.archive.org/web/20130204082702/http://hyett.com/2008/11/23/git-isnt-hard.html) - web.archive.org
   * Gets linked from time to time (even though the actual blog post has been taken down) as an example of how easy it is to convert existing SVN "muscle memory" into  Git-oriented workflow. Only Git doesn't require setup and maintenance of a central SVN server, so you can get all the benefits of using Git in a project folder on the filesystem, no extra administration required.
2. [Git is just too hard: Taking a closer look at a common misconception](http://www.thegarvin.com/2009/12/14/git-is-too-hard.html) - thegarvin.com
   * Side-by-side comparison of common tasks in Git and SVN, for existing SVN users

## Tutorials
1. [Git Immersion](http://gitimmersion.com/) - gitimmersion.com
    * Absolutely the best tutorial I've found (yet) if you want to learn command-line Git from scratch. Includes command-line Git installation instructions right on the front page (although if you install the GitHub GUI, you'll have this already). You work on a _very_ simple sample Ruby program, and no prior knowledge of Ruby is assumed.

## Other Git and GitHub references
1. Git online documentation, ebook, and videos at the [official web site](http://git-scm.com/doc) - git-scm.com
2. [GitHub Help](https://help.github.com/)
    * There's a very comprehensive list of references at the "[What are some other good resources for learning Git and GitHub](https://help.github.com/articles/what-are-other-good-resources-for-learning-git-and-github/)" article on GitHub help. In fact, their list is way better than this one!
    * a very comprehensive list, which includes some 
4. [GitHub Training & Guides YouTube channel](http://www.youtube.com/user/GitHubGuides)
    * The [GitHub Overview • Training playlist](http://www.youtube.com/playlist?list=PLg7s6cbtAD15Das5LK9mXt_g59DLWxKUe) has some roughly hour-long videos that introduce you to the collaborative features of GitHub
    * The [GitHub & Git Foundations playlist](http://www.youtube.com/playlist?list=PLg7s6cbtAD15G8lNyoaYDuKZSKyJrgwB-) is a collection of short (5-6 minute) videos on specific Git topics like reverting, branching, and merging, which are __perfect__ when you know enough to be dangerous, but want to learn more about a specific Git function. Best for visual/aural learners, because each tutorial is a brief screencast (some cuts of a human explaining things, some cuts of what you type on the command line to do those things).

## If you like top-ten lists
1. [Top 10 Git Tutorials for Beginners](http://sixrevisions.com/resources/git-tutorials-beginners/) - six revisions.com
2. [Highest Voted 'git' Questions on Stack Overflow](http://stackoverflow.com/questions/tagged/git?sort=votes&pageSize=15) - stackoverflow.com

## If you like storytelling/learning by analogy
1. [The Git Parable](http://tom.preston-werner.com/2009/05/19/the-git-parable.html) - tom.preston-warner.com

## When you're ready to learn more (enlightening conference talks)
1. Michael Schwern's [Git For Ages 4 And Up](https://www.youtube.com/watch?v=1ffBJ4sVUb4)  - youtube.com
    * An excellent visual explanation of every major Git feature using Tinker Toys. Suitable for anyone who's got the basic use cases for Git figured out, but has lots of questions about tagging, branching, and merging.
2. Jessica Kerr's [Git Happens](https://www.youtube.com/watch?v=Dv8I_kfrFWw) - youtube.com
    * Outstanding visual explanations of fundamental Git features, including a very distinct "Aha!" moment about interactive rebasing (`git rebase -i`), if you're an intermediate Git user and you're ready to process that kind of thing.