What you actually need from this list (you might need to scroll to the right to see the final column):

| Need a quick fix?     | Beginner?            | Designer?            | Programmer?        | Used another VCS?     | Intermediate Git user? |
| --------------------- | -------------------- | -------------------- | ------------------ | --------------------- | -----------------------|
| [markdown][mdcheat]   | [visualguide][be]    | [horvath][oreilly]   | [gitcli][gitscm2]  | [nothard][garvin]     | [gitready][gitready]   |
| [cheatsheet][github]  | [tools](#tools)      | [githubgui][guimac]  | [gitimmersion][gi] | [gitready][gitready]  | [stackoverflow][so]    |
| [gitready][gitready]  | [gitimmersion][gi]   | [lyndacourse][lynda] | [mccullough][yt6]  | [foundations][yt3]    | [foundations][yt3]     |
| [stackoverflow][so]   | [simplegit][dudler2] | [gitforyou][hoth]    | [gitforcs][eagain] | [kerrstljs][vimeo1]   | [schwerntalk][yt4]     |
| [gitmagic][gitmagic]  | [gitready][gitready] |                      |                    |                       | [kerrtalk][yt5]        |
| [oooops](#when-things-go-wrong)|             |                      |                    |                       | [thinklikeagit][tlag]  |

## Background
1. [A Visual Guide to Version Control][be] - betterexplained.com
    * Introduces some terminology that's generally used in the context of Git and other "version control" systems that are similar in purpose.
2. [Intro to Distributed Version Control (Illustrated)][be2] - betterexplained.com
    * Git is a _distributed_ version control system, which means that you're not _required_ to communicate with a central server for checkins and checkouts. This guide explains some of the differences between Git and traditional VCSes that require a central server. Best served as a second course, after you already had a look at the "Visual Guide" above.
3. [Mastering Markdown][mastermd]
    * on GitHub.com; Markdown is the [markup language](https://en.wikipedia.org/wiki/Markdown) used in GitHub issues, comments, and the default `README.md` for new repositories
    * _see also: the [Tools for working with Markdown](#tools-for-working-with-markdown) section below_

## Tools
1. [Official GitHub client for Windows][guiwin] - includes console Git and a colorized PowerShell environment
2. [TortoiseGit][tortoise] - the Git flavor of the popular TortoiseSVN utility
3. [Official GitHub client for Mac][guimac]
4. [GitX][gitx] - another Mac OS X Git GUI; popular alternative to `gitk` because it has excellent branch visualizations
5. [Command-line clients][gitscm2] - already included if you download the GitHub GUI!
6. [git-cola](http://git-cola.github.io/) - a cross-platform QT (KDE) client
7. [Giggle](http://pkgs.org/search/giggle) - a GTK-based Git client that fits in with GNOME/XCFE desktops

## Quick reference / quick epiphanies
1. [GitHub's (command-line) Git cheatsheet][github] - training.github.com
2. [The "git - the simple guide" cheatsheet][dudler] - rogerdudler.github.io
3. [git - the simple guide][dudler2] - rogerdudler.github.io
    * The description on the site is "just a simple guide for getting started with git. no deep shit ;)" so you know it's good.
4. [git ready][gitready]
    * An outstanding cookbook-style reference that lets you learn Git one task at a time. Best when you know "I need to do this" and you know enough about Git and version control systems in general to know roughly what to look for.
5. [Aha! Moments When Learning Git][be3] - betterexplained.com
6. [Git Magic][gitmagic] - a really in-depth site that both _teaches_ you git, _and_ gives you copy/pasteable "spells" that you can run when you just need a quick solution

## Tutorials
1. [Git Immersion][gi] - gitimmersion.com
    * Absolutely the best tutorial I've found (yet) if you want to learn command-line Git from scratch. Includes command-line Git installation instructions right on the front page (although if you install the GitHub GUI, you'll have this already). You work on a _very_ simple sample Ruby program, and no prior knowledge of Ruby is assumed.

## For people without a primary background in programming
1. [GitHub for Designers][oreilly] - oreilly.com
    * A 51-minute webcast by a Julie Horvath, a former designer and front-end developer at GitHub.
2. [GitHub for Web Designers][lynda] video course on Lynda.com. Roughly 3 hours long.
3. [The Ultimate Guide to Version Control for Designers][sixrevisions] - sixrevisions.com
    * This article explains the use case for version control in design and explores a few different options for designers to incorporate a version control system into their workflow. Git isn't one of the systems mentioned (the article is from 2009 is why), but the context is what's important.
    * It should be noted that Adobe's Version Cue software (part of Adobe Bridge) is "[not a platform that Adobe will support going forward][adobe]." I don't know if the replacement is Adobe Drive or Creative Cloud or what.
4. [Working with non-code files][github2] category on the GitHub Help web site.
    * This category demonstrates how to use GitHub to track and compare differences between non-code files such as bitmap and vector graphics formats (including PSD and SVG) as well as miscellany like geolocation data and 3D model files.

### Command-line Git references aimed at non-programmers
1. [Intro to Git for Web Designers][ddepot] - webdesignerdepot.com
    * Does a pretty good job of explaining what version control is, why it's basically essential for any large, multi-collaborator project, then leads into installation and use of command-line Git. Don't worry if you're not ready for this just yet. Nice GUI tools exist and we'll mostly be sticking with those for the workshop.
    * I _do_ like how this page points out how __you already are using some form of revision control for your own projects__. That's what we're doing when we save files called `Banner graphic-1.ai`, `Banner graphic (B&W).ai`, `Banner graphic-FINAL GOOD.ai` and so on. It's nothing to be ashamed of. But for some kinds of project files (like web sites, code, and small graphic assets), Git takes all the burden of administering that kind of a system off of your shoulders&mdash;and does a _much_ better job of it.
2. [Version control for Designers][hoth] - hoth.entp.com
    * An introduction to using Git for revision control, assuming no previous knowledge about version control systems

## For people familiar with another version control system
1. PJ Hyett's [Git Isn't Hard][archive] - web.archive.org
    * Gets linked from time to time (even though the actual blog post has been taken down) as an example of how easy it is to convert existing SVN "muscle memory" into  Git-oriented workflow. Only Git doesn't require setup and maintenance of a central SVN server, so you can get all the benefits of using Git in a project folder on the filesystem, no extra administration required.
2. [Git is just too hard: Taking a closer look at a common misconception][garvin] - thegarvin.com
    * Side-by-side comparison of common tasks in Git and SVN, for existing SVN users
3. Jessica Kerr's [Git Happens][vimeo1] talk - vimeo.com
    * This talk is heavily oriented toward existing users of SVN, and teaches you _just_ enough Git to replace everything you already do with SVN.
    * There are [several versions](http://www.youtube.com/results?search_query=jessica%20kerr%20git%20happens) of this talk, but this one is the best. No demos (no typing on the command line), she just explains Git concepts in plain language, using a hierarchy of Post-Its&trade; instead of Prezi to keep track of the topics.
4. [The Thing About Git][tomayko] - http://tomayko.com/
    * _The thing about Git is that it's oddly liberal with how and when you use it. Version control systems have traditionally required a lot of up-front planning followed by constant interaction to get changes to the right place at the right time and in the right order. And woe unto thee if a rule is broken somewhere along the way [...]. Git is quite different in this regard._
    * A practical discussion of Git's staging area (a.k.a. _The Index_) and the `git add --patch` subcommand, which lets you stage _parts_ of changed files in separate commits&mdash;something other VCSes can't do.

## Other Git and GitHub references
1. Git online documentation, ebook, and videos at the [official web site][gitscm] - git-scm.com
2. [GitHub Help][github3]
    * There's a very comprehensive list of references at the "[What are some other good resources for learning Git and GitHub][github4]" article on GitHub help. In fact, their list is way better than this one!
    * a very comprehensive list, which includes some 
4. [GitHub Training & Guides YouTube channel][yt]
    * The [GitHub Overview - Training playlist][yt2] has some roughly hour-long videos that introduce you to the collaborative features of GitHub
    * The [GitHub & Git Foundations playlist][yt3] is a collection of short (5-6 minute) videos on specific Git topics like reverting, branching, and merging, which are __perfect__ when you know enough to be dangerous, but want to learn more about a specific Git function. Best for visual/aural learners, because each tutorial is a brief screencast (some cuts of a human explaining things some cuts of what you type on the command line to do those things).

## If you like top-ten lists
1. [Top 10 Git Tutorials for Beginners][sixrevisions2] - six revisions.com
2. [Highest Voted 'git' Questions on Stack Overflow][so] - stackoverflow.com

## If you like storytelling/learning by analogy
1. [The Git Parable][tpw] - tom.preston-warner.com

## When you're ready to learn more
1. Michael Schwern's [Git For Ages 4 And Up][yt4]  - youtube.com
    * An excellent visual explanation of every major Git feature using Tinker Toys. Suitable for anyone who's got the basic use cases for Git figured out, but has lots of questions about tagging, branching, and merging.
2. Jessica Kerr's [Git Happens][yt5] - youtube.com
    * Outstanding visual explanations of fundamental Git features, including a very distinct "Aha!" moment about interactive rebasing (`git rebase -i`), if you're an intermediate Git user and you're ready to process that kind of thing.
3. [Think like (a) Git][tlag] - think-like-a-git.net
    * From the site: _Once people achieve some level of Git enlightenment, they tend to make statements of the form 'Git gets a lot easier once you realize X' -- but that doesn't do much for people staring up Git's steep learning curve.<br><br>My goal with this site is to help you, Dear Reader, understand what those smug bastards are talking about._

## For gearheads (and CS majors)
1. [Advanced Git: Graphs, Hashes, and Compression, Oh My! - YouTube][yt6]
    * Really accessible explanations of Git's low-level plumbing by one of GitHub's full-time trainers. Includes SHA1 hashes, Git's object tree, components of the Git index, branching, and merging. 1 hour, 8 minutes.
2. [Git for Computer Scientists][eagain]
    * A "quick introduction to git internals for people who are not scared by words like Directed Acyclic Graph."

## When things go wrong
1. Jessica Kerr's [Git Happens][yt5] - youtube.com.
    * This video will not help you solve your problems immediately, but it will give you a framework of understanding that will almost assuredly help you unravel whatever is going on.
    * Some of the best advice in this video boils down to this: Stop. Breathe. Look at the tree. Try `gitk` (or [GitX][gitx] on a Mac) or `git log --pretty=oneline --abbrev-commit --graph --decorate --all` or check out [the man page](http://man.cx/git-reflog) for `git reflog`. Check out all the [posts on her blog labeled "git"](http://blog.jessitron.com/search/label/git) and meditate on it for a while. There's a trend there: many of them have to do with fixing things when they go awry.
    * Git saves almost everything, and is lazy about garbage collecting. You can move your HEAD pointer at will, even to places that you thought were lost in the sands of time. If you committed it, chances are, if it hasn't been too long ago, you can get it back. [This post](http://blog.jessitron.com/2013/11/git-i-want-my-stash-back.html) will give you some idea of how deep you can dig to bring back something you thought you lost.
2. If you just need to undo your changes to one file, or revert _everything_ back to the previous commit, `git checkout` can be used for that. The "reverting files" article [on gitready.com](http://gitready.com/beginner/2009/01/11/reverting-files.html) can help with that.
    * Make sure you understand the difference between a ["soft" reset](http://stackoverflow.com/questions/927358/undo-the-last-git-commit/927386#927386) and `git reset --hard`. But don't be afraid of `reset --hard`, either: if you committed all your important changes, this can be an effective way to back out of some kind of "mishap" and just put everything on the filesystem back to the way it was in a previous commit.

3. [Highest Voted 'git' Questions on Stack Overflow][so] - stackoverflow.com
4. See if one of the incantations at the [Git Magic][gitmagic] site will work for you.
    * **Remember to commit first**; branch if you plan on doing a `git reset --hard` so that you can find your place again if necessary.
5. Google the exact (error) message you got.
    * Often the top result will be a Stack Overflow article that solves your problem.
    * That said, blindly pasting commands from the InterWebs into a terminal is not advisable without some understanding of what's going to happen. In the worst case, this is like baking muffins from a Jiffy muffin mix but the mix is actually explosives. Don't call yourself a baker yet. Go watch [Kerr][yt5], [Schwern][yt4], and [McCullough][yt6]. The epiphanies will come later.

## Tools for working with Markdown
So many of these it's hard to pick just a few!

1. [Dillinger.io](http://dillinger.io/) - an online Markdown, syntax-highlighted editor, previewer, and converter
2. [Heck Yes Markdown](http://heckyesmarkdown.com/) - an online "Markdownifier" + bookmarklets which take an existing web page, clean it up, and convert it to Markdown
2. [ReText](https://github.com/retext-project/retext) - a cross-platform Markdown editor and previewer, written in Python. _Theoretically, you can just `pip3 install ReText` to get it, at least on a Linux system._
3. [Marked](http://marked2app.com/) - OS X Markdown previewer
    * Marked isn't free, but Brett Terpstra [gives so incredibly much back to the community](http://brettterpstra.com/projects/), that there's no possibly way to begrudge him for wanting to pay the bills.
    * [nvALT](http://brettterpstra.com/projects/nvalt/) is free and open-source a note-taking app for OS X that syncs with Dropbox or Simplenote.com, and has built-in Markdown support. But it's not for previewing files that are elsewhere on the filesystem.
4. [MarkdownPad](http://markdownpad.com/) - "a full-featured Markdown editor for Windows" with side-by-side live preview.
5. [Writemonkey](http://writemonkey.com/) - a "distraction-free" Markdown editor for Windows.
    * This is for writing documentation, term papers, and blog posts, not so much a quick README file. It's _just_ an editor. No built-in preview.


<!-- Hyperlinks -->
[adobe]: https://blogs.adobe.com/jlockman/2011/02/14/version-cue-and-adobe-creative-suite-5/
[archive]: http://web.archive.org/web/20130204082702/http://hyett.com/2008/11/23/git-isnt-hard.html
[be]: http://betterexplained.com/articles/a-visual-guide-to-version-control/
[be2]: http://betterexplained.com/articles/intro-to-distributed-version-control-illustrated/
[be3]: http://betterexplained.com/articles/aha-moments-when-learning-git/
[ddepot]: http://www.webdesignerdepot.com/2009/03/intro-to-git-for-web-designers/
[eagain]: http://eagain.net/articles/git-for-computer-scientists/
[gitscm]: http://git-scm.com/doc
[gitscm2]: http://git-scm.com/downloads
[gitx]: http://gitx.frim.nl/
[guimac]: https://mac.github.com/
[guiwin]: https://windows.github.com/
[github]: http://training.github.com/kit/downloads/github-git-cheat-sheet.pdf
[github2]: https://help.github.com/categories/89/articles
[github3]: https://help.github.com/
[github4]: https://help.github.com/articles/what-are-other-good-resources-for-learning-git-and-github/
[hoth]: http://hoth.entp.com/output/git_for_designers.html
[dudler]: http://rogerdudler.github.io/git-guide/files/git_cheat_sheet.pdf
[dudler2]: http://rogerdudler.github.io/git-guide/
[gi]: http://gitimmersion.com/
[gitmagic]: http://www-cs-students.stanford.edu/~blynn/gitmagic/
[gitready]: http://gitready.com/
[kerrgit]: http://blog.jessitron.com/search/label/git
[lynda]: http://www.lynda.com/GitHub-tutorials/GitHub-Web-Designers/162276-2.html?org=uc.edu
[mastermd]: https://guides.github.com/features/mastering-markdown/
[mdcheat]: https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet
[oreilly]: http://www.oreilly.com/pub/e/2635
[tomayko]: http://tomayko.com/writings/the-thing-about-git
[tortoise]: http://code.google.com/p/tortoisegit/
[tpw]: http://tom.preston-werner.com/2009/05/19/the-git-parable.html
[sixrevisions]: http://sixrevisions.com/project-management/the-ultimate-guide-to-version-control-for-designers/
[sixrevisions2]: http://sixrevisions.com/resources/git-tutorials-beginners/
[so]: http://stackoverflow.com/questions/tagged/git?sort=votes&pageSize=15
[tlag]:http://think-like-a-git.net/
[garvin]: http://www.thegarvin.com/2009/12/14/git-is-too-hard.html
[vimeo1]: http://vimeo.com/46010208
[yt]: http://www.youtube.com/user/GitHubGuides
[yt2]: http://www.youtube.com/playlist?list=PLg7s6cbtAD15Das5LK9mXt_g59DLWxKUe
[yt3]: http://www.youtube.com/playlist?list=PLg7s6cbtAD15G8lNyoaYDuKZSKyJrgwB-
[yt4]: https://www.youtube.com/watch?v=1ffBJ4sVUb4
[yt5]: https://www.youtube.com/watch?v=Dv8I_kfrFWw
[yt6]: https://www.youtube.com/watch?v=ig5E8CcdM9g
