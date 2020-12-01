# Lab 5

## Due Date

Friday October 23 by Midnight.

## Overview

This week we are going to practice rewriting git history.  We're also going to give our link checker project a bit of a clean-up, and start to refactor the code.

This lab will help you practice the following:

- creating branches to work on evolving your code
- refactoring existing code to make it easier to read, easier to maintain, and more modular
- using `git rebase` to rewrite history on a branch
- using `git commit --amend` to add things to a previous commit and update a commit message
- using `git merge`

**NOTE:** it is highly recommended that you watch this week's video on git rebasing before you start this lab.

## Understanding Refactoring

As code grows new features, the complexity of the code often grows with it.  We add features and in doing so we are forced to create new code paths, functions, classes, etc.  It's easy to start losing control of the code.

Refactoring is a technique for improving the structure of your code, *without altering its behaviour*.

## Walkthrough: An Example of How to Refactor

Imagine the following program in `file.js`, which defines, analyzes, and prints some data:

```js
// age group 0-19
let total1 = 15 + 16 + 17;
let average1 = (15 + 16 + 17) / 3;
console.log(`Case data for population age group 0-19: total=${total1} average=${average1}`);

// age group 20-39
let total2 = 56 + 2 + 67;
let average2 = (56 + 2 + 67) / 3;
console.log(`Case data for population age group 20-39: total=${total2} average=${average2}`);
``` 

Running our program produces the following output:

```sh
$ node file.js
Case data for population age group 0-19: total=48 average=16
Case data for population age group 20-39: total=125 average=41.666666666666664
```

The program works, but the code is not as good as it could be.  We need to add some additional age groups, and doing more "copy/paste" programming is only going to make things worse.  We really want to make this code easier to work with and understand.  Our goal is to keep the output the same, but improve the readability, maintainability, and structure of the code.

### Refactoring

