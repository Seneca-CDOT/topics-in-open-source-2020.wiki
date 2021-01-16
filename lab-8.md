# Lab 8

## Due Date

Friday November 27 by Midnight.

NOTE: This lab is long and will count for two labs (i.e., labs 8 and 9). Therefore, the deadline is extended beyond one week.  The latter part of the lab needs to be done with a partner. 

## Overview

This week we are focused on managing project complexity through the use of Automated Testing and Continuous Integration.  Software testing is a huge subject, and should really be its own course (or multiple courses!).  Learning to write good test cases, and more, learning to write testable code, takes a lot of practice. It takes experience to understand many of the ways that software can fail, and how to defend against it.

Testing helps a large community of developers (or even a single developer) keep a piece of software evolving in the right direction.  Without tests, it's easy to break existing code, introduce unexpected bugs, or ignore important edge cases.  At first, testing our software manually seems feasible.  However, manual approaches quickly break down as the software grows in size and complexity.  What we need are automated ways to run our tests, and systems to continually guarantee that these tests are run before we merge or ship new versions.

**NOTE: I highly recommend watching this week's video lectures before you start this lab.**

This lab will help you learn to work with and set up the following:

- general concepts and terminology of software testing
- unit testing
- code coverage analysis
- continuous integration using GitHub Actions

For this lab you will are asked to work on your link checker project.  However, you are free to collaborate and help each other as you do these steps.  Make use of the course's community on Slack and GitHub. 

## Step 1: Choose and Set Up a Testing Framework

Begin by doing some research to choose a testing framework to use in your project.  Sometimes the language or libraries you use will dictate an obvious choice.  Other times you need to decide among a series of options.  For this lab, I would recommend that you choose the most obvious/popular choice for your language/platform.  This will help you find examples, documentation, and StackOverflow responses to questions you might also have.

Here are some suggested resources for picking your testing framework:

