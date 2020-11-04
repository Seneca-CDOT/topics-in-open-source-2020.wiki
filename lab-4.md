# Lab 4

## Due Date

Sunday Oct 18 by Midnight.

## Overview

This week we are going to practice using git remotes and merges to collaborate with our peers on some code changes.  Instead of using GitHub's Pull Request feature, which automates the process, we're going to do this manually using just git.

To accomplish this we'll continue to add a new feature to our link checker repos. This lab will help you practice the following:

- creating branches to work on new features and fix bugs
- working on code changes in another project you didn't write
- using `git remote` and sharing commits with `git push`, `git pull`, and `git fetch`
- using `git merge` and doing practice merges
- fixing merge conflicts

**NOTE:** it is highly recommended that you watch this week's video on git remotes before you start this lab.

## Feature: Ignore URL Patterns

Users want to be able to run our link checker tools and be able to include an extra argument, a file of URL patterns to be ignored.  This week's feature will add the ability to exclude URLs from our check based on a URL pattern file.  

### Description

For example, imagine you want to check all the URLs in the file `index.html`, but you want to ignore all URLs that start with `https://senecacollege.ca` or `https://learn.senecacollege.ca`.  First, create a text file that looks like this:

```
# Ignore All Seneca College URLs
https://senecacollege.ca
# Ignore all Learn@Seneca URLs
https://learn.senecacollege.ca/
```

The file is a simple text file where each line is either a URL (line starts with `http://` or `https://`) or an optional comment (line starts with `#`, and can be ignored).

Assuming we saved that file to `ignore-urls.txt`, we could use it like this:

```sh
$ tool-name --ignore ignore-urls.txt index.html
```

This would check all URLs in `index.html`, but ignore and skip any URLs that start with `https://senecacollege.ca` or `https://learn.senecacollege.ca/`.

### Requirements

The `--ignore`, `-i`, `\i` flag is optional, and if present should take a filepath and use it to load and parse an ignored URLs text file.  If the ignore file isn't found, give an appropriate error message.  Otherwise, all URLs should be checked against this list to see if they need to be ignored.

Here are some example ignore files.

First, a file with only a comment is valid:

```
# 1. Empty file, nothing will be ignored
```

Second, a file with multiple comments and a URL is valid:

```
# 2. File with a comment and single URL that matches any URL
# that starts with https://www.google.com, for example:
#
# https://www.google.com/index.html would match
# https://www.google.com/ would match
# https://www.google.ca would NOT match
https://www.google.com
```

Third, a file that has no comments and only URLs is valid:

```
https://www.google.com
```

Fourth, a file with anything other than a comment (`#`) or URL (`http://`, `https://`) is invalid:

```
# This is invalid.  It doesn't use http:// or https://
www.google.com
```

If the file isn't valid, give an appropriate error message and exit. Otherwise, use the file's URL patterns to test all the URLs being processed, skipping any that match.

## Step 1. Pick a Repo to Work In and File an Issue

You are asked to add this new ignore feature to another student's link checker repo.  You may NOT add it to your own.  Pick a [repo from the 0.1 Submissions list](https://github.com/Seneca-CDOT/topics-in-open-source-2020/wiki/release-0.1#submission), ideally one you haven't worked on before.

Only one student can add the feature per repo.  Before you begin, check to see if an Issue is already filed for this feature.  If not, file a new Issue in the other student's repo letting them know what you intend to do, and get their permission to start the work (e.g., via Slack or a comment in the Issue on GitHub).

If you notice two people filing the same issue in your repo, make sure you close the second (third, ...) one as a duplicate of the first.

Fork and clone their repo to your local machine.

## Step 2. Create and Work on a Topic Branch

Create a branch for this work.  If you filed Issue 6, consider naming your branch `issue-6`.

Do all of your work on this branch, committing changes as you go.

You should also `push` your branch to your fork on a regular basis.  To do so (substitute your branch name for issue-6):

```sh
$ git push origin issue-6
``` 

## Step 3. Collaborate with the Repo Owner