There are [all kinds of common refactoring patterns](https://refactoring.com/catalog/) we could use, but let's focus on a couple of obvious improvements.  We're repeating a lot of code here, which is going to make it harder to change or maintain.  It would be nice if we could reduce the amount of duplication we're seeing.  Also, our naming is terrible, and it's taking too long to figure out what each line is doing.

Let's refactor and improve our code by [extracting functions](https://refactoring.com/catalog/extractFunction.html) [and classes](https://refactoring.com/catalog/extractClass.html) to avoid duplication, [renaming variables](https://refactoring.com/catalog/renameVariable.html), splitting into multiple files, etc.

### Step 1: Refactoring with Git, Creating a Refactoring Branch

Because we'll be making significant changes to our code, we want to be careful not to break our working program.  It might not be pretty, but at least it works!

Let's move our development off of the `master` branch and create a separate, and isolated `refactoring` branch:

```sh
git checkout -b refactoring master
```

Now we can commit changes as we go without fear of destroying our current program.  If at any time we need to quickly re-run our working program, we can `git checkout master` and everything will still be there.

### Step 2: Extracting a Function

Our program is calculating averages in multiple places and repeating the same code each time.  This is error prone, since we could make a mistake in one of the calculations.  Also, it's impossible to test our program's logic without manually testing every single instance of our average calculation (e.g., two of them could work, but a third could be wrong).

Let's *extract* this `average` functionality into its own function, which we can call in multiple places:

```js
// Calculate the average for a set of numbers
function average(...numbers) {
  let total = 0;
  let count = numbers.length;
  for(let i = 0; i < count; i++) {
    total += numbers[i];
  }
  return total / count;
}

// age group 0-19
let total1 = 15 + 16 + 17;
let average1 = average(15, 16, 17);
console.log(`Case data for population age group 0-19: total=${total1} average=${average1}`);

// age group 20-39
let total2 = 56 + 2 + 67;
let average2 = average(56, 2, 67);
console.log(`Case data for population age group 20-39: total=${total2} average=${average2}`);
``` 

This is getting better.  Instead of repeating our average calculation over and over, we're now able to do it once in a single function.  The name of the function helps us understand its purpose clearly, and if we get the calculation right, it will work perfectly every time we call it.

After testing that everything still works, we commit to our `refactoring` branch:

```sh
$ git add file.js
$ git commit -m "Extract average() function"
```

### Step 3: Extracting a Second Function

Our first refactoring step revealed that we're actually repeating ourselves in multiple places: our `average()` function requires a `total`, which we also need to calculate for each age group.

Luckily, we've already written the code for calculating a total, and can *extract* that too into a reusable function, which will simplify our `average()` implementation as well:

```js
// Calculate the total for a set of numbers
function sum(...numbers) {
  let total = 0;
  let count = numbers.length;
  for(let i = 0; i < count; i++) {
    total += numbers[i];
  }
  return total;
}

// Calculate the average for a set of numbers
function average(...numbers) {
  return sum(...numbers) / numbers.length;
}

// age group 0-19
let total1 = sum(15, 16, 17);
let average1 = average(15, 16, 17);
console.log(`Case data for population age group 0-19: total=${total1} average=${average1}`);

// age group 20-39
let total2 = sum(56, 2, 67);
let average2 = average(56, 2, 67);
console.log(`Case data for population age group 20-39: total=${total2} average=${average2}`);
```

This is even better.  We only have a single function for calculating totals and averages, and once we know they work, they will work everywhere.  If we find a bug in one of them, we can fix it once, and it will be fixed for the whole program.

After testing that everything still works, we commit to our `refactoring` branch a second time:

```sh
$ git add file.js
$ git commit -m "Extract sum() function, refactor average() to re-use sum()"
```

### Step 3: Extracting a Class

One of the things we're noticing about the code is that the total and average are closely connected: we end needing one to calculate the other, and we're having to type the same data over and over again.  Every time we type the same thing, or copy/paste code, it feels like it's too easy to make mistake.  It seems like this data is really part of something larger, and it might make more sense to combine it together into a single class:

```js
class Data {
  constructor(...numbers) {
    this.numbers = numbers;
  }

  // Calculate the total for the set of numbers
  sum() {
    let numbers = this.numbers;
    let total = 0;
    let count = numbers.length;
    for(let i = 0; i < count; i++) {
      total += numbers[i];
    }
    return total;
  }      

  // Calculate the average for the set of numbers
  average() {
    return this.sum() / this.numbers.length;
  }
}

// age group 0-19
let data1 = new Data(15, 16, 17);
console.log(`Case data for population age group 0-19: total=${data1.sum()} average=${data1.average()}`);

// age group 20-39
let data2 = new Data(56, 2, 67);
console.log(`Case data for population age group 20-39: total=${data2.sum()} average=${data2.average()}`);
```

This is great.  We've cut in half the number of times we have to enter the lists of data, which reduces the chances we make a mistake.  Now we're encapsulating our data in a single object that can manage the analysis without knowledge of the rest of the program.

After testing that everything still works, we commit to our `refactoring` branch a third time:

```sh
$ git add file.js
$ git commit -m "Refactor sum() and average() into a Data class"
```

### Step 3: Code Splitting

Our program isn't huge, but it's getting a bit larger than it needs to be.  Our new `Data` class is really something separate from our main program.  We decide to break our `file.js` into two files: our main program in `index.js`; and our `Data` class in `data.js`:

#### `data.js`

```js
class Data {
  constructor(...numbers) {
    this.numbers = numbers;
  }

  // Calculate the total for the set of numbers
  sum() {
    let numbers = this.numbers;
    let total = 0;
    let count = numbers.length;
    for(let i = 0; i < count; i++) {
      total += numbers[i];
    }
    return total;
  }      

  // Calculate the average for the set of numbers
  average() {
    return this.sum() / this.numbers.length;
  }
}

// Export our Data class
module.exports.Data = Data;
```

#### `index.js`

We need to rename `file.js` to `index.js` in git:

```sh
$ git mv file.js index.js
```

Now we can update its contents:

```js
// Import our Data class
const { Data } = require('./data');

// age group 0-19
let data1 = new Data(15, 16, 17);
console.log(`Case data for population age group 0-19: total=${data1.sum()} average=${data1.average()}`);

// age group 20-39
let data2 = new Data(56, 2, 67);
console.log(`Case data for population age group 20-39: total=${data2.sum()} average=${data2.average()}`);
```  

This is way better.  Our program is now made up of a few smaller units, each of which is easy to read and stands on its own.  Having programs split across multiple files also makes things easier when working with `git`, since it means there's less chance that two people will be working on the same line(s) in the same file(s).

After testing that everything still works, we commit to our `refactoring` branch a fourth time:

```sh
$ git add index.js data.js
$ git commit -m "Split file.js into index.js and data.js"
```

### Step 4: Improving Names

There's one last obvious improvement that we can make: our variable names are terrible.  Using names like `data1` and `data2` is often known as a "bad code smell."  Something is "off" with this, you can just sense it.  Names that have to be looked up in order to know what they are don't work (quick: which age group does `data2` store?).

Let's use better names for our data:

```js
// Import our Data class
const { Data } = require('./data');

// age group 0-19
let ageGroupUnder19 = new Data(15, 16, 17);
console.log(`Case data for population age group 0-19: total=${ageGroupUnder19.sum()} average=${ageGroupUnder19.average()}`);

// age group 20-39
let ageGroup20to39 = new Data(56, 2, 67);
console.log(`Case data for population age group 20-39: total=${ageGroup20to39.sum()} average=${ageGroup20to39.average()}`);
```

We can argue about the **best** names to use here, but no matter what we settle on, we've made a big improvement over `data2`.

After testing that everything still works, we commit to our `refactoring` branch a fifth time:

```sh
$ git add index.js
$ git commit -m "Rename age group variables to be more clear"
```

### Step 5: Rebasing and Squashing

Now that we've finished our refactoring, let's get ready to merge this work into `master`.  However, before we do, let's squash everything into a single commit.  It took us 5 commits to refactor this code, but the end product is really one single thing in our mind (i.e., we don't care about the steps it took, just the end result):

