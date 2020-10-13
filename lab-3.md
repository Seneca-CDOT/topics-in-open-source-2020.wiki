# Lab 3

## Due Date

Friday Oct 9 by Midnight.

## Overview

This week we are going to practice using git to manage multiple simultaneous changes, and git merges.  To do this we'll continue to add some features to our link checker repos. This lab will help you practice the following:

- creating branches to work on new features and fix bugs
- working on code changes in parallel
- adding features to existing code
- using `git merge`
- fixing merge conflicts
- how to find and identify commits on GitHub

## Step 1. Pick your Features

You are going to make changes to your repo.  Pick at least 2 of the following features to add to your project:

1. Make sure the program honours the `CLICOLOR` environment variable.  If `CLICOLOR=1` is set, the program can use colours in the output.  If `CLICOLOR=0` is set, do not output any colour.
1. Make sure that the program exits with an appropriate error code.  If there are no errors (all links are good), exit with `0`.  Otherwise, exit with a non-zero exit code.
1. Add a `-j`, `--json`, and/or `\j` flag, which causes the program to output JSON.  The JSON output should look like `[ { "url": 'https://www.google.com', "status": 200 }, { "url": 'https://bad-link.com', "status": 404 } ]`
1. Support `--all`, `--good`, and `--bad` flags.  The `--all` flag is the default, and if none of these are present, it will display good and bad URLs.  The `--good` flag causes only good URLs to get displayed; the `--bad` flag causes only bad URLs to get displayed.

In your project's GitHub repo, file Issues for each of the features, and discuss the changes you will make.

## Step 2. Create Topic Branches

For each of your features, create a new branch.  For example, if you filed Issue #10 and Issue #11 you need to create 2 new branches off of `master`:

```sh
$ git checkout -b issue-10 master
$ git checkout -b issue-11 master
```

All work for Issue #10 should happen on the `issue-10` branch.  All work for Issue #11 should happen on the `issue-11 branch`.

None of your work should happen on `master`!  All work should be done on one of the **topic branches** you just made.

## Step 3. Implement Your Features

Throughout the week work on your two features.  You are free to discuss strategies and ideas with your classmates, but you must do your own work in the respective branches you created above (no pull requests this time, sorry!).

Your two features will likely involve modify the same code.  This is fine and to be expected.  Resist the desire to share any code between branches!  Keep all work for each feature in its own topic branch, and touch as little code as possible in each branch.

You can work on the features one after the other, or in parallel.  With software, it's common and often helpful to do more than one thing at a time: if you get stuck on one, you can switch to the other.

## Step 4. Merge You First Feature Branch

When you have completed both features, and each branch contains the necessary code, it's time to merge.

Switch to your `master` branch and merge the first feature branch (e.g., issue-10):

```sh
$ git checkout master
$ git merge issue-10
```

This merge should go smoothly, and assuming you haven't changed anything on `master` since you created your branches, git will do a `fast-forward` merge.  Confirm that it did.  If it didn't, determine why not.

## Step 5. Merge You Second Feature Branch

After you've merged your first branch, it's time to merge the second (e.g., `issue-11`) into `master`:

```sh
$ git checkout master
$ git merge issue-11
```

This merge will likely require a `three-way recursive` merge, since git can't `fast-forward` your `master` branch.  You may also need to deal with merge conflicts.

Make sure you fix any/all merge conflicts before you complete the merge.

When you're done, the `master` branch should contain the code for both feature branches, and both features should be working.  Make sure your merges didn't break anything! 

Test, test, test, and test again.  Is the `master` branch still working?  Do you need to fix anything before going to the next step?  If so, commit to `master` to correct the problem(s).  Keep track of this, and discuss in your blog below.

## Step 6. Push your Master Branch to GitHub

Push your fully merged and tested `master` branch to GitHub:

```sh
$ git push origin master
```

## Step 7. Close your Issues

Close your original issues, and provide a link in the comments to the merge commit on GitHub that closes the feature.  On GitHub the URL for a commit follows this format:

https://github.com/username/project-name/commit/commit-sha

For example, the `ddeaf180` commit for this repo is at:

https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca

When you close your issue, add a comment like this:

> Closed by https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca

## Step 8. Write a Blog Post

Write a blog post about the process of working in parallel branches in your project.  In your post, include links to everything you discuss (e.g., the project repo, your issues, your merge commits).