Throughout the week, as you work on the feature, keep in regular contact with the owner of the repo.  You are likely going to run into problems, have questions, or need advice on how they want something handled.

Remember, you don't need to do this all by yourself.  Make use of the community, talk to people, share your ideas and questions.  Open source is about collaboration. Use Slack and the GitHub Issue you filed to discuss your work.  

## Step 4. Complete the Feature

As you work on the feature, commit and push all the changes on your branch to your fork:

```sh
$ git checkout issue-6
$ git push origin issue-6
```

Let the other student know that you're done in the GitHub Issue, and ask them to add your fork as a remote, fetch, and test your branch (see Step 5 below).

They will likely have feedback for you as you go, and ask you to make some changes.  They may also want to share a branch with you, based on your changes.  Work with the repo owner to get the code ready to be merged.

## Step 5. Reviewing and Testing via Remotes

Normally we use GitHub Pull Requests to review and merge work from collaborators.  This time, we'll use git remotes instead.  For this to work, we'll need to add remotes, and share commits and branches between each other.

If your repo is being worked on by another student, get them to tell you the **name of their fork** and **the name of the branch** they are working on.  Next, add them as a remote to your local repo:

```sh
$ git remote add <name-of-student> <https://git-url-of-other-studnet-fork.git>
```

Next, fetch their work into your local repo:

```sh
$ git fetch <name-of-student>
```

Now set up a tracking branch in your local repo, so you can track the work on their branch (substitute the name of the student and branch for issue-6):

```sh
$ git checkout -b issue-6 <name-of-student>/issue-6
```

Use this branch to review and test their work.  Don't commit to it, though.  We'll leave it "clean" of our changes.

If you ever need to update your local issue-6 branch to see new changes the other student has pushed to their fork, you can do that with `git pull`:

```sh
$ git checkout issue-6
$ git pull <name-of-student> issue-6
```

NOTE: if you do want to commit something to it, start a new branch first (substitute the name of the student and branch for issue-6):

```sh
$ git checkout -b issue-6-fix <name-of-student>/issue-6
$ git add file
$ git commit -m "Fixing x, y, z..."
$ git push origin issue-6-fix
```

You can share this work with the other student by having them add your repo as a remote and fetching:

```sh
$ git add upstream <https://git-url-of-original-studnet-repo.git>
$ git fetch upstream
$ git checkout -b issue-6-fix upstream/issue-6-fix
```

Now they can look at or test your work on the `issue-6-fix` branch.  They might also decide to `git merge` it into their existing `issue-6` branch:

```sh
$ git checkout issue-6
$ git merge issue-6-fix
```

If you have any trouble working with git during this process, make sure you ask for help in Slack.

## Step 6. Merge the Feature When Ready

When you have completed working on the feature, and fixed any issues your reviewer has made, commit and push all the changes on your branch to your fork:

```sh
$ git checkout issue-6
$ git push origin issue-6
```

Let the other student know that you're done in the GitHub Issue, and ask them to look over your latest changes on your branch.

If they are satisfied, they can merge your work and push it to their upstream repo:

```sh
$ git fetch
$ git checkout master
$ git merge <student-name>/issue-6
$ git push origin master
```

Check the original upstream repo's master branch, and make sure this new work is all there.  If it is, close the Issue and complete the submission below.  If it isn't, figure out what went wrong, and get help on Slack.

## Step 7. Write a Blog Post