```
$ git rebase master -i
```

This will start an interactive rebase, opening our editor, and allowing us to specify what to do with each commit:

```
pick 4710009 Extract average() function
pick 0c01069 Extract sum() function, refactor average() to re-use sum()
pick fd8e932 Refactor sum() and average() into a Data class
pick f9d85bf Split file.js into index.js and data.js
pick bfac3d3 Rename age group variables to be more clear

# Rebase ac38daf..bfac3d3 onto ac38daf (2 commands)
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup <commit> = like "squash", but discard this commit's log message
# x, exec <command> = run command (the rest of the line) using shell
# b, break = stop here (continue rebase later with 'git rebase --continue')
# d, drop <commit> = remove commit
# l, label <label> = label current HEAD with a name
# t, reset <label> = reset HEAD to a label
# m, merge [-C <commit> | -c <commit>] <label> [# <oneline>]
# .       create a merge commit using the original merge commit's
# .       message (or the oneline, if no original merge commit was
# .       specified). Use -c <commit> to reword the commit message.
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
```

We want to squash the last 4 commits (`squash`) into the first (`pick`):

```
pick 4710009 Extract average() function
squash 0c01069 Extract sum() function, refactor average() to re-use sum()
squash fd8e932 Refactor sum() and average() into a Data class
squash f9d85bf Split file.js into index.js and data.js
squash bfac3d3 Rename age group variables to be more clear
```

After we save the file, `git` will create a new commit that uses the changes from all 5 commits in a single commit.  The log message will include the combined log messages of all 5 commits.

Try running `git log` to confirm that it worked.

### Step 5: Amending a Commit