Discuss what you did, the changes you made for your features, and the process of doing your merges.  What problems did you have?  What did you learn?  What would you do differently next time?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Issues URLs | Merge Commit URLs |
|---------------|-------------------------|---------------|-------------------------------|
|Example Name   | https://example.com/blog/1 | [10](https://github.com/example/tool-name/issues/10), [11](https://github.com/example/tool-name/issues/11) | [ddeaf180](https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca), [10b146ff](https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/10b146ff54a196bfbd120322d0a7fa56b8070892) |
| Chris Pinkney | https://dev.to/chrispinkney/merging-makes-the-spice-flow-4be6 | [19](https://github.com/chrispinkney/He-s-Dead-Jim/issues/19), [21](https://github.com/chrispinkney/He-s-Dead-Jim/issues/21) | [f3cd3bb](https://github.com/chrispinkney/He-s-Dead-Jim/commit/f3cd3bb7c724006a10d83382c8005dc0f3e808df), [57829ef](https://github.com/chrispinkney/He-s-Dead-Jim/commit/57829ef3995542702e66256786ec4d3c06174f7f) |
| Eunbee Kim | https://ekim105.wordpress.com/2020/10/06/branch-merge/ | [09](https://github.com/eunbeek/findBrokenGlass/issues/9), [10](https://github.com/eunbeek/findBrokenGlass/issues/10) | [f84d593](https://github.com/eunbeek/findBrokenGlass/commit/f84d593c4fda4f8997b316cc08018934277a4df8), [685bb8a](https://github.com/eunbeek/findBrokenGlass/commit/685bb8adc3655120971da62e6d46dccacf2fa10f)|
| Matthew Stewardson | https://matthew-k-stewardson.blogspot.com/2020/10/week-4-lab-3.html#more | [11](https://github.com/MSTEWARDSON/LinkStatus/issues/11) [12](https://github.com/MSTEWARDSON/LinkStatus/issues/12)| [7501097](https://github.com/MSTEWARDSON/LinkStatus/commit/7501097ecd269e4b15b98b4f32842b239d2e8184) [34d6383](https://github.com/MSTEWARDSON/LinkStatus/commit/34d63836ebb704ea7e68a5c95f5d2910ec465e6d) |
| Plamen Velkov | https://plamenvelkovtech.blogspot.com/2020/10/the-merge-conflicts-of-life.html | [12](https://github.com/pyvelkov/DeadLinkage/issues/12), [13](https://github.com/pyvelkov/DeadLinkage/issues/13) | [047f007](https://github.com/pyvelkov/DeadLinkage/commit/047f007e1c4dff58a8bc1f57bbcc842f0909e6c0), [7524089](https://github.com/pyvelkov/DeadLinkage/commit/752408928ddc8cb153719397a13526996af76fa5) |
|Ekaterina Grinberg| https://medium.com/@egrinberg/lab-3-dps909-a8cf8861fc41 | [4](https://github.com/egrinberg/Utest/issues/4), [5](https://github.com/egrinberg/Utest/issues/5) | [00f2e72](https://github.com/egrinberg/Utest/commit/00f2e72fc975651453f2171c132bcc3550ed7261),[e9e8c02](https://github.com/egrinberg/Utest/commit/e9e8c028da10338c013cced22d6be626f1af1164) |
|Mohammed Niaz Ul Haque | https://dev.to/niazulhaque/hacktober-updates-did-a-three-way-recursive-merge-3onc | [14](https://github.com/Niaz-Ul-Haque/nlinks/issues/14), [15](https://github.com/Niaz-Ul-Haque/nlinks/issues/15) | [d6ed1c](https://github.com/Niaz-Ul-Haque/nlinks/commit/d6ed1cb89ac36da87a0267d2dc3f401cd4874c6d), [e255d4](https://github.com/Niaz-Ul-Haque/nlinks/commit/e255d439e4ad1769cdd5216118fbc34aea96e996)|
|Michael Brackett | https://dev.to/mljbrackett/osd600-lab3-4le5 | [5](https://github.com/MLJBrackett/link-check/issues/5), [6](https://github.com/MLJBrackett/link-check/issues/6) | [29b2563](https://github.com/MLJBrackett/link-check/commit/29b2563496f220add824f658454bd5d04aa8bf8d), [2e506df](https://github.com/MLJBrackett/link-check/commit/2e506df858ecd9d9eebd75209ec407687e8feada)|
|Roger Yu| https://ryudeveloper.wordpress.com/2020/10/07/lab-3-the-benefits-of-git/ | [9](https://github.com/rogercyyu/cligon-url-checker/issues/9), [10](https://github.com/rogercyyu/cligon-url-checker/issues/10) | [6f8a25f6](https://github.com/rogercyyu/cligon-url-checker/commit/6f8a25f6b9ca80bb39d2f78999bbe2cdc3445f2c), [0561e2c9](https://github.com/rogercyyu/cligon-url-checker/commit/0561e2c9e1249f4fa0c047e5c9af717081b034d5)|
|Tim Roberts | [https://dps909tddr.tech.blog/lab-3-mix-master-merge/](https://dps909tddr.tech.blog/lab-3-mix-master-merge/) | [9](https://github.com/TDDR/checkThatLink/issues/9), [10](https://github.com/TDDR/checkThatLink/issues/10) | [511cebf](https://github.com/TDDR/checkThatLink/commit/511cebf2e30c284a8da9f28f6e77e0575f42a842), [7f549e4](https://github.com/TDDR/checkThatLink/commit/7f549e4993ab95192e37d39fc51391ef5a9ade68) |
| Philip Golovin | https://1jz.tech.blog/2020/10/07/merge-conflicts-can-git-out-of-my-face/ | [13](https://github.com/1jz/WISA/issues/13), [14](https://github.com/1jz/WISA/issues/14) | [b9f208b](https://github.com/1jz/WISA/commit/b9f208b24831a3621401a16bc80ac20a3c1dca87), [661b7b7](https://github.com/1jz/WISA/commit/661b7b70d5e8518d560ed6d8ecca12199e8146e4)
| Kimin Lee | https://dev.to/klee214/added-new-features-to-findbreakurl-cli-program-ijl | [7](https://github.com/klee214/findBreakURL/issues/7), [8](https://github.com/klee214/findBreakURL/issues/8) | [145fb45](https://github.com/klee214/findBreakURL/commit/145fb45), [2dc664c](https://github.com/klee214/findBreakURL/commit/2dc664c)
| Junyong Liu | https://jliu396.blogspot.com/2020/10/osd-lab3-git-merge.html | [5](https://github.com/tianlangwu/urlStatusChecker/issues/5), [6](https://github.com/tianlangwu/urlStatusChecker/issues/6) | [43852db](https://github.com/tianlangwu/urlStatusChecker/commit/43852dbe70e72277c03dbd4c357895731145cf0b), [c3af227](https://github.com/tianlangwu/urlStatusChecker/commit/c3af22743257d61958eeb22293f72a6d1fd173e4)
| Khoi Nguyen Vu (Tony) | https://medium.com/@tonyknvu/git-merge-succeeded-wait-which-branch-i-am-on-again-omg-not-master-git-reset-a2c5f56969a8 | [8](https://github.com/tonyvugithub/GoURLsCheckerCLI/issues/8) , [9](https://github.com/tonyvugithub/GoURLsCheckerCLI/issues/9) | [a5ed9a0](https://github.com/tonyvugithub/GoURLsCheckerCLI/commit/a5ed9a0bc5b5fc694eef5b27973cbe38bd6c869f) , [c64d283](https://github.com/tonyvugithub/GoURLsCheckerCLI/commit/c64d283473be509d7ef08f2b31dab4bee329d0e3) |
| Thanh Tien Phat Nguyen | https://dev.to/phast184/new-branches-growing-from-the-tree-2g3n| [8](https://github.com/phast184/link-checker-tool/issues/8), [9](https://github.com/phast184/link-checker-tool/issues/9) | [8ea03cc](https://github.com/phast184/link-checker-tool/commit/8ea03cc3404ad03cbf1ac20de9102acb289ec6b3), [12c3da6](https://github.com/phast184/link-checker-tool/commit/12c3da6789b14c0315f90674c73fba61f823223d)
| Joel Azwar | https://joelazwaros.blogspot.com/2020/10/journeying-through-git-merging.html | [11](https://github.com/joelazwar/linkChek/issues/11), [12](https://github.com/joelazwar/linkChek/issues/12) | [8ed9611](https://github.com/joelazwar/linkChek/commit/8ed9611d203176a797fd224b8e627042cfec77ee), [139ba35](https://github.com/joelazwar/linkChek/commit/139ba359a3dedc154956fae1335a549f7d8e02e0)
| Jie Yang | https://jyangblogs.wordpress.com/2020/10/08/how-to-fix-a-conflict-when-merge-a-git-commit/ | [11](https://github.com/jossiey/LinkChecker-CmdLC/issues/11), [12](https://github.com/jossiey/LinkChecker-CmdLC/issues/12) | [47394cd](https://github.com/jossiey/LinkChecker-CmdLC/commit/47394cd3610e37d118b1b3908e7446fc7f7712a8), [51590b2](https://github.com/jossiey/LinkChecker-CmdLC/commit/51590b282ccb58a0f85196ab465026478817a027)|
| Jennifer Croft | https://dev.to/strawberries73/osd600-lab-3-2-more-features-kg8 | [5](https://github.com/strawberries73/OSD600-Journey-on-rocky-trails/pull/5), [6](https://github.com/strawberries73/OSD600-Journey-on-rocky-trails/pull/6) | [7acf23a](https://github.com/strawberries73/OSD600-Journey-on-rocky-trails/commit/7acf23aef89e09364a5a71b0b5c5a97f15f35905), [5e6bd29](https://github.com/strawberries73/OSD600-Journey-on-rocky-trails/commit/5e6bd29f9c059087d51106d2101a0ba0af94eb2b) |
| Hyunji Lee | https://hyunjijanelee.blogspot.com/2020/10/lab3-add-features.html | [10](https://github.com/hyunjiLeeTech/URL-FI/issues/10), [11](https://github.com/hyunjiLeeTech/URL-FI/issues/11) | [8c7bd73](https://github.com/hyunjiLeeTech/URL-FI/commit/8c7bd7351952aaa5fc1e35dd448a12b6aee74efb), [83e84fd](https://github.com/hyunjiLeeTech/URL-FI/commit/83e84fd19816fdd8dd5951801a6e673a6162bea7) |
Joseph (Joey) Assal | https://osd600-joey-assal.blogspot.com/2020/10/osd600-lab-3.html |[9](https://github.com/joey2031/OSD600-Release0.1/issues/9), [10](https://github.com/joey2031/OSD600-Release0.1/issues/10) | [027124f](https://github.com/joey2031/OSD600-Release0.1/commit/027124f02a82763ef2a4e6951cb6d9f206c242a5), [7709247](https://github.com/joey2031/OSD600-Release0.1/commit/7709247ab21cd08de6a73561d9c44ab6a83ca361)
| Mintae Kim | https://mintaedotblog.wordpress.com/2020/10/09/lab3-add-new-features-with-multiple-branches/ | [6](https://github.com/sonechca/Dead_Link_Checker/issues/6), [8](https://github.com/sonechca/Dead_Link_Checker/issues/8) | [94d5c87](https://github.com/sonechca/Dead_Link_Checker/commit/94d5c878a6dbb4460a06518cb27e5a549db0833a), [9d0e064](https://github.com/sonechca/Dead_Link_Checker/commit/9d0e064928df75b5abe224f8a9baa0b28ba39892)|
| Thomas-Jayrell LeBlanc | https://tjstavern24697521.wordpress.com/2020/10/08/lab-3-merging/ | [5](https://github.com/IcemanEtika/deadlinkz/issues/5), [4](https://github.com/IcemanEtika/deadlinkz/issues/4) | [290712e](https://github.com/IcemanEtika/deadlinkz/commit/290712ed0c1ac7c45994cfe3cf29e5beec495fb0), [3cb8afa](https://github.com/IcemanEtika/deadlinkz/commit/3cb8afafe9cd913b2566f3914c55a456195fa529)|
| Paul Sin | https://osd600.blogspot.com/2020/10/lab-3.html | [9](https://github.com/jiyoungsin/OSD_A1_Tool/issues/9), [10](https://github.com/jiyoungsin/OSD_A1_Tool/issues/10) | [7c7ce96](https://github.com/jiyoungsin/OSD_A1_Tool/commit/7c7ce96c2e074c0ff12c2d61fea15b48dae4a259), [6576cf1](https://github.com/jiyoungsin/OSD_A1_Tool/commit/6576cf15315e293237410512e5a4fee61341a7ff)|
| Royce Ayroso-Ong | https://medium.com/@roycedev/merging-it-all-together-6309329c8ff8 | [12](https://github.com/rjayroso/haystack-link-checker/issues/12), [13](https://github.com/rjayroso/haystack-link-checker/issues/13) | [a15b818](https://github.com/rjayroso/haystack-link-checker/commit/a15b8189ff195b63035ca18ea650358b452ca14c), [4b72f6a](https://github.com/rjayroso/haystack-link-checker/commit/4b72f6a1293086b579669261f2b3f087231c5587) |
| Abdulbasid Guled | https://dev.to/hyperthd/lab-3-why-make-prs-when-you-can-just-merge-everything-together-54g6 | [4](https://github.com/HyperTHD/URLAutomationMachine/issues/4), [5](https://github.com/HyperTHD/URLAutomationMachine/issues/5) | [b10e5e4](https://github.com/HyperTHD/URLAutomationMachine/commit/b10e5e4924716d21df1302f19f11baf91d8e6441), [6d19820](https://github.com/HyperTHD/URLAutomationMachine/commit/6d19820a063e571150935a6ad7f879a4ed1bb64c) |
| Yuan-Hsi Lee | https://dev.to/yuanleemidori/resolving-conflict-2ch5 | [issue #11](https://github.com/yuanLeeMidori/OSD600.GoodLinkOrBadLink/issues/11) and [issue #12](https://github.com/yuanLeeMidori/OSD600.GoodLinkOrBadLink/issues/12) | [5329c](https://github.com/yuanLeeMidori/OSD600.GoodLinkOrBadLink/commit/5329c8c2557c6d1730e94cd27a0fa3605a33fcf6) and [53727](https://github.com/yuanLeeMidori/OSD600.GoodLinkOrBadLink/commit/53727ba328d6d765bf82155845e74011ec9f8e3a) |
| Nesa Bertanico | https://nesabyte.wordpress.com/2020/10/09/happily-ever-after-merging/ | [11](https://github.com/NesaByte/Bapples/issues/11) , [12](https://github.com/NesaByte/Bapples/issues/12) | [e224a26](https://github.com/NesaByte/Bapples/commit/e224a26f883c7b84fd9408c19019da1c6e32f164) [5054ef1](https://github.com/NesaByte/Bapples/commit/5054ef10fc003ffb6a2e78fd78476f785133ef35) | 
| Minh Huy Nguyen | https://x7z.net/lab03 | [8](https://github.com/VietnameZe/insane-cli/issues/8), [9](https://github.com/VietnameZe/insane-cli/issues/9) | [a14e3c2](https://github.com/VietnameZe/insane-cli/commit/a14e3c296df086b719e9670bbe2824d0b6219189), [93cdeec](https://github.com/VietnameZe/insane-cli/commit/97fc039c5e00752ba3832c609debf211e7a33324) | 
| Nathan Pang | https://osdnathanp.wordpress.com/2020/10/09/lab-3/ | [9](https://github.com/NathanPang001/PYLinkChecker/issues/9), [10](https://github.com/NathanPang001/PYLinkChecker/issues/10) | [9d2cc5e4](https://github.com/NathanPang001/PYLinkChecker/pull/11/commits/9d2cc5e43afd8ed37f91808d798b7f4c74927650), [d2b8aae3](https://github.com/NathanPang001/PYLinkChecker/pull/12/commits/d2b8aae39ae3fdc131ad46a011fc4b104f7279e3) | 
|Ruby Anne Bautista|https://medium.com/@rabautista/decluttering-the-desktop-7f10c19b350b|[4](https://github.com/rubyAnneB/linkReaper-cli/issues/4), [5](https://github.com/rubyAnneB/linkReaper-cli/issues/5)| [d4888d3](https://github.com/rubyAnneB/linkReaper-cli/commit/d4888d3b80568d5a4f8208744b4936496146d0fe), [c49a52b](https://github.com/rubyAnneB/linkReaper-cli/commit/c49a52b5051b2eae369cfe952dd00f83f84b3cc0)
|Wei Huang | https://weihuangosd.blogspot.com/2020/10/merging-branches.html | [12](https://github.com/Wei-J-Huang/dlcheck/issues/12), [13](https://github.com/Wei-J-Huang/dlcheck/issues/13) | [8775371](https://github.com/Wei-J-Huang/dlcheck/commit/8775371348a41288fcd976caab03a92fecf2dbc3?branch=8775371348a41288fcd976caab03a92fecf2dbc3&diff=unified), [6f4b9f0](https://github.com/Wei-J-Huang/dlcheck/commit/6f4b9f0705e9eadf29e19af4add886b5baa960b9)
| Leon Li | https://gonewiththewind1982.blogspot.com/2020/10/study-git-merge-in-lab3.html | [8](https://github.com/lixiaoqity/testLink/issues/8), [9](https://github.com/lixiaoqity/testLink/issues/9) | [22e6937](https://github.com/lixiaoqity/testLink/commit/fa9526c64938c070973fc1c73d6c18131bfccd14), [286f97c](https://github.com/lixiaoqity/testLink/commit/286f97c2028f460c6945b531e7a6c1bcb0f32260), [a9ce692](https://github.com/lixiaoqity/testLink/commit/a9ce692b7f64a6bdae075105b7336abd76b3aa31) | 
| Stella Jung | https://sostellajung.blogspot.com/2020/10/how-to-handle-conflicts-of-git.html | [8](https://github.com/StellaJung-Student/http-parser/issues/8), [9](https://github.com/StellaJung-Student/http-parser/issues/9) | [ee731f1](https://github.com/StellaJung-Student/http-parser/commit/ee731f15cb26167f136389da4d4ad9f8efcff4c7), [4781c5f](https://github.com/StellaJung-Student/http-parser/commit/4781c5fe55e45c7ca0870e6f0aa0ca50fe94444c) | 
| Jongwon Jang | https://jongwon-jang.blogspot.com/2020/10/w4-lab-3.html | [5](https://github.com/jongwon-jang/detectURL/issues/5), [6](https://github.com/jongwon-jang/detectURL/issues/6) | [9869105](https://github.com/jongwon-jang/detectURL/commit/9869105c5344935bde214d506c6e6380ea1178fb), [b5224c2](https://github.com/jongwon-jang/detectURL/commit/b5224c27272daf30dd5517babda2334a585288b3) | 
| Bing Pan | https://dev.to/bpan2/eclipse-wsl-2-git-37lf | [4](https://github.com/bpan2/httplinkchecker/issues/1), [5](https://github.com/bpan2/httplinkchecker/issues/2) | [936c08c6](https://github.com/bpan2/httplinkchecker/commit/936c08c6061a3564b004a0dca3b39125beb0083a), [ce0ebcb7](https://github.com/bpan2/httplinkchecker/tree/ce0ebcb7b19be7858b26ff5e0549674e462dc9ed)|
|Badal Sarkar| https://badalsarkar.ca/blog-opensource/opensource/Working-in-git-branch/|[4](https://github.com/badalsarkar/Blink/issues/4), [5](https://github.com/badalsarkar/Blink/issues/5)|[fa17345](https://github.com/badalsarkar/Blink/commit/fa1734513f69df4875633223d52a503a3435e8b1), [5953c58](https://github.com/badalsarkar/Blink/commit/5953c58c28c40ffa6cdc0d70a6eb1de68dea20cf)|
|Mohammed Ahmed (Mo)| https://medium.com/@moho472/lab-3-tree-err-git-branches-7495e2ea8e68|[Issue 8](https://github.com/Metropass/url_tester/issues/8),[Issue 9](https://github.com/Metropass/url_tester/issues/9)|[ 609716c ](https://github.com/Metropass/url_tester/pull/10),[ f75d9c5 ](https://github.com/Metropass/url_tester/pull/11) |
| Matthew Ross | [Now Featuring! - Lab 3](https://os-discovery.blogspot.com/2020/10/now-featuring.html) | [12](https://github.com/matt-ross16/CheckMyLinks/issues/12), [13](https://github.com/matt-ross16/CheckMyLinks/issues/13) | [8af7f5c](https://github.com/matt-ross16/CheckMyLinks/commit/8af7f5c916a501e1ec0de3151617b8e9daf853f7), [bf3ae26](https://github.com/matt-ross16/CheckMyLinks/commit/bf3ae26e9d93f3553012b68514c2814356c59fc6) |
| Sanjida Afrin | https://medium.com/@safrin2/not-a-fan-of-conflict-51e055303a90 | [20](https://github.com/sanji11/find-broken-link/issues/20), [21](https://github.com/sanji11/find-broken-link/issues/21) | [8b2f11f](https://github.com/sanji11/find-broken-link/commit/8b2f11f874e9263bce0c26d2c39cf4998a1f4b63), [8ab33eb](https://github.com/sanji11/find-broken-link/commit/8ab33eb540d63690005136799f9cf3778ad8e199) |
| Abu Zayed Kazi| https://www.abuzayed.ca/my-blog/osd600/2020/10/10/lab-3-merging-branches-in-github/| [16](https://github.com/abuZayed15/check-link/issues/16), [17](https://github.com/abuZayed15/check-link/issues/17) | [2020fc1](https://github.com/abuZayed15/check-link/commit/2020fc1f8d158fa78abfe5bf6808876956df6b85), [1a14fbc](https://github.com/abuZayed15/check-link/commit/1a14fbca78aff0e7066b598a8fdd4830a688dff9) |
| Henry Nguyen | https://dev.to/henryzerocool/parallel-features-with-git-1m8e | [5](https://github.com/HenryZerocool/henz-cli/issues/5), [6](https://github.com/HenryZerocool/henz-cli/issues/6) | [acede5](https://github.com/HenryZerocool/henz-cli/commit/acede5532d92d11fe40eb653f0705cc04f6012c9), [13108c](https://github.com/HenryZerocool/henz-cli/commit/13108cebb2ca9b6394b6694bc1e9668ff69998b0) |
Anthony Slater | <https://dev.to/slaterslater/adding-flag-support-to-gustavo-3aph> | [3](https://github.com/slaterslater/gustavo/issues/3), [5](https://github.com/slaterslater/gustavo/issues/5)  | [90599bc](https://github.com/slaterslater/gustavo/commit/90599bcfa5bea08f98125a8ddada87a5f956afe8),  [75da8d9](https://github.com/slaterslater/gustavo/commit/75da8d969a682dd1cb66a8c4e36cbe0b0c5a8bee)
| Jianpeng Zhang | <https://damontui.blogspot.com/2020/10/week4lab3.html> | [6](https://github.com/tuidamon/Webpage-status-checking-tool/issues/6), [5](https://github.com/tuidamon/Webpage-status-checking-tool/issues/5)  | [89e5486](https://github.com/tuidamon/Webpage-status-checking-tool/commit/89e5486245c3881fd0c05e9da709c6ebf7e5a4aa),  [99aa38d](https://github.com/tuidamon/Webpage-status-checking-tool/commit/99aa38d4cf85070629b21d6fbc679c00584b0122)
| Zongwei Yang | https://dev.to/yzwdroid/conflict-resolved-4gbe | [5](https://github.com/yzwdroid/goURL/issues/5), [6](https://github.com/yzwdroid/goURL/issues/6) |  [c034e12](https://github.com/yzwdroid/goURL/commit/c034e12e313b75170c37a6df7935642d82470a82), [081c227](https://github.com/yzwdroid/goURL/commit/081c227c0a5d7c576e3f4faa5004eb3ebe5e90b8)
| Pedro Antonio Fonseca Ferreira | https://medium.com/@pedrofonsecadev/working-on-parallel-branches-749a90e2e8b9 | [3](https://github.com/PedroFonsecaDEV/URLpilgrim/issues/3), [4](https://github.com/PedroFonsecaDEV/URLpilgrim/issues/4), [5](https://github.com/PedroFonsecaDEV/URLpilgrim/issues/5)| [0c7f27da](https://github.com/PedroFonsecaDEV/URLpilgrim/commit/0c7f27da), [6b5ed4cf](https://github.com/PedroFonsecaDEV/URLpilgrim/commit/6b5ed4cf)|
|Zong Jin Jiang| https://zjjiang2.blogspot.com/2020/10/lab-3-blog.html |[11](https://github.com/zjjiang2/project-checkurl/issues/11),[12](https://github.com/zjjiang2/project-checkurl/issues/12)|[ac42f85](https://github.com/zjjiang2/project-checkurl/commit/ac42f8517341ddf78a10a0bebe5f008ca71e59f7),[02b2b9b](https://github.com/zjjiang2/project-checkurl/commit/02b2b9b52e66267b7ec09d8c4199f7387b183645)|
| Isabella Liu | https://dev.to/isabellaliu77/merge-branches-into-master-1jg3 | [8](https://github.com/isabellaliu77/urlChecker/issues/8), [9](https://github.com/isabellaliu77/urlChecker/issues/9) | [795dea5](https://github.com/isabellaliu77/urlChecker/commit/795dea5ace416559d954af7dda1a962cd138e95b), [fa2a44a](https://github.com/isabellaliu77/urlChecker/commit/fa2a44a30eaf5f175a38f3d0410ce4d2c6496a41) |
| Mamadou Diallo | https://mamadou--diallo.blogspot.com/2020/10/creating-features-and-adding-them.html | [8](https://github.com/mamadou-diallo/HTML-Link-Reviewer-/issues/8), [7](https://github.com/mamadou-diallo/HTML-Link-Reviewer-/issues/7) | [4f2bd11](https://github.com/mamadou-diallo/HTML-Link-Reviewer-/commit/4f2bd1117633eed68c57bec1fae8344f08f68b41#diff-809723eb028f0daf452610742cdf2ae0), [9244790](https://github.com/mamadou-diallo/HTML-Link-Reviewer-/commit/92447905a3f554796a0e92c799a08df0d40dd0ce#diff-809723eb028f0daf452610742cdf2ae0) |
| Abdul Abdi | https://abdulosd.blogspot.com/2020/10/separatebrances.html| [4](https://github.com/AbdulMAbdi/deadOrNot/issues/4), [5](https://github.com/AbdulMAbdi/deadOrNot/issues/5) | [ca77f96](https://github.com/AbdulMAbdi/deadOrNot/commit/ca77f9615375a2949589d1a3c877a2212dba5e87), [a75a535](https://github.com/AbdulMAbdi/deadOrNot/commit/a75a535569a400e3ca2824fd743673694dc68fb1) |
| Jasper Mui | https://muioverflow.wordpress.com/2020/10/12/adding-more-feature-to-me-check-links/ | [8](https://github.com/Jasper-Mui/me-check-links/issues/8), [9](https://github.com/Jasper-Mui/me-check-links/issues/9)| [154c7aa](https://github.com/Jasper-Mui/me-check-links/commit/154c7aa036c517974e38e833e43534b4c65c0317), [ac280d8](https://github.com/Jasper-Mui/me-check-links/commit/ac280d859e9ee67263e8e1e5db160975206ca5ff) |
| Raymond Rambo | https://dev.to/fluentinstroll/link-checker-release-0-2-0-5970 | [5](https://github.com/fluentinstroll/Link-Checker/issues/5), [6](https://github.com/fluentinstroll/Link-Checker/issues/6) |[97653e5](https://github.com/fluentinstroll/Link-Checker/commit/97653e5d76eb557df4966fa55ee0de8e1ad3f690), [1fd0bfe](https://github.com/fluentinstroll/Link-Checker/commit/1fd0bfefcc0f8d9a164cf47f336560ec2e0f0593) |
| Devansh Shah |  https://dev.to/zg3d/working-with-branches-adding-features-4ne9 | | [dfed9bf](https://github.com/zg3d/fireLinker/commit/dfed9bf211b2b1a47d5322cf352f463162111c37), [86d1ede](https://github.com/zg3d/fireLinker/tree/86d1ede5d2cc3784886ea4a4b211bf6fa6f62169)|
| Palak Chawla| https://palak-chawla.blogspot.com/2020/10/lab-3-life.html | [9](https://github.com/chawlapalak/Url-Inspector/issues/9), [11](https://github.com/chawlapalak/Url-Inspector/issues/11) |[63895ca](https://github.com/chawlapalak/Url-Inspector/commit/63895ca140fa6720b8a07450440f0dc1585cf17d), [1f6ecd9](https://github.com/chawlapalak/Url-Inspector/commit/1f6ecd99e2e9b376b51d68bd14e681bd21214af5)|
| Muskan Shinh | https://muskanshinh.wordpress.com/2020/10/13/lab-3/ | [4](https://github.com/Shinh18/urltester/issues/4), [5](https://github.com/Shinh18/urltester/issues/5) | [6fb7a18](https://github.com/Shinh18/urltester/commit/6fb7a18e4a3fc199b8e4fce16b9e92ae1416ce59), [5778dfd](https://github.com/Shinh18/urltester/commit/5778dfde8d6e6aa14cda81706fe00ce474e03a4f) |