Write a blog post about the process of working on this new feature using remotes.  First, how did the code itself go?  Did you run into any problems?  How did you tackle the work?  Second, how did it go using git?  Did you find any of it difficult?  How did you get around this?  What would you do differently next time?  What did you learn from the experience?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Issue URL | Merge Commit URL on upstream master |
|---------------|-------------------------|---------------|-------------------------------|
|Example Name   | https://example.com/blog/1 | [10](https://github.com/example/tool-name/issues/10)| [ddeaf180](https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca) |
|Khoi Nguyen Vu (Tony)   | [https://medium.com/@tonyknvu/learned-another-powerful-git-command-to-save-my-life-on-a-rainy-day-dc3dca34c1e3](https://medium.com/@tonyknvu/learned-another-powerful-git-command-to-save-my-life-on-a-rainy-day-dc3dca34c1e3) | [10](https://github.com/isabellaliu77/urlChecker/issues/10), [11](https://github.com/isabellaliu77/urlChecker/issues/11) | [adf3cf3](https://github.com/isabellaliu77/urlChecker/commit/adf3cf3a8cde366e88619a492046b1d001e82163#diff-6d64c7fef23829c0db2326a41ec9a3d086a1fc7c378205297522c9fb4944070d) , [9b4e263](https://github.com/isabellaliu77/urlChecker/commit/0f24ad919bf69bf0c013e213278724be9cf33c6d)|
| Paul Sin  | [README](https://osd600.blogspot.com/2020/10/lab-4.html) | [16](https://github.com/Niaz-Ul-Haque/nlinks/issues/16), [17](https://github.com/Niaz-Ul-Haque/nlinks/pull/17) | [86128dbc](https://github.com/jiyoungsin/OSD_A1_Tool/commit/86128dbc6b32f87fc3df038ec06f8bbf0bd3a93f) |
| Hyunji Lee  | https://hyunjijanelee.blogspot.com/2020/10/lab4-practice-git-remotes-and-merges.html | [9](https://github.com/tuidamon/Webpage-status-checking-tool/issues/9) | To be updated / [PR](https://github.com/tuidamon/Webpage-status-checking-tool/pull/10) |
| Roger Yu | https://ryudeveloper.wordpress.com/2020/10/16/lab-4-git-remotes/ | [8](https://github.com/slaterslater/gustavo/issues/8) | [28883bdc](https://github.com/slaterslater/gustavo/commit/28883bdc80345a86c63682542e6427c3049e5272) |
| Ekaterina Grinberg | https://egrinberg.medium.com/lab-4-dps909-73c8c3df9665 | [12](https://github.com/chawlapalak/Url-Inspector/issues/12) | [578e722](https://github.com/chawlapalak/Url-Inspector/commit/578e72284bc1ac2870a6f5df6c1d9230ce4fe10b), [fc3d954](https://github.com/chawlapalak/Url-Inspector/commit/fc3d954213df763609a624474f5c6b67619afe0e) |
| Muskan Shinh | https://muskanshinh.wordpress.com/2020/10/18/lab-4/ | [6](https://github.com/egrinberg/Utest/issues/6) | [8adf38f](https://github.com/Shinh18/Utest/commit/8adf38fc0a432a4f216069c32c7fe06a413cc338) |
| Eunbee Kim | https://ekim105.wordpress.com/2020/10/16/avoid-to-broken-code/ | [14](https://github.com/NesaByte/Bapples/pull/15) | [ed4bf2e](https://github.com/NesaByte/Bapples/commit/ed4bf2ec2dd1bc1949da6efebb95d55ee91ed70b) |
| Junyong Liu | https://jliu396.blogspot.com/2020/10/osd-600-lab4.html | [12](https://github.com/hyunjiLeeTech/URL-FI/issues/12) | [c53f6c9](https://github.com/hyunjiLeeTech/URL-FI/pull/13/commits/c53f6c94ff4ea3046444c969fd25fe18f6955606), [e90c3bb](https://github.com/hyunjiLeeTech/URL-FI/pull/13/commits/e90c3bb2f6875ce1648b9b198bb9b31579fe8f93) |
| Michael Brackett | https://dev.to/mljbrackett/osd-lab4-35l0 | [7](https://github.com/jongwon-jang/detectURL/issues/7) | [228fff4](https://github.com/MLJBrackett/link-check/commit/228fff47279312b83acb291373485ecdd3ed7c5e), [1e21f76](https://github.com/MLJBrackett/link-check/commit/1e21f76f104b03b03b0f8017922a90b7a3147c1e), [aa43a46](https://github.com/MLJBrackett/link-check/commit/aa43a4655c16a968b6c97c25cc772a6bb72c0720) |
|Chris Pinkney | https://dev.to/chrispinkney/remotes-commits-and-merges-oh-my-5ge8 | [14](https://github.com/pyvelkov/DeadLinkage/issues/14)| [3cc6f495](https://github.com/pyvelkov/DeadLinkage/commit/3cc6f4954f8afed110cf59a51682e1a1cb2d38ce) |
|Plamen Velkov | https://plamenvelkovtech.blogspot.com/2020/10/lab-4-more-python-nightmares.html | [26](https://github.com/chrispinkney/He-s-Dead-Jim/issues/26)| [1a6c3fd](https://github.com/chrispinkney/He-s-Dead-Jim/commit/1a6c3fdb6a5c2090ebc5cab66dc31d9cfcb943ad) |
|Mintae Kim | https://mintaedotblog.wordpress.com/2020/10/16/lab4-git-remote-and-merge/ | [6](https://github.com/IcemanEtika/deadlinkz/issues/6)| [8146f9a](https://github.com/IcemanEtika/deadlinkz/commit/8146f9a4762ba4446bb64e32d23ae8e36712f69e) |
| Sanjida Afrin | https://medium.com/@safrin2/new-feature-on-link-checker-tool-e778a78b9ded | [10](https://github.com/phast184/link-checker-tool/issues/10) | [ed0c03d](https://github.com/phast184/link-checker-tool/commit/ed0c03de6b11505f8c83b2c0698d3e6cf2a2eda8) |
|Yifan Zhao|To be updated|[7](https://github.com/fluentinstroll/Link-Checker/issues/7)|[df981f8](https://github.com/fluentinstroll/Link-Checker/commit/df981f821ffd587bb5916fd9c794d77788ddaec0)|
| Jie Yang | https://jyangblogs.wordpress.com/2020/10/17/git-remote/ | [13](https://github.com/joelazwar/linkChek/issues/13) | [e83fe72](https://github.com/joelazwar/linkChek/commit/e83fe7259ccf8f41cd8f727078c21c10708950c8) |
| Stella Jung | https://sostellajung.blogspot.com/2020/10/how-to-communicate-with-other-people.html | [13](https://github.com/zjjiang2/project-checkurl/issues/13) | [a31ea17](https://github.com/zjjiang2/project-checkurl/commit/a31ea175b4fec7365456c4fab1c33b4d2ccf174f) |
| Abu Zayed Kazi | https://www.abuzayed.ca/my-blog/osd600/2020/10/18/lab-4/ | [14](https://github.com/yuanLeeMidori/OSD600.GoodLinkOrBadLink/issues/14) | [c3a9da3](https://github.com/yuanLeeMidori/OSD600.GoodLinkOrBadLink/commit/c3a9da329bb1658582320d0a2ed9f516a9467f5a), [4d02541](https://github.com/yuanLeeMidori/OSD600.GoodLinkOrBadLink/commit/4d02541fdb0e9fbac4eaffc4af50ee8b453c819f), [d444fea](https://github.com/yuanLeeMidori/OSD600.GoodLinkOrBadLink/commit/d444fea10df9e38b2a203b14a4b769a27cabf42a), [4e896a9](https://github.com/yuanLeeMidori/OSD600.GoodLinkOrBadLink/commit/4e896a9cfad031c389a136e1aadf8825d395db69) |
| Leon Li | https://gonewiththewind1982.blogspot.com/2020/10/practice-git-remote-and-git-merge-in.html | [17](https://github.com/Supercraft888/lFinder/issues/17) | [58536f9](https://github.com/Supercraft888/lFinder/pull/18/commits/58536f9785617493c5b6537a084cb796f8232511) |
| Tim Roberts | https://dps909tddr.tech.blog/lab-4-mix-master-manual-merger/ | [7](https://github.com/MLJBrackett/link-check/issues/7) | [899b4c0](https://github.com/TDDR/checkThatLink/commit/899b4c00ca74dcabe2f693f831fcbf965ff83e6c), [d04121a](https://github.com/TDDR/checkThatLink/commit/d04121a12641c5693997beb0ba5ce85a76b49d52), [246ca6b](https://github.com/TDDR/checkThatLink/commit/246ca6b20ebf0e92c4e459e12b2da23154f09e07) |
| Matthew Stewardson | https://matthew-k-stewardson.blogspot.com/2020/10/week-5-lab-4.html#more | [17](https://github.com/1jz/WISA/issues/17) [16](https://github.com/MSTEWARDSON/LinkStatus/issues/16)| [0b4f5cb](https://github.com/MSTEWARDSON/WISA/commit/fffc81cf06febdadf444513d1370c00ac20cd720) |
| Yuan-Hsi Lee | https://dev.to/yuanleemidori/git-remote-192p | [issue#20](https://github.com/abuZayed15/check-link/issues/20) | [42f554](https://github.com/abuZayed15/check-link/commit/42f5548ce8d7dda12a947dfbe2fe1b08920126fe) |
| Minh Huy Nguyen | https://x7z.net/lab04-osd600 | [24](https://github.com/sanji11/find-broken-link/issues/24) | [463e05e](https://github.com/sanji11/find-broken-link/pull/25/commits/463e05e7dfb6689b53ac6e29aea5bb1f4a5cc477) |
| Thomas-Jayrell LeBlanc | https://tjstavern24697521.wordpress.com/2020/10/18/lab-4-ignoring-urls-but-not-git-remote-issues/ | [9](https://github.com/sonechca/Dead_Link_Checker/issues/9) | [58a2dfd](https://github.com/sonechca/Dead_Link_Checker/commit/58a2dfd6a4e3504de1c4330864ac09de4ca7f2ed) |
| Thanh Tien Phat Nguyen | To be updated | [6](https://github.com/PedroFonsecaDEV/URLpilgrim/issues/6) | [ddeb53e](https://github.com/PedroFonsecaDEV/URLpilgrim/commit/ddeb53ea4fcc8cc2c4330e85543b252be4e104f0) |
| Wei Huang | https://weihuangosd.blogspot.com/2020/10/git-remote.html | [7](https://github.com/tianlangwu/urlStatusChecker/issues/7) | [b7ab995](https://github.com/tianlangwu/urlStatusChecker/commit/b7ab995e9fa0c6802c4e5db093b8bdadcbdb377e) |
| Joey Assal| https://osd600-joey-assal.blogspot.com/2020/10/osd600-lab-5.html | [15](https://github.com/joey2031/OSD600-Release0.1/issues/15) [9](https://github.com/strawberries73/OSD600-Journey-on-rocky-trails/issues/9) | [95c7](https://github.com/joey2031/OSD600-Release0.1/commit/6a15d742bc5d3e68da964d766d04ea38ff8f18a5)
|Raymond Rambo| https://dev.to/fluentinstroll/let-s-merge-a-remote-26j0 | [1](https://github.com/Joy3van/linked-out/issues/1) | To be updated |
| Zongwei Yang| https://dev.to/yzwdroid/lab-4-reinvent-pr-by-remote-repos-alo | [issue-16](https://github.com/MSTEWARDSON/LinkStatus/issues/16) | [c1a7d4e](https://github.com/MSTEWARDSON/LinkStatus/commit/c1a7d4ef8ad6e52c344f29a7d25c1fb9b61c9849) [5d0d3376](https://github.com/MSTEWARDSON/LinkStatus/commit/5d0d337634c3ef6e63bf4f28d19a475667460b7d) |
| Kimin Lee | https://dev.to/klee214/add-i-ignore-option-to-insane-cli-finding-broken-url-cli-program-a9h | [issue-10](https://github.com/VietnameZe/insane-cli/issues/10) | To be updated (PR)[3c0fe4d](https://github.com/klee214/insane-cli/commit/3c0fe4d73370d395f7dd890791583df4ff38a7c0)
Anthony Slater | [dev.to/slaterslater](https://dev.to/slaterslater/checking-links-ignoring-domains-5fk6) | [11](https://github.com/TDDR/checkThatLink/issues/11) | [246ca6b](https://github.com/TDDR/checkThatLink/commit/246ca6b20ebf0e92c4e459e12b2da23154f09e07) 
| Nesa Bertanico | [Ignore-Me-Not](https://nesabyte.wordpress.com/2020/10/18/ignore-me-not/) | [issue-13](https://github.com/NathanPang001/PYLinkChecker/issues/13) | [a88601f](https://github.com/NathanPang001/PYLinkChecker/pull/14/commits/a88601f72ae52ef830e784d81135ed422b819ce1) |
| Palak Chawla | https://palak-chawla.blogspot.com/2020/10/lab-4-hustle.html | [Issue-6](https://github.com/Shinh18/urltester/issues/6) | [bf4e7d3](https://github.com/chawlapalak/urltester/commit/bf4e7d3cf786e1d7a8af1c9a3e0f47bdf92cd151) , [f583339](https://github.com/chawlapalak/urltester/commit/f583339fc0e1d26c9c202133027c89ef1f948cac) , [4de3280](https://github.com/chawlapalak/urltester/commit/4de3280fe49cccc1dd008f8349c6714e8aad0f27)|
| Jasper Mui | https://muioverflow.wordpress.com/2020/10/18/ignore-url-features/ | [Issue-10](https://github.com/lixiaoqity/testLink/issues/10) | [c43befc](https://github.com/lixiaoqity/testLink/commit/c43befc3e8fbc74a33723df89890f9ad25f28abd) |
| Joel Azwar | https://joelazwaros.blogspot.com/2020/10/im-almost-git-ting-it.html | [Issue-10](https://github.com/Jasper-Mui/me-check-links/issues/10) | [30e9766](https://github.com/Jasper-Mui/me-check-links/commit/30e9766d055c26a72445817ce381966d1e8231f8) |
| Xiaolu(Isabella) Liu | https://dev.to/isabellaliu77/another-format-of-pr-which-i-am-not-a-fan-of-3f3c | [issue-7](https://github.com/yzwdroid/goURL/issues/7) | [a41b2d6](https://github.com/yzwdroid/goURL/commit/a41b2d69552eff8c0554c984f6a2ea2c7a7e8bdb) |
| Royce Ayroso-Ong | https://medium.com/@roycedev/upstream-without-a-paddle-8114571da80e | [8](https://github.com/rubyAnneB/linkReaper-cli/issues/8) | [2730676](https://github.com/rubyAnneB/linkReaper-cli/commit/27306765546ced268b3d35c877e2409f1f492b69) |
| Jennifer Croft | https://dev.to/strawberries73/osd600-lab4-remotes-and-merges-1fde | [Issue-9](https://github.com/joey2031/OSD600-Journey-on-rocky-trails/tree/issue-9) | [0268201e](https://github.com/joey2031/OSD600-Journey-on-rocky-trails/pull/1/commits/0268201e996cf7f8ab6d5f82a33aea306d0de178) |
| Abdulbasid Guled | https://dev.to/hyperthd/lab-4-fetch-merge-commit-push-pull-just-do-them-all-39am | https://github.com/Metropass/url_tester/issues/12 | [e8e7d243](https://github.com/Metropass/url_tester/commit/e8e7d243a71ded64c1ffd6e77e7e1f7bf769833f) |
Mohammed Ahmed (Mo) | https://medium.com/@moho472/lab-4-git-galore-4ca61631da2a | https://github.com/HyperTHD/URLAutomationMachine/issues/6 | [d1bd9813](https://github.com/HyperTHD/URLAutomationMachine/commit/d1bd98132331589bd02d8064f095f7a81c61b562),[e40a0b](https://github.com/HyperTHD/URLAutomationMachine/commit/e40a0b10aa5437b0aca43c226edb5159a141e80c),[b5805ebb](https://github.com/HyperTHD/URLAutomationMachine/commit/b5805ebb6a8a97744d133ef6bd0859260f155cf4),[da794afe](https://github.com/HyperTHD/URLAutomationMachine/commit/da794afe500734c49ffa0d319152ca42c6625b37),[0693862](https://github.com/HyperTHD/URLAutomationMachine/commit/069386228d7c44e3b06575da194eedf2dd2b1bc7)
| Philip Golovin | https://1jz.tech.blog/2020/10/18/remotes-and-merges/ | [3](https://github.com/zg3d/fireLinker/issues/3) | [78b1f8d](https://github.com/zg3d/fireLinker/commit/78b1f8da49a2cc4f43580c382ca246421b0abe1a), [7f1e948](https://github.com/zg3d/fireLinker/commit/7f1e948f5cb173cec23e4e6b7ccbfba5d7bb6890) |
|Zong Jin Jiang|https://zjjiang2.blogspot.com/2020/10/lab-4-blog.html|[14](https://github.com/Wei-J-Huang/dlcheck/issues/14)|[8b754dec](https://github.com/Wei-J-Huang/dlcheck/commit/8b754dec0277ea3a8288fe0fdb7796e9a72044fe)|
| Mohammed Niaz Ul Haque | https://dev.to/niazulhaque/well-just-remot-ed-hacktober-updates-exam-weeeeeek-4fai | [13](https://github.com/jiyoungsin/OSD_A1_Tool/issues/13) | [a4e9a5b17](https://github.com/Niaz-Ul-Haque/OSD_A1_Tool/commit/a4e9a5b173604ed93d42bc441f0f28899c6211eb)
|Pedro Fonseca|https://medium.com/@pedrofonsecadev/git-df5350ce1c26|[11](https://github.com/StellaJung-Student/http-parser/issues/11)| [ddeb53ea](https://github.com/PedroFonsecaDEV/URLpilgrim/commit/ddeb53ea4fcc8cc2c4330e85543b252be4e104f0)|
| Matthew Ross | [Why Ignoring Is Useful](https://os-discovery.blogspot.com/2020/10/why-ignoring-is-useful.html) | [Issue 6](https://github.com/AbdulMAbdi/deadOrNot/issues/6) | [5fc3af1e](https://github.com/matt-ross16/CheckMyLinks/commit/5fc3af1ea995cb46ade76054a2d63dc1ff5edfbd), [fa957a5c](https://github.com/matt-ross16/CheckMyLinks/commit/fa957a5c590197aa2ccefffdf5e4e64858620d64), [9108e020](https://github.com/matt-ross16/CheckMyLinks/commit/9108e020d7ab19d5a84a4975a5543e5e94c283d0), [62871daf](https://github.com/matt-ross16/CheckMyLinks/commit/62871dafc2d6ec76fb888eb3c9af758f3a840389) |
| Nathan Pang | https://osdnathanp.wordpress.com/2020/10/19/lab-4/ | [Issue 7](https://github.com/HenryZerocool/henz-cli/issues/7) | [0cd04cc3](https://github.com/NathanPang001/henz-cli/commit/0cd04cc3ea8390799cb52e179829073ced14713f) |
| Mamadou Diallo | https://mamadou--diallo.blogspot.com/2020/10/lab-4-git-remotes-and-marges.html | [Issue 11](https://github.com/eunbeek/findBrokenGlass/issues/11) | [f8392ba](https://github.com/eunbeek/findBrokenGlass/pull/12/commits/f8392ba96188cf9e5be7f2d7e9f679eb61f69b17) |
|Ruby Anne Bautista|https://medium.com/@rabautista/its-not-a-pr-1409c302c26c|https://github.com/rjayroso/haystack-link-checker/issues/15|[d567080](https://github.com/rjayroso/haystack-link-checker/commit/d56708061abaee143b049bddcf1f20133f1884aa)|
| Devansh Shah | https://dev.to/zg3d/git-remote-ignores-all-features-3n39 | https://github.com/tonyvugithub/GoURLsCheckerCLI/issues/11 | [93f96f3](https://github.com/tonyvugithub/GoURLsCheckerCLI/commit/93f96f39e57e309c14137a2eb8c7709ac715c2fc) |
| Abdul Abdi | https://abdulosd.blogspot.com/2020/11/remotesandmerges.html | [Issue 14](https://github.com/matt-ross16/CheckMyLinks/issues/14) | [5fc3af1](https://github.com/matt-ross16/CheckMyLinks/commit/5fc3af1ea995cb46ade76054a2d63dc1ff5edfbd) |