Just as we finish our last step, we realize that our commit message wasn't quite right.  We really want to change it before we merge.  To do that, we'll do an amended commit:

```sh
$ git commit --amend
```

This will open your editor again with the previous log message, which we change like so:

```
Refactoring file.js to improve code maintainability:

  * Extract average() function
  * Extract sum() function, refactor average() to re-use sum()
  * Refactor sum() and average() into a Data class
  * Split file.js into index.js and data.js
  * Rename age group variables to be more clear
```

We save and the commit is updated with the new message.  Once again, check that it worked with `git log` and `git show` to see the changes.

### Step 6: Merging our Work

Our `refactoring` branch is finished, and we're ready to merge to master:

```
git checkout master
git merge refactoring
git push origin master
```

Our `master` branch should now include the changes from `refactoring` in a single commit.

## Your Turn to Refactor!

Based on the example refactoring walkthrough you just read, it's your turn to improve some code.  You are asked to take your link checker repo and refactor it to improve the code's structure, readability, modularity, and maintainability

Use a similar method to the walkthrough above:

1. create a `refactoring` branch off of your latest `master`
1. look through your code to find **at least 3** improvements you could make.  For example:
    1. get rid of global variables
    1. use functions instead of variables to calculate things vs. storing them
    1. separate command-line argument parsing from URL parsing from network checks from output
    1. improve variable naming
    1. reduce code duplication through shared functions, classes, etc
    1. talk to your friends to see if they have ideas of other improvements you could make
1. each refactoring step should be done in a separate commit.  Test your code before you commit changes and don't commit anything that breaks the program.  Use good commit messages to describe what you did
1. each refactoring step can build on the previous one, but don't mix them (e.g., don't solve two separate problems in a single refactoring commit, use two commits instead).
1. when you are done, do an Interactive Git Rebase to squash all of your refactoring commits into a single commit
1. use an Amended Git Commit to update the commit message to make it more clear
1. do a Git Merge on your `master` branch to integrate your `refactoring` branch's changes 
1. do a `git push origin master` to share your changes

We will be writing automated tests against this code after study week, so spend some time refining and improving your code as much as you can.

## Write a Blog Post