* Node.js: use one of Jest, Mocha, etc. see [The Best Testing Tools for Node.js](https://developer.okta.com/blog/2020/01/27/best-nodejs-testing-tools)
* Python: use one of pytest, nose, unittest, etc. see [Getting Stated with Testing in Python](https://realpython.com/python-testing/)
* Java: JUnit is probably the most popular, but you can try something else if you want, see [Modern Best Practices for Testing in Java](https://phauer.com/2019/modern-best-practices-testing-java/)
* C#: use one of xUnit, NUnit, MSTest, etc. see [Testing in .NET](https://docs.microsoft.com/en-us/dotnet/core/testing/)
* Go: use the standard library's `testing` package, and/or add Testify for assertions, etc. see [Exploring the landscape of Go testing frameworks](https://bmuschko.com/blog/go-testing-frameworks/)

Once you have made your choice, **create a `testing` branch and set up your framework**.  Read the documentation for your chosen framework.  You might also find it helpful to look at other open source projects that are similar to your project and use this framework.

When you are able to run the test framework in your project, commit your work to the `testing` branch and proceed to the next step.

## Step 2: Write Your First Test

Choose the simplest area of your code that you can to begin testing.  I would recommend choosing a basic function or method that you can use to write unit tests.  Follow the guidelines for your chosen testing framework to add a new test file for this function and add some test cases.

In your test cases, consider the following:

- If the function accepts multiple arguments, create separate test cases for the various combinations of arguments.  For example, if the function accepts a string and an optional boolean, you should have a test case for a string being passed *with* the boolean argument, and another for the case that it is omitted.
- Consider the code paths through your function.  Do you have any conditionals (`if` statements, ternary operators, etc.)?  If so, make sure you write test cases that cover all pathways through your code.  Typically this means passing different types of data to the function, result in specific choices being made within the function's implementation.
- Consider the possible "good" values your function might accept.  If it takes a number, what does a valid number look like?  Write cases for these "good" values.  Try not to repeat the same code over and over again (e.g., don't write a test for 7, 8, and 9, since they all do essentially the same thing).
- Consider the possible "bad" values your function might encounter.  If you accept a reference to an object, what happens if you get `null` instead?  If you accept an array, what happens if the array is empty?  If you accept a string, what happens if it is empty?  What happens if properties are missing on an object?  Try to think like a pessimist and consider all the ways the world might conspire to break your function.
- Consider the proper return type of your function (if any).  Given a particular set of input, what do you expect to get back?  Write test cases that cover all possible "good" return values.
- Consider any extreme error cases.  For example, does your function `throw` in certain conditions?  Write test cases that cause it to throw, and check that it did.  Make sure your function fails in the way you expect.

Even a small function will often have a half-dozen or more test cases that are necessary in order to prove that it works as expected.  Try not to go overboard and write too much testing code; but find a balance, such that you know your function works for the cases you've considered.

Run your test runner and make sure that your test is executed.  Did any tests fail?  Fix the tests or code (or both) so that things work as you expect.  Do no tests fail?  Try changing your function to confirm that the tests do in fact fail when things break.

After you are satisfied that things work, run your tests one last time to make sure everything passes, then commit your work to the `testing` branch and proceed to the next step.

## Step 3: Write a Test for 200 and 404 Responses for a given URL

Your link checker program tests a given URL to see if it is OK (200 response) or bad (e.g., 404 response).  Since this is one of the most important aspects of your program, we need a way to test that it works as expected; that is, we need to know that a 200 response is interpreted as "good" and a 404 response as "bad."

Doing this kind of testing requires us to simulate network responses.  In a testing framework, we refer to this as a *mock*.  For this step you are asked to write a test that calls the function/method of your code that requests a URL and checks its HTTP response.  Ideally you have written your code in such a way that you can isolate this code into a unit test.  If you haven't, you'll need to begin by refactoring your code so that you can access this function/method directly in a test.

Next, add a new test file and begin research to see how your testing framework suggests that you mock a network response.  For example, your unit test might require checking http://google.com, and you will need to write a test case for http://google.com returning 200, and another for http://google.com returning 404.  It's obviously not possible to control what http://google.com actually returns!  Instead, you need to simulate (i.e., fake the response using code) the response from http://google.com in each of the test cases.

There is no one way to achieve this, and you'll need to do some research to figure out the best solution.  Talk with your classmates and help each other solve this problem.  It's a very common need in software testing, and you'll discover many approaches to making it work.

When you are able to run test cases that simulate a 200 and a 404 response to your function, and your tests for both case pass, commit your work to the `testing` branch and proceed to the next step.

## Step 4: Add Code Coverage Analysis

As you write tests, it's important to make sure that you are including test cases for as many code paths as possible.  However, how do you know when you're done?  How many test cases are enough? 10? 100? 1000!?

The truth is "it depends."  Instead of guessing we need a way to analyze our tests and implementation code, and determine how much coverage we have; that is: how much of our implementation is being executed during our test run, and more importantly, which parts are being missed?  If we know the lines that are being missed, writing a test to add coverage is often fairly trivial (e.g., an `if-else` block that checks for a variable being `true` or `false` might only require us to pass `false` as an argument).

Research a code coverage approach for your chosen testing framework.  There isn't one way to do this for all programming languages, so you'll need to find the appropriate tools to use and integrate with your project.  You should be able to run a script or command and have a coverage report generated for you.  This might be plain text or an HTML file or something else.  Typically we do **not** include this report in git (i.e., add a [`.gitignore` file](https://git-scm.com/docs/gitignore) and include the filename(s) or folder(s) to exclude), since the coverage information is generated.

When you are able to run your coverage command/script and generate a report, determine if there are any obvious test cases you should add for your two test cases above.  Did you miss any code paths?  Are any lines of code being missed?  Fix these omissions and rerun your coverage tool.  Make sure you have good coverage for the two areas you have tested thus far.

When you have completed the above, commit your work to the `testing` branch and proceed to the next step.

## Step 5: Merge testing to master

Before proceeding to step 6, **squash and merge** your `testing` branch into `master`.  This means doing something like the following:

```sh
# switch to the testing branch
$ git checkout testing
# do an interactive rebase on master and squash your commits into a single commit
$ git rebase master -i
# switch over to the master branch 
$ git checkout master
# merge the testing branch into master doing a fast-forward merge (no merge commit)
$ git merge --ff-only testing
# push this new work up to GitHub
$ git push origin master
```

Once you have confirmed that all of your testing code and tests have been included on your project's `master` branch on GitHub, you can proceed to the next step.

## Step 6: Add Continuous Integration

### What is CI?

Our test framework has been integrated and we've written a number of tests, but so far they only run if you remember to run them.  Developers are human and make mistakes.  It's easy to forget to run the tests before pushing new code or merging a pull request.  What if that new code breaks our tests?

A central idea of automated testing on a large project is that you **cannot break the tests on master**.  If someone's changes would break the tests, we can't merge them; if we do, we'll introduce a bug that will derail the work of other developers on the project, and also affect users.

To help us keep the `master` branch working at all times, we need to add Continuous Integration (aka CI) to our project.  CI is a method whereby we take the code and try to set it up, build it, and run static analysis and automated tests.  With CI we do this *continually* and ideally on every change.  This lets us monitor the effect of a given change and assess its quality.  

For CI to work, we need dedicated machines to be available to checkout our code, build it, and run our tests.  We could set up our own machines and have them listen for various events on GitHub in order to trigger a build; or we can use any number of existing CI cloud providers who will do this for us.  Many of these are free for open source developers.

### GitHub Actions

GitHub provides its own CI service called [GitHub Actions](https://github.com/features/actions).  Actions allow us to automate workflows in response to events in a GitHub repo (e.g., merging to master, creating a pull request).

We can [add a GitHub Action via the GitHub UI for our repo](https://docs.github.com/en/free-pro-team@latest/actions/guides/setting-up-continuous-integration-using-workflow-templates).  Doing so will create a new file [YAML file](https://learnxinyminutes.com/docs/yaml/) with information about when to trigger the action, and which steps to perform.

You can read more about how to create a CI workflow for your language using these GitHub guides:

* [Building and testing Node.js](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-nodejs#running-on-a-different-operating-system)
* [Building and testing Python](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-python)
* [Building and testing Java with Maven](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-java-with-maven), [Building and testing Java with Gradle](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-java-with-gradle), or [Buidling and testing Java with Ant](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-java-with-ant)

There are also [starter workflow files for many other languages](https://github.com/actions/starter-workflows/tree/main/ci), including [dotnet core](https://github.com/actions/starter-workflows/blob/main/ci/dotnet-core.yml), [C/C++](https://github.com/actions/starter-workflows/blob/main/ci/c-cpp.yml), [Go](https://github.com/actions/starter-workflows/blob/main/ci/go.yml), etc.

### Create a GitHub Actions Workflow

In your repo, create a GitHub Actions Workflow that runs your tests.  It should be triggered `on` any `push` to your default branch (e.g., `master`), and for any `pull_request` to your default branch.  You can add, edit, and commit the file directly in GitHub.  When you do, it should trigger a build that you can inspect in the Actions tab of your repo.

NOTE: if you commit the `.yml` workflow file via the GitHub web page, make sure you `git pull origin master` to your local repo so that you also get this change on your local machine!

## Step 7. Create a Pull Request to Test your CI

To make sure that our CI workflow is correct, we'll try creating a pull request against our own repo.

Pick a third area of your code that needs some tests, for example another function.  Create a new branch for this work (e.g., `add-more-tests`) and write your new tests.  Use your coverage tool to help you know when you've done enough work.

When all of your tests are passing, commit your new test cases to the `add-more-tests` branch, and push this branch to your `origin` (don't merge it to master):

```sh
$ git push origin add-more-tests
```

When this completes, git will let you create a new Pull Request (or you can do it manually via the GitHub UI).  Create a pull request from your `add-more-tests` branch to your `master` branch.

NOTE: this might seem odd to you--why would I ever make a pull request to my own repo?  As strange as this sounds, it's often done in projects where a community of developers is working, and one of the people owns the repo.  This allows the owner to also have their code reviewed and go through CI.

In GitHub, make sure your pull request has triggered your CI workflow, and you have a report of whether it is running, passed, or failed.  If you don't see this in the pull request, something is wrong in Step 6, and you should go back to investigate.

If you do see your CI workflow being run, congratulations!  Try making another commit that breaks the tests (e.g., make a new commit on your branch that breaks the logic in your function, so the tests will fail).  Push this broken commit to GitHub and watch your CI build to make sure it fails as you expect.  Go and inspect the workflow's logs to see the error message that your tests produced.  Does it make sense to you?

Once you can confirm that a failed test will break your CI workflow, and know how to inspect the logs, make another change to fix the failing test and push it.  Confirm that this change fixes the CI and everything is green.

Once you have successfully passed, failed, and passed CI again, go ahead and merge your pull request to master.

## Step 8. Update Developer Docs to Include Testing Details

Update your project's `CONTRIBUTING.md` file to include information about running your test framework, using the coverage tool, and how you want people to organize and write tests in your project.  The easier you make it for developers to include tests, the more likely it is that they will.

Commit all these doc changes to git and push to GitHub.

## Step 9. Add Tests to Another Project

Now that you've done all the hard work of setting up automated tests, code coverage, and CI, you might as well include more more tests!

For this step, find a partner in the class and send each other a pull request that adds more test cases to their project.  If you're feeling brave, pick a partner that uses a different language/framework than you.  It's great to get experience writing tests in different environments.

Work with your partner to figure out which function or file you should add tests for, and read their `CONTRIBUTING.md` document to learn how to use their testing tools.  If anything is unclear to you, file issues to have the owner improve their repo's documentation.

Do all of your work in a separate branch and send a pull request when you are finished and the tests run locally.  Make sure that GitHub's CI runs the pull request's new tests and passes before this gets merged.  If anything fails or needs fixing, do that in the pull request by adding more commits.

## Step 10. (Optional) Integrate your Linter to the CI Workflow

In the same way that we added automated testing to our CI workflow, you can also add a command line script to run your linter.  You might do this by overloading your `test` script to call both the linter and your test runner one after the other; or you might add a dedicated script just for the linter.

Many projects run linters before the automated tests, and a successful CI build will mean passing all lint and test conditions.  This is done to help developers remember to run the linting steps, and avoid merging silly typos and bugs that could be easily caught at development time.  It also reduces the amount that a reviewer has to do, since they know that linting and test cases are being checked by the CI machines.

## Step 11. (Optional) Integrated Tests into your Editor/IDE

See if you can find a plugin or configuration that allows your editor/IDE to run your tests with a click of a button.  The easier it is for developers to run your tests, the more often they will run them.

## Step 12: Write a Blog Post

When you have completed all of the required steps above, please write a detailed blog post.  In your post, discuss the following:

- Which testing framework/tools did you choose?  Why did you choose them?  Provide links to each tool and briefly introduce them.
- How did you set them up in your project?  Be detailed so that other developers could read your blog and get some idea how to do the same.
- What did you learn while writing your test cases?  Did you have any "aha!" moments or get stuck?
- Did your tests uncover any interesting bugs or edge cases?
- How did you approach the network mock tests? What techniques or tools did you use to solve this?
- What was involved in adding code coverage analysis to your project?  What did it tell you when you ran it?  Were your test cases covering all possible pathways?
- How did you set up your GitHub Actions CI Workflow?  What did the YAML for this workflow look like?
- How did your partner's repo and testing setup differ from yours?  What was it like writing tests for a project you didn't create?
- What did you learn from this process?  Had you ever done testing before?  Do you think you'll do testing on projects in the future?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | GitHub Actions URL (showing previous builds) | Pull Request URL (to your partner) |
|---------------|-------------------------|----------------------------------------------|-----------------------------------|
| Joseph (Joey) Assal|   https://osd600-joey-assal.blogspot.com/2020/11/osd600-lab-8.html      |https://github.com/joey2031/OSD600-Release0.1/actions    | https://github.com/strawberries73/OSD600-Journey-on-rocky-trails/pull/12                                        |                                   |
| Eunbee Kim |https://ekim105.wordpress.com/2020/11/25/unit-test-and-ci-in-github/ |https://github.com/eunbeek/findBrokenGlass/actions  |https://github.com/badalsarkar/Blink/pull/7  |
| Chris Pinkney | https://dev.to/chrispinkney/fake-it-till-you-make-it-46j0 | https://github.com/chrispinkney/He-s-Dead-Jim/actions | https://github.com/pyvelkov/DeadLinkage/pull/17 |
| Plamen Velkov| https://plamenvelkovtech.blogspot.com/2020/11/testing-to-pass-time.html | https://github.com/pyvelkov/DeadLinkage/actions | https://github.com/chrispinkney/He-s-Dead-Jim/pull/32 |
| Tim Roberts| https://dps909tddr.tech.blog/labs-8-9-testing-can-anyone-hear-me/| https://github.com/TDDR/checkThatLink/actions | https://github.com/rogercyyu/cligon-url-checker/pull/14|
| Hyunji Lee| https://hyunjijanelee.blogspot.com/2020/11/lab-8-automated-testing-and-continuous.html | https://github.com/hyunjiLeeTech/URL-FI/actions | https://github.com/egrinberg/Utest/pull/10 |
|Ekaterina Grinberg| https://egrinberg.medium.com/dps909-lab-8-44abea1ddda4 | https://github.com/egrinberg/Utest/actions | https://github.com/hyunjiLeeTech/URL-FI/pull/26 |
| Roger Yu | https://ryudeveloper.wordpress.com/2020/11/27/lab-8-tests-continuous-integration/ | https://github.com/rogercyyu/cligon-url-checker/actions | https://github.com/TDDR/checkThatLink/pull/15 |
| Kimin Lee | https://dev.to/klee214/added-unit-test-and-ci-to-the-findbreakurl-program-4034 | https://github.com/klee214/findBreakURL/actions | https://github.com/joey2031/OSD600-Release0.1/pull/24 |
| Jie Yang | https://jyangblogs.wordpress.com/2020/11/27/unit-test-continuous-integration/ | https://github.com/jossiey/LinkChecker-CmdLC/actions | https://github.com/sanji11/find-broken-link/pull/32 |
| Nesa Bertanico | [Testing Waters](https://nesabyte.wordpress.com/2020/11/29/testing-waters/) | [Actions](https://github.com/NesaByte/Bapples/actions) | No partner |
| Paul Sin | [Blog](https://osd600.blogspot.com/2020/11/lab-8.html) | [Actions](https://github.com/jiyoungsin/Command-line-tool/actions) | https://github.com/zg3d/fireLinker/pull/5 |
| Junyong Liu | https://jliu396.blogspot.com/2020/11/osd600-lab8.html | https://github.com/tianlangwu/urlStatusChecker/actions | https://github.com/lixiaoqity/testLink/pull/15|
| Sanjida Afrin | https://safrin2.medium.com/a-tale-of-automated-testing-98c5b3aad5f3 | https://github.com/sanji11/find-broken-link/actions | https://github.com/lixiaoqity/testLink/pull/16 |
| Khoi Nguyen Vu (Tony) | https://tonyknvu.medium.com/what-could-not-kill-you-would-make-you-stronger-i-survived-the-week-f1235d6e39f9 | https://github.com/tonyvugithub/GoURLsCheckerCLI/actions | https://github.com/1jz/WISA/pull/18 |
| Leon Li | https://gonewiththewind1982.blogspot.com/2020/11/the-software-testing-in-lab-8.html | https://github.com/lixiaoqity/testLink/actions | https://github.com/tianlangwu/urlStatusChecker/pull/10 |
| Philip Golovin | https://1jz.tech.blog/2020/11/27/i-underestimated-the-importance-of-testing/ | https://github.com/1jz/WISA/actions | https://github.com/tonyvugithub/GoURLsCheckerCLI/pull/13 |
| Minh Huy Nguyen | https://x7z.net/lab08 | https://github.com/VietnameZe/insane-cli/actions | Updating |
| Stella Jung | https://sostellajung.blogspot.com/2020/11/unit-test-and-ci.html | https://github.com/StellaJung-Student/http-parser/actions | https://github.com/PedroFonsecaDEV/URLpilgrim/pull/8 |
| Matthew Stewardson | https://matthew-k-stewardson.blogspot.com/2020/11/week-10-lab-8-automated-testing-and.html |[Actions](https://github.com/MSTEWARDSON/LinkStatus/actions) | [Link-check Unit Test](https://github.com/MLJBrackett/link-check/pull/9) |
| Micheal Brackett | https://dev.to/mljbrackett/lab8-osd-33c | https://github.com/MLJBrackett/link-check/actions | https://github.com/MSTEWARDSON/LinkStatus/pull/20 |
| Muskan Shinh| https://muskanshinh.wordpress.com/2020/12/06/lab-8/ | https://github.com/Shinh18/urltester/actions | https://github.com/chawlapalak/Url-Inspector/pull/14
| Mintae Kim | https://mintaedotblog.wordpress.com/2020/11/27/lab-8-test-framework-and-continuous-integration/ | https://github.com/sonechca/Dead_Link_Checker/actions | https://github.com/eunbeek/findBrokenGlass/pull/19
| Thomas-Jayrell LeBlanc | https://tjstavern24697521.wordpress.com/2020/11/27/lab-8-automated-testing-and-continuous-integration/ | https://github.com/IcemanEtika/deadlinkz/actions/ | https://github.com/sonechca/Dead_Link_Checker/pull/12
| Raymond Rambo | https://dev.to/fluentinstroll/lab-8-and-testing-apps-2gci | https://github.com/fluentinstroll/Link-Checker/actions | https://github.com/StellaJung-Student/http-parser/pull/16
| Thanh Tien Phat Nguyen | https://dev.to/phast184/unit-testing-your-code-2b0| https://github.com/phast184/link-checker-tool/actions | Updating
| Badal Sarkar| https://badalsarkar.ca/blog-opensource/opensource/testing-and-ci-workflow-blink/ | https://github.com/badalsarkar/Blink/actions|https://github.com/eunbeek/findBrokenGlass/pull/20|
| Devansh Shah | https://dev.to/zg3d/firelinker-testing-2fhh | https://github.com/zg3d/fireLinker/actions | https://github.com/jiyoungsin/Command-line-tool/pull/5|
| Jasper Mui | https://muioverflow.wordpress.com/2020/11/28/troublesome-testing/| https://github.com/Jasper-Mui/me-check-links/actions| https://github.com/zjjiang2/project-checkurl/pull/15|
| Zongwei Yang| https://dev.to/yzwdroid/lab8-unit-test-and-ci-15n0 | https://github.com/yzwdroid/goURL/actions | https://github.com/isabellaliu77/urlChecker/pull/13 |
| Wei Huang | https://weihuangosd.blogspot.com/2020/11/code-testing.html | https://github.com/Wei-J-Huang/dlcheck/actions | https://github.com/Jasper-Mui/me-check-links/pull/13 |
|Pedro Fonseca | https://medium.com/@pedrofonsecadev/jest-and-github-actions-eaf3eaf2427d | https://github.com/PedroFonsecaDEV/URLpilgrim/actions | https://github.com/StellaJung-Student/http-parser/pull/17|
|Palak Chawla | https://palak-chawla.blogspot.com/2020/11/lab-89-double-trouble.html |https://github.com/chawlapalak/Url-Inspector/actions| https://github.com/Shinh18/urltester/pull/10 |
|Mohammed Niaz Ul Haque | https://dev.to/niazulhaque/finally-done-automated-testing-and-ci-heavy-personal-updates-32j9 | https://github.com/Niaz-Ul-Haque/nlinks/actions| https://github.com/VietnameZe/insane-cli/pull/12 |
| Zong Jin Jiang | https://zjjiang2.blogspot.com/2020/11/lab-8-blog.html | https://github.com/zjjiang2/project-checkurl/actions | https://github.com/Jasper-Mui/me-check-links/pull/14 |
| Xiaolu Liu | https://dev.to/isabellaliu77/unit-test-github-action-3cj9 | https://github.com/isabellaliu77/urlChecker/actions | https://github.com/yzwdroid/goURL/pull/14 |
| Henry Nguyen | https://dev.to/henryzerocool/testing-for-python-github-action-4baa | https://github.com/HenryZerocool/henz-cli/actions | https://github.com/abuZayed15/check-link/pull/30 |
| Abdul Abdi | https://abdulosd.blogspot.com/2020/11/testing.html | https://github.com/AbdulMAbdi/deadOrNot/actions | ... |
| Abu Zayed Kazi | https://www.abuzayed.ca/my-blog/osd600/2020/12/01/lab-8-unit-tests/ | https://github.com/abuZayed15/check-link/actions | https://github.com/HenryZerocool/henz-cli/pull/9 |
| Jennifer Croft | https://dev.to/strawberries73/osd600-lab8-did-you-say-test-702 | https://github.com/strawberries73/OSD600-Journey-on-rocky-trails/actions | https://github.com/joey2031/OSD600-Release0.1/pull/26 |
| Joel Azwar | https://joelazwaros.blogspot.com/2020/11/testing-testing-1-10-11.html| https://github.com/joelazwar/linkChek/actions | TBD |
| Royce Ayroso-Ong | Coming soon | https://github.com/rjayroso/haystack-link-checker/actions | Coming soon |
| Mamadou Diallo |https://mamadou--diallo.blogspot.com/2020/11/lab-8.html | https://github.com/mamadou-diallo/HTML-Link-Reviewer-/actions | Coming soon |
| Abdulbasid Guled | https://dev.to/hyperthd/lab-8-an-automated-process-on-my-urlautomationmachine-just-what-we-needed-44h | https://github.com/HyperTHD/URLAutomationMachine/actions | Coming soon |
|Ruby Anne Bautista|https://rabautista.medium.com/back-to-testing-160d52a001df|https://github.com/rubyAnneB/linkReaper-cli/actions|https://github.com/rjayroso/haystack-link-checker/pull/18|
| Yuan-Hsi Lee | https://dev.to/yuanleemidori/unit-test-in-c-3f67 | https://github.com/yuanLeeMidori/OSD600.GoodLinkOrBadLink/actions | N/A |
| Mohammed Ahmed (Mo) | https://moho472.medium.com/lab-8-testing-time-1c7501b40a8 | https://github.com/Metropass/url_tester/actions |