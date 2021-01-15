# Lab 7

## Due Date

Saturday November 14 by Midnight.

## Overview

This week we are focused on managing project complexity through the use of Static Analysis tooling.  Static analysis tools help us maintain the quality of our source code by fixing formatting issues, spotting suspicious coding constructs, or alerting us to common errors.  Most of us wouldn't write a document in a word processor without spellcheck, and neither should programmers write code without linters and other static analysis tools.  Using these tools is critical in a collaborative project with lots of contributors.  Programming is hard, and the best programmers know that they can't do it without good tools to help them.

**NOTE: Please watch [this week's video lecture](https://www.youtube.com/watch?v=KXdm4eQdc5s) before you start this lab.**

This lab will help you learn to work with and set up the following:

- an automatic source code formatter
- a source code linter
- command-line or project build scripts to run your static analysis tooling
- editor/IDE integration of your static analysis tooling
- write contributor documentation to setup and use your tools

For this lab you will are asked to work on your link checker project.  However, you are free to collaborate and help each other as you do these steps.  Make use of the course's community on Slack and GitHub. 

## Step 1: Create a Branch

Create a branch for your work.  All steps in this lab should be done on this branch, and you are encouraged to commit regularly (e.g., after you get each step working, commit).  When you are done, you'll be asked to squash all of your commits and merge to `master`.

## Step 2: Create a CONTRIBUTING.md File

Create a new file, `CONTRIBUTING.md`, in the root of your project.  Move all sections of your `README.md` file that deal with setup and development to `CONTRIBUTING.md`.  When you are done the `README.md` file should discuss what your project is and how to **use* it, and `CONTRIBUTING.md` should discuss how to **develop** it.

We will be adding more details to `CONTRIBUTING.md` in the next steps.

Commit all the changes you've made to git.

## Step 3: Add a Source Code Formatter

Automatic source code formatters (also known as beautifiers or "pretty printers") take source code as input and produce properly formatted output.  Their goal is to establish a common format for all source code in the project.  

Pick a source code formatter for your link checker's language and add it to your repo.  Here are some suggestions, but you are free to use another that you find:

- JavaScript [Prettier](https://prettier.io/) or [Standard](https://standardjs.com/) 
- Java [Google Java Format](https://github.com/google/google-java-format) 
- Python [Black](https://pypi.org/project/black/) 
- C# [CodeFormatter](https://github.com/dotnet/codeformatter) or [Reshaper](https://www.jetbrains.com/resharper/) 
- Go [gofmt](https://golang.org/cmd/gofmt/)

After you've picked a formatter, do all of the following: 

- Read the docs for your formatter.  There will be detailed instructions on setup and configuration.  Make sure you've read them before you proceed.
- Setup the formatter in your project.  This might mean adding files, packages, and settings.
- Often we configure settings for how the output should look (e.g., how to indent, where to put whitespace).  Choose any settings and add them to the formatter's configuration.
- Add any files or folders to ignore.
- Create a simple "one-step" solution for running your formatter on the entire project **from the command line**.  This could be an `npm` script, a shell script, or some other method common to your language.
- Run the formatter via the command line on your entire project's source code and commit the changes.
- Make sure your project still works!  Did you break anything in your program by making these changes?  If so, fix them now and re-run the formatter until everything works again.
- Document how to use the formatter and "script" in `CONTRIBUTING.md` 

How much did the formatter change your code?  Were there are lot of indentation and formatting issues?  Remember this for your blog post.

Commit all the changes you've made to git.

## Step 4: Add a Linter

Linters help us spot "silly" mistakes that all programmers make, or help us avoid certain code patterns that often lead to bugs.  We want to make it easy for ourselves and new developers joining our project to not introduce bugs or bad code.  

Pick a linter for your link checker's language and add it to your repo.  Here are some suggestions, but you are free to use another that you find:

- JavaScript [ESLint](https://eslint.org) or [Standard](https://standardjs.com/) 
- Java [SpotBugs](https://spotbugs.github.io/) 
- Python [Flake8](https://flake8.pycqa.org/en/latest/index.html) or [PyLint](https://www.pylint.org/)
- C# [StyleCopAnalyzers](https://github.com/DotNetAnalyzers/StyleCopAnalyzers) 
- Go [golint](https://github.com/golang/lint) or [golangci-lint](https://golangci-lint.run)

After you've picked a linter, do all of the following: 

- Read the docs for your linter.  There will be detailed instructions on setup and configuration.  Make sure you've read them before you proceed.
- Setup the linter in your project.  This might mean adding files, packages, and settings.
- Often we configure various linting rules (e.g., what to check for and what to ignore).  Choose any settings and add them to the linter's configuration.
- Add any files or folders to ignore.
- Create a simple "one-step" solution for running your linter on the entire project **from the command line**.  This could be an `npm` script, a shell script, or some other method common to your language.
- Run the linter via the command line on your entire project's source code, fix the warnings and errors it finds, and repeat the process until there are no issues.  Once this is done, commit the changes.
- Make sure your project still works!  Did you break anything in your program by making these changes?  If so, fix them now and re-run the linter until everything works again.  It's usually possible to disable linters via special comments in your source code, but it's a better idea to fix the code so it doesn't have any issues.  Rewrite any code that the linter says is problematic.
- Document how to use the linter and "script" in `CONTRIBUTING.md` 

How many errors or warnings did the linter produce for your code?  How hard was it to fix them all?  Remember this for your blog post.

Commit all the changes you've made to git.

## Step 5: Editor/IDE Integration

Running static analysis tools at build time (i.e., using our scripts) is great because we can automate it.  However, it's also nice to provide a way to integrate them into our editor or IDE so that we get the benefits while we are writing code.  An automatic source code formatter can be run whenever we save the a file.  Similarly, we can have a linter running continuously and underlining errors or warnings as we type.  This lets us fix issues as soon as make them, and helps us produce better code.

We could set up our own personal editor to work the way we like, but then new contributors wouldn't have the same development environment as we do.  Instead, it's common to create configuration files and folders in our project that get read by the user's editor and and applied automatically.  For example, Visual Studio Code settings can be placed in a `.vscode/` folder.

Research how to integrate your Source Code Formatter and Linter into your editor.  I highly recommend using VSCode, but you can use which ever editor is most common to your language.  Add any necessary configuration folders and files to run your formatter when the user save's their code.  Also, integrate the linter so that warnings and errors are automatically shown.

Both steps will likely involve adding plugins or addons to your editor, and this may also be something that you can include in a configuration file.  

Once you have this working on your own computer, document how to get it working on a contributor's machine in `CONTRIBUTING.md`.  NOTE: prefer using automatic configuration files over manual instructions that people have to do.  The more you can automate this, the more likely it is that people will use it.

Commit all the changes you've made to git.

## Step 6: (Optional) Add a Git Pre-Commit Hook

If you're still up for a challenge, try to setup a git pre-commit hook to run your source code formatter on any changes that are being committed.  This will help developers not forget to run the formatter before they submit any changes or make a pull request.  The process for creating a git hook will be slightly different for each language or platform, so do some research.

## Step 7: Squash, Commit, Merge, Push

When you are done making code changes, rebase and squash your commits to a single commit.  Merge this with your `master` branch and push it to your `origin`.

Make note of the git commit URL for the work you did on this lab.

## Step 8: Write a Blog Post

When you have completed the required steps above, please write a detailed blog post.  In your post, discuss the following:

- Which tools did you choose?  Why did you choose them?  Provide links to each tool and briefly introduce them.
- How did you set them up in your project?  Be detailed so that other developers could read your blog and get some idea how to do the same.
- What did the tools find in your code?  Did you have to fix a lot of issues?
- How did you get the tools to run from the command line?
- How did you integrate the tools with your editor/IDE?
- What did you learn from the process?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Git Commit URL                                                     |
|---------------|-------------------------|--------------------------------------------------------------------|
| Plamen Velkov | https://plamenvelkovtech.blogspot.com/2020/11/formatting-and-linting-my-life.html | https://github.com/pyvelkov/DeadLinkage/commit/718e916a27153db57bb194f59dfae7a462a6a4af |
| Chris Pinkney | https://dev.to/chrispinkney/static-analysis-tooling-how-three-fancy-words-are-my-new-best-friends-4cgp | https://github.com/chrispinkney/He-s-Dead-Jim/commit/45a17d9db3354068396e11123650f817333d1045 |
| Michael Brackett | https://dev.to/mljbrackett/osd-lab-7-gck | https://github.com/MLJBrackett/link-check/commit/afa6799292f1d9b2ffa6f48a10f5539358230b6e | 
| Devansh Shah | https://dev.to/zg3d/static-analysis-tools-firelinker-4jii | https://github.com/zg3d/fireLinker/commit/592a3d0321344856574a31904095f770ac9b776a|
| Thanh Tien Phat Nguyen | https://dev.to/phast184/enhance-your-code-readability-with-prettier-and-2n2g| https://github.com/phast184/link-checker-tool/commit/3a0617a6cb73828e879428b1724d1944385c338d|
| Joseph (Joey) Assal | https://osd600-joey-assal.blogspot.com/2020/11/osd600-lab-7.html | https://github.com/joey2031/OSD600-Release0.1/commit/f0d7c3112a03ac1f55a1567c2d4d68c476da7e11 |
| Ekaterina Grinberg | https://egrinberg.medium.com/lab-7-dps909-e17dada4ca6f | https://github.com/egrinberg/Utest/commit/f8a7b6fca6b91e2355448279dae94e3210b6718b |
| Roger Yu | https://ryudeveloper.wordpress.com/2020/11/10/lab-7-static-analysis-tools/ | https://github.com/rogercyyu/cligon-url-checker/commit/c52b15f9af7b783c8032202fafbccecdf4be49ba |
| Hyunji Lee | https://hyunjijanelee.blogspot.com/2020/11/lab7-add-static-analysis-tools.html | https://github.com/hyunjiLeeTech/URL-FI/commit/1dab1f094e3e9248ab1d4739723c1b3a58155899 |
| Eunbee Kim | https://ekim105.wordpress.com/2020/11/11/google-java-format-spotbugs/ | https://github.com/eunbeek/findBrokenGlass/commit/f816d8978879f326e29ab276d348ed50e24abeee |
| Jennifer Croft| https://dev.to/strawberries73/osd600-lab-7-static-analysis-tools-287o | https://github.com/strawberries73/OSD600-Journey-on-rocky-trails/commit/c287f4d21d9d8945f32bf4182e5ad1ed4c878221 |
| Mintae Kim | https://mintaedotblog.wordpress.com/2020/11/14/lab7-managing-project-complexity/ | https://github.com/sonechca/Dead_Link_Checker/commit/98e625243e6906034242bdd5fc0aa5416ddd8d50 |
| Kimin Lee | https://dev.to/klee214/installing-and-setting-up-eslint-and-prettier-configuration-18hb | https://github.com/klee214/findBreakURL/commit/f45fa896826240a0051ee653a6ae9cf49dc31aab |
| Sanjida Afrin | https://safrin2.medium.com/automate-different-aspects-of-development-cd60f3e3b86b | https://github.com/sanji11/find-broken-link/commit/281cefff8e7fc44027f8ce5f36620ce745c7d9b5 |
| Paul Sin | https://osd600.blogspot.com/2020/11/lab-7.html | https://github.com/jiyoungsin/Command-line-tool/commit/22841b45a6b5bd25502155f532fd9aefa9ae9e9b |
| Khoi Nguyen Vu (Tony) | https://tonyknvu.medium.com/good-developers-need-good-tools-b906905705e0 | https://github.com/tonyvugithub/GoURLsCheckerCLI/commit/e89c1418441f375cf9cc4eee4d0074f2d93bb965 |
| Tim Roberts | https://dps909tddr.tech.blog/lab-7-adding-a-few-helpers/| https://github.com/TDDR/checkThatLink/commit/7d87ae3d6c27be887649c0c6c1a9e8e6bd3be717 |
| Jie Yang | https://jyangblogs.wordpress.com/2020/11/13/static-analysis-how-to-use-google-java-format-and-spotbugs/ | https://github.com/jossiey/LinkChecker-CmdLC/commit/91505f0025c28128d048018c23d4acce56bac802 |
| Thomas-Jayrell LeBlanc | https://tjstavern24697521.wordpress.com/2020/11/13/lab-7-static-analysis-tools/ | https://github.com/IcemanEtika/deadlinkz/commit/e954f66de004101946a731b1745348a68c7f412f |
| Junyong Liu | https://jliu396.blogspot.com/2020/11/osd600-lab-7.html | https://github.com/tianlangwu/urlStatusChecker/commit/9583b6f4b638140ceab0d5065cd09f8dffb11db8 |
| Jasper Mui | https://muioverflow.wordpress.com/2020/11/14/adding-linter-and-source-code-formatter-to-me-check-link/ | https://github.com/Jasper-Mui/me-check-links/commit/da59b7a03768aa8df7695686c106d5c4d9dbfdbc|
| Minh Huy Nguyen | https://x7z.net/lab07 | https://github.com/VietnameZe/insane-cli/commit/3eee3d5ab11be174b2ff879028f22fe7234e2db9 |
| Leon Li | https://gonewiththewind1982.blogspot.com/2020/11/use-static-analysis-tools-in-lab7.html | https://github.com/lixiaoqity/testLink/commit/57243259e52ae23948381559609facf37c9b4758 |
|Raymond Rambo| https://dev.to/fluentinstroll/lob-7-the-tools-i-ll-never-do-without-5aln | https://github.com/fluentinstroll/Link-Checker/commit/3db63318f2725f36ca462c74c6a66f91be9a8c26|
| Matthew Stewardson | https://matthew-k-stewardson.blogspot.com/2020/11/week-8-lab-7-static-analysis-tooling.html | https://github.com/MSTEWARDSON/LinkStatus/commit/08e02a7b4f3e97f13b659997fc8185f7896eee08 |
| Pedro Fonseca | https://medium.com/@pedrofonsecadev/static-analysis-tools-fa742d342d5c | [commit-b823f178](https://github.com/PedroFonsecaDEV/URLpilgrim/commit/b823f17890d809b2876770e8031791c50db0ee84) | 
| Stella Jung | https://sostellajung.blogspot.com/2020/11/coding-standard.html | https://github.com/StellaJung-Student/http-parser/commit/423fd029a4384c3f5177fd0f5be6767217a20885 |
| Philip Golovin | https://1jz.tech.blog/2020/11/14/static-analysis-tooling/ | https://github.com/1jz/WISA/commit/4f606bde89c43dc40dc95895d0788576c998cb8f |
| Muskan Shinh | https://muskanshinh.wordpress.com/2020/11/16/lab-7/ | https://github.com/Shinh18/urltester/commit/95bf6a08f2021c0329ab9e0d25b71e7a4882b44c |
| Bing Pan | https://dev.to/bpan2/setting-up-eclipse-with-plugins-on-ubuntu-41pl | https://github.com/bpan2/httplinkchecker/commit/c8859b3e42bc3aad475816eb44743db9e20f7b15
| Wei Huang | https://weihuangosd.blogspot.com/2020/11/using-code-formatter-and-linter.html | https://github.com/Wei-J-Huang/dlcheck/commit/5d9b304c4a86947bc182af07c077510756b60ee3 |
| Joel Azwar | https://joelazwaros.blogspot.com/2020/11/static-analysis-tooling.html | https://github.com/joelazwar/linkChek/commit/8a6346392a13858402d4cbf65f00dd78d1fffacb |
| Royce Ayroso-Ong | https://roycedev.medium.com/its-all-in-the-details-bdfafaad4993 | https://github.com/rjayroso/haystack-link-checker/commit/3bfbc37c70b5cfeeb06de85f851f309f6b9af4db |
| Zongwei Yang| https://dev.to/yzwdroid/go-development-with-vscode-and-vim-4l7 | https://github.com/yzwdroid/goURL/commit/312ef0446a28eaf89b38c28ff3aa09dba9f6ec40 |
| Xiaolu Liu | https://dev.to/isabellaliu77/static-analysis-tool-40o6 | https://github.com/isabellaliu77/urlChecker/commit/9e69e4f6c837f60a35f388636e0c64ddec16ab80 |
| Badal Sarkar | https://badalsarkar.ca/blog-opensource/opensource/Blink-gets-static-analysis-tools/ |[Formatter](https://github.com/badalsarkar/Blink/commit/4f2da5a272c8a75c3f57602e33b39107596bfb38) [Linter](https://github.com/badalsarkar/Blink/commit/3b8040ace5617b36f299bc4dfc241b77e215c267)|
| Zong Jin Jiang | https://zjjiang2.blogspot.com/2020/11/lab-7-blog.html | https://github.com/zjjiang2/project-checkurl/commit/9571923033a2c28cf371aed5a2600f8a9257f23d |
| Abdulbasid Guled | https://dev.to/hyperthd/lab-7-linters-and-code-formatters-are-really-powerful-tools-1gk2 | https://github.com/HyperTHD/URLAutomationMachine/commit/adb36e5b1d73ed390d44d4f9ba7689cb74aa9a6f|
| Mohammed Niaz Ul Haque | https://dev.to/niazulhaque/linted-and-made-it-prettier-rebased-again-final-weeks-very-near-5d4k | [commit link](https://github.com/Niaz-Ul-Haque/nlinks/commit/381f0a53aaab2117b6583d27c3217d50513ea4d1)
| Palak Chawla |https://palak-chawla.blogspot.com/2020/11/lab-7.html |https://github.com/chawlapalak/Url-Inspector/commit/36177c641000c41b297490a89d348bc13c4de2d2|
| Nathan Pang | https://osdnathanp.wordpress.com/2020/11/15/lab-7/ | https://github.com/NathanPang001/PYLinkChecker/commit/2f8d3efd870acd7eb47f2920d86f6c02fe2478dc |
| Nesa Bertanico | [Cleaning the Cleaner](https://nesabyte.wordpress.com/2020/11/15/cleaning-the-cleaner/) | https://github.com/NesaByte/Bapples/commit/79fa7b80febe7adc83ae414f8c436decaa4d3b01 |
|Ruby Anne Bautista |https://rabautista.medium.com/of-linters-and-formatter-8d5a6f8dc15b|https://github.com/rubyAnneB/linkReaper-cli/commit/84f157551788adaf7b85c8dca7abea05421bd743|
|Mamadou Diallo |https://www.blogger.com/blog/posts/1529811473235504321|https://github.com/mamadou-diallo/HTML-Link-Reviewer-/pull/12/commits/60d7a7e3efc7a92a8454fce59f20547903264bf1|
|Yuan-Hsi Lee | https://dev.to/yuanleemidori/code-analyzer-for-c-1ngo | https://github.com/yuanLeeMidori/OSD600.GoodLinkOrBadLink/commit/c116493807984a5972d4bb9ebe9bbebe174fb92c |
|Abu Zayed Kazi| https://www.abuzayed.ca/my-blog/osd600/2020/11/17/lab-7-checklinkcli-project-tools/| [Commit 1](https://github.com/abuZayed15/check-link/commit/db2db122bca7cde77281c6c65932312effc14d9c), [Commit 2](https://github.com/abuZayed15/check-link/commit/dea3c259f7ecf31622de0a3967250520691b3a9d), [Commit 3](https://github.com/abuZayed15/check-link/commit/39576f0bebafc715f459fb239e9d09d3ad14ab0e), [Commit 4](https://github.com/abuZayed15/check-link/commit/ac793c08cb7ddc83f19502cdf045243a7ce235ba), [Commit 5](https://github.com/abuZayed15/check-link/commit/d57972cb7c91e0cfcef709e62cb600e5112fb832) |
| Abdul Abdi | https://abdulosd.blogspot.com/2020/11/static-analysis.html | [commit-5f4463e](https://github.com/AbdulMAbdi/deadOrNot/commit/5f4463eaaa97461d72df8272e4ae22ecc9b407b8) | 
| Henry Nguyen | https://dev.to/henryzerocool/a-few-analysis-tools-for-python-1han | https://github.com/HenryZerocool/henz-cli/commit/a4dd25b547de32e4f7cf72b6a104b4fea343deff | 
| Matthew Ross | [Removing the Black Flakes](https://os-discovery.blogspot.com/2020/12/removing-the-black-flakes.html) | [38a02120](https://github.com/matt-ross16/CheckMyLinks/commit/38a02120299f2b53dd48e173be07a5dda1d4b2fc) |
| Mohammed Ahmed (Mo)| https://moho472.medium.com/lab-7-formatting-and-linting-838bb5e9f6d | https://github.com/Metropass/url_tester/pull/14 |