Write a blog post about the process of refactoring your code.  What did you focus on in your improvements?  How did you fix your code so it would be better in each step?  How did your interactive rebase go?  Did you find any bugs in your code while you did this?  Did you break your program while changing things?  How did it go using Git to change your project's history?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Single commit on `master` for merged refactoring work |
|---------------|-------------------------|-------------------------------------------------------|
|Example Name   | https://example.com/blog/1 | [ddeaf180](https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca)| 
| Matthew Stewardson | https://matthew-k-stewardson.blogspot.com/2020/10/week-6-lab-5.html | [7915d57](https://github.com/MSTEWARDSON/LinkStatus/commit/7915d57bc4377fc22b3e747c1cbc0b18398de0da)|
| Ekaterina Grinberg | https://egrinberg.medium.com/lab-5-dps909-fa3350727ffc | [aca94df](https://github.com/egrinberg/Utest/commit/aca94df13f54cdd5ddf24284df8bcafdb04fb58f)|
| Joseph (Joey) Assal | https://osd600-joey-assal.blogspot.com/2020/10/osd600-lab-5_20.html | [98b2b4](https://github.com/joey2031/OSD600-Release0.1/commit/98b2b4cdd59751abff59183406440505f4c39543) |
| Jennifer Croft | https://dev.to/strawberries73/osd600-lab-5-refactoring-and-rebasing-2ip3 | [298b27e](https://github.com/strawberries73/OSD600-Journey-on-rocky-trails/commit/298b27e0f094f2f2550fedb3a8b8d056342f10ff) |
| Tim Roberts | https://dps909tddr.tech.blog/lab-5-rewriting-history/ | [b2eb2c4](https://github.com/TDDR/checkThatLink/commit/b2eb2c4087b51f60eb23ab0c4d07832464f6608e) |
| Eunbee Kim |https://ekim105.wordpress.com/2020/10/21/refactoring-and-git-rebase/| [930de40](https://github.com/eunbeek/findBrokenGlass/commit/930de401934a9b23a98f99dcebb06322eff83d7b) |
| Paul Sin | [https://osd600.blogspot.com/2020/10/lab-5.html](https://osd600.blogspot.com/2020/10/lab-5.html) | [9ba4c12](https://github.com/jiyoungsin/OSD_A1_Tool/commit/9ba4c120697302ae27b5cc1a5029cb889fb025b2) |
| Khoi Nguyen Vu (Tony)   | [https://tonyknvu.medium.com/i-feel-like-an-empowered-git-user-6792a1d5ccbb](https://tonyknvu.medium.com/i-feel-like-an-empowered-git-user-6792a1d5ccbb) | [4782760](https://github.com/tonyvugithub/GoURLsCheckerCLI/commit/4782760fce91e0c8de51642a94a7406ba28fab21)| 
| Chris Pinkney | https://dev.to/chrispinkney/he-refactored-he-s-dead-jim-while-rome-burned-2dpi | [4dad067](https://github.com/chrispinkney/He-s-Dead-Jim/commit/4dad0671092496decc1823f1562ea59d5ad07b86) |
| Jie Yang | https://jyangblogs.wordpress.com/2020/10/22/git-rebase-refactor/ | [d4e1403](https://github.com/jossiey/LinkChecker-CmdLC/commit/d4e140338f8e8ede71a65a76612fae1d13d8fadc) |
| Minh Huy Nguyen | https://x7z.net/lab05 | [c27996b](https://github.com/VietnameZe/insane-cli/commit/c27996b7e9b094d1549b8eb7caa95771009cd132) |
| Hyunji Lee | https://hyunjijanelee.blogspot.com/2020/10/lab5-refactor-code-to-improve.html | [e7bcb97](https://github.com/hyunjiLeeTech/URL-FI/commit/e7bcb976c0a703e504a0ad15ad8e3659c4739079) |
| Roger Yu | https://ryudeveloper.wordpress.com/2020/10/22/lab-5-refactoring/ | [631f2b](https://github.com/rogercyyu/cligon-url-checker/commit/631f2ba064d5bb4e5aafe02ace31b3308fb133f2) |
| Junyong Liu | https://jliu396.blogspot.com/2020/10/osd-600-lab5.html | [d54ea96](https://github.com/tianlangwu/urlStatusChecker/commit/d54ea961aaf54e3e6904d25a73afa34d876c5313) |
| Jasper Mui | https://muioverflow.wordpress.com/2020/10/22/refactoring-and-rebasing-me-check-link/ | [2ce67cd](https://github.com/Jasper-Mui/me-check-links/commit/2ce67cd9bd8be3c60356cf650ae53cadf63750bf) |
| Thomas-Jayrell LeBlanc | https://tjstavern24697521.wordpress.com/2020/10/22/lab-5-code-cleanup/ | [7d5f3a6](https://github.com/IcemanEtika/deadlinkz/commit/7d5f3a6878a51215815718cf835792be5d75c83d) |
| Mintae Kim | https://mintaedotblog.wordpress.com/2020/10/23/lab5-refactoring/ | [8d15321](https://github.com/sonechca/Dead_Link_Checker/commit/855f65368aad3863571a1e168d2852cf0bd9282e) |
| Stella Jung | https://sostellajung.blogspot.com/2020/10/dont-worry-about-commit-message.html | [9e4cd53](https://github.com/StellaJung-Student/http-parser/commit/9e4cd53e573fd6006f0717f533640e2dad95be99) |
| Bing Pan | https://dev.to/bpan2/git-rebase-4806 | [c22a005](https://github.com/bpan2/httplinkchecker/commit/2e9a11a2df8af2b7417c6ed21a2f1815fc803e08) |
| Thanh Tien Phat Nguyen| https://dev.to/phast184/clean-your-code-by-using-git-rebase-5601| [2e9a11a](https://github.com/phast184/link-checker-tool/commit/c22a005e8d1998b3970dec741bf2afa8bdcdabab) |
| Zongwei Yang | https://dev.to/yzwdroid/refactoring-code-git-rebase-hkk | [a8d0627](https://github.com/yzwdroid/goURL/commit/a8d0627c35871f75f24629ae1b5610db9ec6227c) |
|Badal Sarkar | [https://badalsarkar.ca/blog-opensource/opensource/Refactoring/](https://badalsarkar.ca/blog-opensource/opensource/Refactoring/) | [4b04ba1](https://github.com/badalsarkar/Blink/commit/4b04ba16cd4fb1e266e185fd284dc7f26b1bbed3)|
| Plamen Velkov | https://plamenvelkovtech.blogspot.com/2020/10/lab-5-changing-course-of-time.html | [995b34a](https://github.com/pyvelkov/DeadLinkage/commit/995b34abef3918b1498eadfb36ae3ce46d3f5f2f)|
| Kimin Lee | https://dev.to/klee214/refactoring-findbreakurl-to-improve-maintainability-4i80 | [d740f80](https://github.com/klee214/findBreakURL/commit/d740f80e8c0e2b1d4c9d50613e5812016bcf86de)|
| Muskan Shinh| https://muskanshinh.wordpress.com/2020/10/23/lab-5/ | [55066d5](https://github.com/Shinh18/urltester/commit/55066d5969bbb32eb90f8b9970553d119996c462)
| Michael Brackett | https://dev.to/mljbrackett/osd-lab5-14ca | [bee1842](https://github.com/MLJBrackett/link-check/commit/bee1842b6de4228ad85b2b32b64292520acde8d1)|
| Philip Golovin | https://1jz.tech.blog/2020/10/23/squashing-commits/ | [ee87884](https://github.com/1jz/WISA/commit/ee87884b029c8df4d683e2f382e675756472b5ce) |
| Yuan-Hsi Lee | https://dev.to/yuanleemidori/git-rebase-33k3 | [18ea7f](https://github.com/yuanLeeMidori/OSD600.GoodLinkOrBadLink/commit/18ea7fb48725146059a39212cfa8af4209449dba) |
| Matthew Ross | [All Your (Re)Base Are Belong To Us](https://os-discovery.blogspot.com/2020/10/all-your-rebase-are-belong-to-us.html) | [121d386](https://github.com/matt-ross16/CheckMyLinks/commit/121d38669a4c8819d12660f47488b3aaa2cb0f79) |
| Abu Zayed Kazi | https://www.abuzayed.ca/my-blog/osd600/2020/10/24/lab-5-git-rebase/ | [305e4b8](https://github.com/abuZayed15/check-link/commit/305e4b8fc2ed0491834bd7fcb31b0e7b05088a3e) |
| Leon Li | https://gonewiththewind1982.blogspot.com/2020/10/practice-git-rebase-in-lab5.html | [8590afc](https://github.com/lixiaoqity/testLink/commit/8590afc0a853f4b56d428e131007a2843b9a0ca1) |
| Pedro Fonseca| https://medium.com/@pedrofonsecadev/refactoring-urlpilgrim-a6e183eca5e2 | [b9b7167b](https://github.com/PedroFonsecaDEV/URLpilgrim/commit/b9b7167b0b1b3e8c69da80d4b0e18811cba4ba40) |
| Xiaolu Liu | https://dev.to/isabellaliu77/git-rebase-32lp  | [677dcf3](https://github.com/isabellaliu77/urlChecker/commit/677dcf39c4b649b04d3c7dd608a9d44a10f6fb38) |
| Wei Huang | https://weihuangosd.blogspot.com/2020/10/git-rebase.html | [8209ed6](https://github.com/Wei-J-Huang/dlcheck/commit/8209ed617da49df6e059b7486de5ecbb10aac6f3)|
| Zong Jin Jiang | https://zjjiang2.blogspot.com/2020/10/lab-5-blog.html  | [8f273d4](https://github.com/zjjiang2/project-checkurl/commit/8f273d4d76414437d27e24cfa8a766c40c596ef0) |
| Sanjida Afrin | https://medium.com/@safrin2/squashing-commit-is-fun-843441ed1711 | [7191318](https://github.com/sanji11/find-broken-link/commit/719131802edbb90f3b2bf57ce731b3a0599fb5e6)|
| Joel Azwar | https://joelazwaros.blogspot.com/2020/10/git-rebasing-refactoring-amending.html | [5337338](https://github.com/joelazwar/linkChek/commit/5337338b493b0f8bb95a529a560479ce34c6bf18)|
| Nathan Pang | https://osdnathanp.wordpress.com/2020/10/24/lab-5/ | [20a83ab6](https://github.com/NathanPang001/PYLinkChecker/commit/20a83ab6daf7ea1b1f21e903225702e68a8a63df)|
| Nesa Bertanico | [Rewriting Git History](https://nesabyte.wordpress.com/2020/10/25/rewriting-git-history/) | [19a8cfa](https://github.com/NesaByte/Bapples/commit/19a8cfa2a764f589d5bb173e5c0fe5f3e33ed6bc#diff-52126ae4572d404520f3aa40ee6f0fe990ed2249e04cf91c4940de9479f19d83)|
|Raymond Rambo | https://dev.to/fluentinstroll/lab-05-or-how-to-refactor-code-325a | [8cff971](https://github.com/fluentinstroll/Link-Checker/commit/8cff8712fb29eee9370a046e39eeed7f60ac3ed9?branch=8cff8712fb29eee9370a046e39eeed7f60ac3ed9&diff=unified)|
| Royce Ayroso-Ong | https://roycedev.medium.com/lets-do-it-again-but-better-610dea9c0893 | [a7adb18](https://github.com/rjayroso/haystack-link-checker/commit/a7adb185f10b3f9f98be8e8ae3db018e22f35b6e)|
| Mohammed Niaz Ul Haque | https://dev.to/niazulhaque/just-refactor-ed-study-week-fun-updates-final-week-of-hacktober-2lhk| [9fd631](https://github.com/Niaz-Ul-Haque/nlinks/commit/9fd631dfbe036b68843b9575afa3582c230191ca)|
| Devansh Shah | https://dev.to/zg3d/refactoring-code-23l6 | [1e72670](https://github.com/zg3d/fireLinker/commit/1e72670e94e29504339a4feb7c4469d309f72d8b)|
| Mamadou Diallo | https://mamadou--diallo.blogspot.com/2020/10/code-refactoring.html | [62e96dd](https://github.com/mamadou-diallo/HTML-Link-Reviewer-/commit/62e96dd7683c14d63caba4a1a7f6fb28c88c98e8)|
| Abdul Abdi | https://abdulosd.blogspot.com/2020/11/refactoring.html | [4da229e](https://github.com/AbdulMAbdi/deadOrNot/commit/4da229ec521b7e4046d87c34bd4755816d1e94f7)
| Anthony Slater | https://dev.to/slaterslater/concurrent-futures-and-showing-progress-56mc | [30ac36d](https://github.com/slaterslater/gustavo/commit/30ac36dc101c0af1edf55cfa81059e7eec42d4d6)
| Henry Nguyen | https://dev.to/henryzerocool/git-rebase-4kol | [bee645](https://github.com/HenryZerocool/henz-cli/commit/bee6450a5f96be95708025b94ab728cc9592e403)
|Palak Chawla | https://palak-chawla.blogspot.com/2020/10/lab-5.html | [fb591d](https://github.com/chawlapalak/Url-Inspector/pull/13/commits/fb591dfb00ecde0987d6b671e5fd9bfe5039bd7d) |





